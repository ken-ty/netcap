# 運用

[English](operations.md) · 日本語

> この文書は [operations.md](operations.md) の翻訳です。英語版と食い違うときは英語版が正です。

再起動・電源断のとき、netcap を動かす機械が複数あるときに何が起きるか。

## 状態はどこにあるか

**上限は各端末の側にある。** netcap を動かす機械 (管理する側) が持つのは設定だけ:
`~/.config/netcap/` (hosts、profiles) と鍵 `~/.ssh/netcap`。コマンドとコマンドの間、管理する側では何も動いていない。
端末の側で OS が netcap の本体を自分から動かすのは、`boot=on` での起動時と、`on --for` の上限を期限に外すときだけ
(`use --for` と `protect --for` も各端末に `on --for` を送る)。
だから管理する側の電源が入っていてもいなくても、端末は何も変わらない。

例外が 1 つある。`netcap protect` をかけている間、管理する側は各端末の前の状態を
`$NETCAP_STATE_DIR`、または `$XDG_STATE_HOME/netcap` (無ければ `~/.local/state/netcap`) の下の `protect.json` に持つ。
`netcap protect --off` で戻すため。`protect` のときに届かなかった端末には触らない。上限を拒んだ・失敗した端末は
そう表示し、`protect` は 0 以外で終わる。その端末は絞ったものとして記録しない。
その後に手作業・再起動・ほかの管理する側で変わった端末にも触らない。`on --for` の期限があった端末には、残っていた
時間を付けて戻す。その間に期限を過ぎていれば、`--off` は上限を外したままにする。`--off` で戻せなかった端末 (届かない、
または端末の側で失敗した) はファイルに残り、`--off` は 0 以外で終わるので、戻ってきたら `netcap protect --off` を
もう一度流す。`netcap protect --off <host>` はその 1 台だけを戻し、残りの端末は守り続ける。守っている端末自身を
指定したときは、`--off` だけのときと同じく protect を終える。`netcap rename` はファイルの中の名前も書き換える。
`netcap uninstall` は、ファイルにある端末を `netcap protect --off <host>` で戻すまで断る。`netcap import --replace` は、
ファイルにある端末を含まないファイルを断る。ファイルが読めないときは、
推測で動かずにそう言う。`netcap status` で各端末を確かめ、protect が絞ったものを手で戻してから、ファイルを消す。
もう戻ってこない端末も同じ。

`protect --for` では、protect が絞った各端末が期限を自分で持ち、ファイルにも期限を残す。期限の前なら、`--off` は上の
とおりに動く。期限の後は、各端末が protect の上限を自分で外している。だから `--off` は、上限の外れた端末を「変わった」
ではなく想定どおりとみなし、protect の前の上限に戻す。その上限に自分の `on --for` があれば残り時間を付け、その期限も
過ぎていれば外したままにする。まだ protect の上限が見えている端末 (`due, lifting soon`) も同じように戻す。ファイルは
`--off` を流すまで残るので、期限の後も `netcap protect --off` を流す。それまで次の `netcap protect` は始まらない。

端末を指定しない `netcap protect` は、protect が効いているかをそのファイルだけから言う (端末には聞かない)。
`gamepc を守っている` (`--for` のときは `(あと 24m で各端末が自分で外す)` が付く) か、`protect は効いていない`。
`--json` では `{"protected": "gamepc", "applied_until": 1900000000, "devices": ["laptop", "server"]}` を出す。
`protected` は protect が効いていなければ `null`、`applied_until` は protect の `--for` の期限 (エポック秒) で、無ければ
`null`、`devices` は protect が絞り、`--off` がまだ戻していない端末。どちらでも 0 で終わる。netcap が読めないファイルは
上のエラーになる。

## 電源断と再起動

| 起きること | 結果 |
| --- | --- |
| 管理する側が電源断・スリープ・ネットワークから外れる | 端末は何も変わらない。上限は誰かが `off` するまで残る。`--for` を付けた上限は、その時間が経つと端末が自分で外す |
| macOS / Linux の端末が再起動、`boot=off` (既定) | 上限なしで起動する |
| macOS / Linux の端末が再起動、`boot=on` | 既定値 (`netcap get` の `default` 列) で上限をかけて起動する |
| Windows の端末が再起動 (`boot=keep`) | 再起動前のまま。かかっていればかかったまま、外れていれば外れたまま |
| コマンドを打ったとき端末が落ちている・届かない | `unreachable` か `timeout` と出る。他の端末は変わる。予約はされないので、戻ってきたらもう一度打つ (`netcap use` も同じ) |

管理する側が操作される側 (`me`) でもあるときは、それにも同じ行が当てはまる。

サーバーのように、いつでも回線を丸ごと持って戻ってきてほしい機械は `boot=off` のままにする。
入れ直すと `boot` も設定し直される。`netcap install <名前>` は `--boot on` を渡さない限り `--boot off` になる。

