# 設計

[English](design.md) · 日本語

> この文書は [design.md](design.md) の翻訳です。英語版と食い違うときは英語版が正です。

## 素通しにする宛先

インターネットに出ない宛先は絞らない。

| 宛先 | 範囲 |
| --- | --- |
| プライベート IP | 10/8、172.16/12、192.168/16、fc00::/7 (IPv6 の ULA) |
| CGNAT 帯 (Tailscale などの VPN) | 100.64/10 |
| ループバック、リンクローカル、マルチキャスト | 127/8、169.254/16、224/4、::1/128、fe80::/10、ff00::/8 |

インターネット宛てでも ICMP と DNS (53) は絞らない。ping で遅延を監視するとき、shaper の待ち行列を
測ってしまわないため。Windows の上りのポリシーは DNS だけを明示的に除外している (NetQosPolicy は ICMP を条件にできない)。
(下りの shaper は ICMP と ICMPv6 を名指しで除外する。[後述](#windows-の下り-windivert)。)
`tests/test_e2e.py` の `test_36_icmp_passes_on_windows` と同じ手順で Windows 11 で測ると、絞るポリシーは ICMP も遅らせなかった
(IPv4 のみ。GitHub の Windows ランナーはインターネットへ ICMP を出せないので、実機で測った)。

100.64/10 で素通しになるのは VPN のトンネルの内側だけ。インターネットへ出る外側の UDP は絞られる。

IPv6 も同じに扱う。表の IPv6 の範囲、ICMPv6、DNS は素通しにする。Linux は CI で実測している
(`tests/test_e2e.py` の `PassThrough`)。macOS と Windows は、インターネット向けの IPv6 がある回線で実機で測った
([platforms.ja.md](platforms.ja.md))。Windows は ICMP と同じく ICMPv6 を名指しするものが無いが、絞るポリシーはそれを
遅らせない。

Linux には例外が 1 つある。1 パケットに収まらない大きさの ICMPv6 は絞られる。tc は IPv6 ヘッダからプロトコルを読むが、
分割されたメッセージではそこがフラグメントヘッダを指すため。普通の大きさの ping は分割されない。

## root で動くものの置き場所

パスワード無しで root になれる本体は、親ディレクトリまで root だけが書ける場所に置く。利用者が
書けるディレクトリにあると、差し替えるだけで root が取れる (Homebrew を使ってきた Mac では
`/usr/local/sbin` がそうなっていることがある)。

- macOS: 本体は `/Library/PrivilegedHelperTools`、設定は `/etc`。`install.sh` が `/` まで所有者と
  権限を検査する。設定は source せず、数値の key=value として読む
- Linux: 本体は `/usr/libexec/netcap`、設定は `/etc`。検査は macOS と同じ
- Windows: `C:\ProgramData` は Users が書けるので、`install.ps1` が継承を切る。インストール前に Users が
  `C:\ProgramData\netcap` を作っておくこともできるので、フォルダとその中身の所有者を Administrators にし、
  フォルダには SYSTEM・Administrators・Users (読み取り) だけを残し、中身には独自のエントリを残さない。中にリンクがあれば拒否する

## pf と dnctl は自分の分だけ触る

- ルールはアンカー `com.apple/netcap-netshape` に読み込み、`/etc/pf.conf` は差し替えない
- `off` はアンカーを空にし、pipe 1 / 2 だけ消す。pf の有効化は `pfctl -E` の token で数え、自分の分だけ返す
- ほかの何かが pf を無効にすると (`pfctl -d`)、ルールは残っても効かない。`status` は `partial` を出し、`on` は新しい
  token で pf を有効にし直す
- 起動時は、`com.apple.pfctl` が `/etc/pf.conf` を読むのが起動ジョブ (`--boot on`) より遅いことがある。ジョブは最大 1 分
  それを待つ。手で打ったコマンドは待たずに止まる

pipe 番号は機械全体で共有なので、pipe 1 / 2 を使う Network Link Conditioner などとは同時に使えない。

## tc は自分の qdisc だけ触る (Linux)

- インターネットへの IPv4 の経路 (`ip -4 route get 1.1.1.1`) のインターフェースの root qdisc を自分の HTB
  (handle `ca9:`) に差し替え、`off` で消してカーネルの既定に戻す。差し替えずに止まるのは、他の道具が root に
  帯域を制御する qdisc (htb、hfsc、cake、tbf、prio、drr、qfq、cbq、ets) を置いているときだけ。既定の `fq_codel` や
  `noqueue` のような素の root qdisc は差し替える
- 既定の経路が無ければ、`on` は諦める前に最大 3 秒待つ。Ubuntu 24.04 の systemd-networkd は起動後最初の `on` で
  落ちることがあり、再起動する間だけ DHCP の経路が消える ([#42](https://github.com/ken-ty/netcap/issues/42))
- 下りは受信を `ifb-netcap` に折り返して、そこの HTB で絞る。受信側に他の道具のフィルタがあれば止まる
  (先に判定を確定させるフィルタがあると、下りが黙って絞れない)
- 素通しの宛先と ICMP・DNS は、絞らないクラスへ振り分ける。IPv6 のフィルタは別の prio に置く。tc は 1 つの prio に
  1 つのプロトコルしか置けない

## macOS の status の下りに付く `*`

macOS の `dnctl` は、通信が通ったことのある最初の pipe より後ろを一覧に出さない (macOS 26)。その pipe のキューを
カーネルが書いたより 8 バイト長いものとして読み進め、次の pipe を見つけられない。pipe 1 (上り) が先に並び、何かを
送った時点でキューを持つので、pipe 2 (下り) は一覧に出ず、`dnctl pipe 2 show` は pipe 2 の有無にかかわらず何も
出さない。下りの値は `on` 時の記録から読んで `*` を付ける。

`status` は pipe 2 の実在を確かめていない。ルールを残したまま pipe 2 だけが消されると、dummynet は下りのルールに
当たるパケットを捨てるが、`status` は `on` と言い続ける ([#119](https://github.com/ken-ty/netcap/issues/119))。
先頭行の `pipes=` は `dnctl` が出す `mask:` の行数で、pipe の本数ではない。`on` か `off` で元に戻る。

## Windows は再起動しても状態が残る

再起動で消える ActiveStore は宛先の条件を保持せず、LAN 宛ても絞ってしまった。そのため永続の
保存先に置いている。

## Windows の下り (WinDivert)

NetQosPolicy が扱えるのはその機械が送る通信だけ。WinDivert を入れた端末 (`netcap on` が聞く。
[host-setup.ja.md](host-setup.ja.md#windows-の下り-windivert)) では、下りをそれで絞る。WinDivert は netcap が借りる
署名済みのドライバで、入れるときに取ってくる。なぜこのドライバか、
何と引き換えか: [ADR 0001](adr/0001-cap-download-on-windows.ja.md)。

- `netshape-down.ps1` が `WinDivert.dll` を呼ぶ小さな C# のクラスを `Add-Type` でコンパイルする。netcap 自身のコンパイル済み
  バイナリは無い。SYSTEM としてスケジュールタスク `\netcap\download` から動き、このタスクは `on` が登録して始め、`off` が消す。
  起動時にも走るので、下りの上限も上りと同じく再起動をまたいで残る (`boot=keep`)
- WinDivert のフィルタが受け取るのは、インターネットからの受信パケット。ループバック、上の表の範囲からのもの、マルチキャストや
  ブロードキャストのアドレス宛て、DNS (相手側のポート 53)、ICMP と ICMPv6 は除く。受信パケットでは相手が送信元なので、
  範囲は送信元アドレスで照らす
- パケットは待ち行列に入り、50 ms 先まで進めるトークンバケットで上限の速さに合わせて送り出す。50 個待っているときに着いた
  パケットは落とす。macOS の下りの pipe (`queue 50`) と同じ。1 Mbit/s なら、満杯の待ち行列はおよそ 0.6 秒
- `on` と `set` は速さを `download.mbit` に書き、動いている shaper は 1 秒以内に読み直す。WinDivert のハンドルは開いたまま。
  `off` (と `on --for` の期限) はこのファイルを消し、shaper はハンドルを閉じて終わる
- netcap は自分からは WinDivert のサービスを止めない。ハンドルを開いたまま止めると以後のオープンが失敗し
  ([basil00/WinDivert#406](https://github.com/basil00/WinDivert/issues/406))、netcap にはハンドルを持ちうるプログラムを
  すべては見えないため。ドライバは `off` のあとも次の再起動まで読み込まれたままだが、何も待たせない。ハンドルが無ければ
  すべて素通しにする (CI の `test_68` と、`on` / `off` 20 回の `test_69` で測った)。`netcap unload-driver` は、shaper が
  動いておらず WinDivert.dll を読み込んだプロセスも無いことを確かめてから、求めに応じて止める。shaper はサービスが
  起動中・停止中なら待ち、オープンを間隔を広げながらやり直す
  ([basil00/WinDivert#408](https://github.com/basil00/WinDivert/issues/408))
- `status` は `down_src=windivert` と、`shaper=running`、`stopped` (タスクは登録されているが、shaper がハンドルを持っていない)、
  `none` のどれかを出す。上限がかかっているはずなのに shaper が止まっていれば `partial`。理由は `download.log` にある。
  `status` と `get` は端末の選択 `download=enabled|declined|unset` も出し、`on` は聞く前にそれを読む

## `on --for` が上限を外す仕組み

期限は端末が持ち、OS のスケジューラに渡す。だから管理する側が止まっていても外れる。後からの `on` や `off` は期限を
取り消し、`set` は残す。タイマーを始められなかったときは、`on --for` は上限を外し直して失敗する。終わるはずの上限を、
タイマー無しで残さない。期限に上限を外すのが失敗したときは、macOS と Linux は 1 分後にもう一度試す。

| | スケジューラ | スリープ後 | 再起動後 |
| --- | --- | --- | --- |
| macOS | 読み込まれている間、毎分起きる launchd のジョブ | 起きたときに 1 回走る | 上限ごと消える (`boot=on` なら期限なしで絞る) |
| Linux | 壁時計で動く一時的な systemd タイマー | 復帰時に追いつく | macOS と同じく消える |
| Windows | SYSTEM で動く 1 回だけのタスク。起動時にも走り、電池でも動く | 動ける状態になったときに走る | 上限ごと残る (`boot=keep`) |

Linux の `--for` には systemd が要る。無ければ `on --for` は何も変えない。

`use --for` と `protect --for` は、絞る各端末に同じ `on … --for <秒>` を送るので、期限は各端末がそれぞれ持つ。
agent は 0.11.0 から変えていない。

## 実測

macOS の端末 1 台、4G 相当の回線、`scripts/measure.sh` (2026-09-21)。

| 条件 | 下り (Mbit/s) | 上り (Mbit/s) |
| --- | ---: | ---: |
| off | 18.5〜32.8 | 5.2〜8.0 |
| on 1/1 | 0.52〜0.72 | 0.35〜0.85 |
| set 2/3 | 2.04〜2.65 | 0.90〜1.33 |

上限未満に収まるのは、その端末の他の通信が同じ pipe を分け合うため。

## 成り立ち

作者の FWA (5G のホームルーター) 回線で、別の端末のダウンロードが League of Legends (LoL) の遅延を
500〜1,600 ms に押し上げた。快適に遊ぶためだけに、そのたびにほかの PC の電源を落とすのは馬鹿げている。
ルーターに QoS が無いので端末の側で絞ることにし、その端末を上下 1 Mbit/s にすると
遅延は中央値 44 ms に戻った。これが netcap が生まれた経緯だ。
おかげで今は、ゲーム用の PC で LoL をやりながらサーバーは止まらずに動き続け、別の端末では Claude を回し続けられている。
