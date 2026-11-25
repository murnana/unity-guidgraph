# よくある質問(Windows)

[入門マニュアル](getting-started-windows.md)の手順で、うまくいかないときの対処です。GuidGraph を消す方法は、[アンインストール](uninstall.md)にあります。

## Q. 「claude」「node」「guidgraph」が見つからないと表示されます。

命令を入力する画面と Claude Code をすべて閉じて、開き直します。直らない場合は、そのソフトを入れる手順をもう一度行います。「claude」は[手順2](getting-started-windows.md#2-claude-code-を入れる)、「node」は[手順5](getting-started-windows.md#5-nodejs-を入れる)、「guidgraph」は[手順6](getting-started-windows.md#6-guidgraph-を入れる)です。

## Q. `/mcp` で「×」の印が表示されます。

次を順に確認します。違っていた場合は直してから、`/exit` で終了し、[手順9](getting-started-windows.md#9-unity-のプロジェクトで-claude-code-を起動する)からやり直します。直らない場合は、次の質問に進みます。

1. `Assets` フォルダがある場所で Claude Code を起動しているか。
2. [手順7](getting-started-windows.md#7-準備ができたことを確認する)の2つの命令が動くか。
3. [手順9](getting-started-windows.md#9-unity-のプロジェクトで-claude-code-を起動する)の、待ち時間を延ばした方法で起動したか。

## Q. 10分待っても、つながりません。

先にグラフだけを作ります。Claude Code を終了し、`Assets` フォルダがある場所で、次の2行を順に入力します。1行目は何も表示されません。

```powershell
$script = (Get-ChildItem "$HOME\.claude\plugins" -Recurse -Filter launch.mjs | Where-Object FullName -like "*unity-guidgraph*" | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName
```

```powershell
node $script --update --data-dir "$HOME\.claude\plugins\data\unity-guidgraph-murnana-claude-code-plugin" --project .
```

最後に「database ready」または「Wrote」を含む行が表示されたら、[手順9](getting-started-windows.md#9-unity-のプロジェクトで-claude-code-を起動する)からやり直します。それ以外の場合は、グラフを作れていません。表示された文に合わせて対処します。

| 表示に含まれる文 | 対処 |
|---|---|
| `cannot run` | `guidgraph` が見つかりません。[手順6](getting-started-windows.md#6-guidgraph-を入れる)をやり直し、画面を開き直します |
| `analyze failed` | 調べる途中で失敗しました。もう一度実行し、直らなければ下の方法で報告します |
| `does not look like a Unity project` | `Assets` フォルダがある場所へ移動してから実行します |
| `timed out waiting for` | ほかの Claude Code を終了し、少し待って実行します |
| `launch.mjs` が見つからないという内容 | [手順8](getting-started-windows.md#8-claude-code-に-guidgraph-の機能を追加する)でプラグインを入れてから、1行目からやり直します |

直らない場合は、この文書の最後の方法で報告します。

## Q. 「does not look like a Unity project」と表示されます。

Claude Code を終了します。`Assets` フォルダがある場所へ移動して、起動し直します。

## Q. プラグインを追加できません。

インターネットに接続していることを確認します。命令を入力する画面を閉じて開き直し、手順8の命令をもう一度入力します。表示に「git」が含まれる場合は、Git というソフトが必要な可能性があります。【要確認:手順8で Git が必要か】直らない場合は、この文書の最後の方法で報告します。

## Q. ログインできません。

準備するもののアカウント(有料プランか Console)を使っているかを確認します。直らない場合は、[Claude Code の公式の説明](https://code.claude.com/docs/ja/setup)を確認してください。

## Q. 質問しても、結果が出ません。

Unity の「Asset Serialization」の「Mode」が「Force Text」であることを確認します。次に、Claude Code の入力欄に「グラフを更新して」と入力します。調べられない参照は、[limitations.md](limitations.md) にあります。

## Q. 解決しない場合はどうすればよいですか。

GitHub というサイトの [GuidGraph の Issues](https://github.com/murnana/unity-guidgraph/issues)(報告を書き込むページ)で報告できます。書き込むには GitHub のアカウントが必要です。報告は誰でも読めます。仕事の情報やファイル名は書かないでください。