## 管理する側が複数

CLI が入っていればどの機械も管理する側になれて、同じ端末を何台からでも管理できる。
状態は端末の側にあるので、どこから `status` を読んでも同じものが見える。最後に打ったコマンドが勝つ。
排他制御は無いので、同じ端末に 2 台から同時にコマンドを送るのは避ける。

設定と鍵は管理する側ごとに持つ:

- **名前は管理する側ごと。** Mac mini の上の `me` は Mac mini 自身。同じ端末が、管理する側によって別の名前でもよい
- **profiles も管理する側ごと。** 同じレシピを使うなら `profiles` をコピーして、名前を合わせる
- **鍵は管理する側ごとに登録する。** 端末に agent は 1 つで、`authorized_keys` の行が管理する側の数だけ並ぶ

管理する側を増やすには、その機械に CLI を入れ、`netcap export` / `netcap import` で設定を持ってきて
([configuration.ja.md](configuration.ja.md#書き出しと取り込み))、そこから `netcap install` を流す。自分自身は `netcap install`、
取り込んだ各端末は `netcap install <名前>`。端末のインストーラがもう一度流れるが害は無い。気をつけるのは 2 つ:

- **管理する側ごとに別の ssh ユーザーで入ってよい。** インストーラは、流したユーザーを端末の sudoers に足し、
  すでにいるユーザーは残す (macOS / Linux)。netcap 0.10.0 以前は置き換えていたので、複数のユーザーで使う前に
  すべての管理する側の CLI を更新する
- **`--boot` を揃える。** 入れ直すと設定し直される (上)。Windows の端末の WinDivert の選択は端末に残っているので、
  フラグは要らない

1 つの管理する側から外すときは、そこで `netcap uninstall <名前>` を流す。外れるのはその管理する側が足したものだけ:
その鍵と、macOS / Linux では端末の sudoers にあるその ssh ユーザー。同じログインにほかの管理する側の鍵が残っている間は
agent も残り、最後の 1 つと一緒に外れる。全部まとめて外すには、端末で `sudo bash mac/uninstall.sh`
(Linux は `linux/uninstall.sh`、Windows は `C:\ProgramData\netcap\uninstall.ps1`) を流す ([host-setup.ja.md](host-setup.ja.md))。

Windows でも CLI は日々のコマンドも `netcap install --ssh` も動く (どちらも CI で動かしている。後者は Windows の端末へ)。

## 低レベルのコマンド

`netcap help --all` は、いつものコマンドのあとに、ほとんどの人が使わないものを並べる。`netcap -h` と補完には出ない。
`git help` が git の plumbing を出さないのと同じ。

- `netcap unload-driver <host>|all` (Windows): WinDivert のドライバを今外す。netcap はふだん次の再起動まで読み込んだままに
  するが、`off` の時点で何も待たせなくなっている ([ADR 0001](adr/0001-cap-download-on-windows.ja.md))。下りの上限が
  かかっている間と、ほかのプログラムが WinDivert を読み込んでいる間は、端末が断る。開いたハンドルの下でドライバを止めると、
  再起動まで以後のオープンが壊れるため ([basil00/WinDivert#406](https://github.com/basil00/WinDivert/issues/406))。
  これを知っている agent と、ssh 越しならそれを許す鍵の行が要る。どちらも `netcap install <name>` で揃い、足りないほうは表に出る

## 終了コード

`netcap help exit-codes` でも同じ一覧が出る。

| コード | 意味 |
| --- | --- |
| 0 | 成功。どの端末も応え、頼んだとおりにした |
| 1 | 失敗。端末が拒んだ・失敗した、またはホストや設定が誤っている |
| 2 | 使い方の誤り。コマンド・フラグ・引数が誤っている。何も送っていない |
| 3 | 失敗は届かない端末だけだった (ssh がつながらない、または時間切れ)。後でやり直す |

端末が複数あるとき、1 台が失敗してもほかの端末は変わる。コードは起きたことのうち一番悪いものを表す。
`use` と `protect` は、各端末を変更そのものの結果で判定する。変更を拒んだ (`denied`、`no-sudo`) か失敗した端末は、
status が読めても失敗に数える。フラグ・引数と、`use` が適用するプロファイルのすべての値は、何かを送る前に確かめる。
誤りがあれば 2 (profiles の値は設定なので 1) で、何も変えない。

機器がまだ無い (hosts ファイルが無い、または中に機器が無い) のは、新しい管理する側の普通の状態で、すべての端末を JSON で並べる
コマンドにとっては失敗ではない。`status --json`、`get --json`、`doctor --json` は、端末を指定しないか `all` なら `[]` を出して
0 で終わり、メッセージ (hosts ファイルの場所を言う) を標準エラーに出す。表、端末の指定、ほかのコマンドは、そのメッセージを
出して 1 で終わる。
