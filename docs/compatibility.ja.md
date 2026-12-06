# 互換性

[English](compatibility.md) · 日本語

> この文書は [compatibility.md](compatibility.md) の翻訳です。英語版と食い違うときは英語版が正です。

管理する側の CLI と各端末の agent は同じリリースから来るが、更新は別々に起きる。
`netcap install <名前>` が CLI の版を agent に書き込むのは 1 台ずつだからだ。このページは、CLI の各リリースが
どの版の agent と動くかを記録する。

## 決まり

- 1.0 より前は、マイナーリリース (0.x.0) が新しい agent を必要とすることがある。パッチリリース (0.x.y) は必要としない
- 新しい agent が要るリリースは、下の表の下限と `bin/netcap` の `MIN_AGENT` を上げ、タグのメッセージにもそう書く。
  各端末は `netcap upgrade` で更新する
- CLI は下限を知っている。`netcap status`・`get`・`doctor` は agent が下限より古い端末を挙げ、`get` は CLI より古い
  端末も挙げる ([host-setup.ja.md](host-setup.ja.md#agent-と-update--agent-の版と更新するかどうか))

リリースが次のどれかを変えたら、下限を上げる。

- agent が受け付ける操作とその引数、agent が出す `key=value` の行
- 端末の鍵ファイルにある forced command の行 ([host-setup.ja.md](host-setup.ja.md#許可は操作される側が決める)):
  古い CLI が書いた行は、新しい操作を許可していないことがある
- インストーラが端末に置くものと、その場所 ([host-setup.ja.md](host-setup.ja.md#スクリプトの在り処))

## CLI ごとの、動く agent の下限

| CLI | 下限の agent | 備考 |
| --- | --- | --- |
| 0.18.0 | 0.17.0 | agent は `status` の行にも `agent=` を付ける。古い agent の `status` の行には版が無いので、CLI が `get` で聞く。`netcap upgrade` で更新する |
| 0.17.1 | 0.17.0 | 端末側は 0.17.0 から変わっていない |
| 0.17.0 | 0.17.0 | 鍵の行は役割 (`--allow full`) を書き、それを読めるのはこのリリースの agent だけ。shaper の `set` はかかっている上限に触れず、agent は `no-sudo` を自分で返す。古い agent も、一緒に入った鍵の行のままならこの CLI が送る動詞すべてに答えるが、`set` はかかっている上限にも新しい値をすぐ当て、英語以外の sudo の断りは `error` と出る。`netcap install <name>` で更新する |
| 0.16.0 | 0.11.0 | 端末側は 0.15.0 から変わっていない。`profile set` と `profile rm` は profiles ファイルを書き換えるだけ |
| 0.15.0 | 0.11.0 | 端末側は 0.14.1 から変わっていない |
| 0.14.1 | 0.11.0 | CLI が送るものは変わらない。端末側に修正がある (途中で失敗した `on` を巻き戻す、`netcap-check` を root だけが書ける場所に移す) ので、古い agent はそれらのバグを抱えたまま。`netcap install <名前>` で更新する |
| 0.14.0 | 0.11.0 | 0.11.0 にある操作について。Windows の下り (WinDivert) と低レベルの `unload-driver` には、このリリースの agent が要る。古い Windows の agent は下りを `unsupported` と答え、`unload-driver` には "unknown verb" を返し、CLI は更新するよう言う。`netcap install <名前>` で agent を更新し、netcap が書いた鍵の行に `unload-driver` を足す |
| 0.13.0 | 0.11.0 | CLI は 0.11.0 の agent が断るものを送らない (`protect --for` と `use --for` が送るのは `on --for`)。端末側には修正がある (macOS の小数の上限、Windows のインストール先の権限、`check --bytes` の上限、0.12.0 の見直しで見つけたもの) ので、古い agent はそれらのバグを抱えたまま。`netcap install <名前>` で更新する |
| 0.12.0 | 0.11.0 | 端末側は 0.11.0 から変わっていない |
| 0.11.0 | 0.11.0 | `on --for`、`until=` / `left=`、インストーラが変わった。古い agent も `status` `get` `on` `off` `set` `check` には答えるが、`--for` は何も変えずに拒み、IPv6 と cmd.exe の不具合は残る。`netcap install <名前>` で更新する |
| 0.10.0 | 0.9.0 | 端末側は 0.9.0 から変わっていない。`netcap get` はこれらの agent を CLI と違うと指摘するが、それで正しい |
| 0.9.1 | 0.9.0 | 端末側は 0.9.0 から変わっていない |

0.9.1 より前のリリースは、これを記録していない。agent が 0.9.0 より古い端末は `netcap install <名前>` で更新する。
