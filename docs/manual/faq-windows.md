# よくある質問(Windows)

[入門マニュアル](getting-started-windows.md)の手順で、うまくいかないときの対処です。GuidGraph を消す方法は、[アンインストール](uninstall.md)にあります。

## Q. 「claude」「node」「guidgraph」が見つからないと表示されます。

命令を入力する画面と Claude Code をすべて閉じて、開き直します。直らない場合は、そのソフトを入れる手順をもう一度実行します。

## Q. `/mcp` で「×」の印が表示されます。

次を順に確認します。直らない場合は、次の質問に進みます。

1. `Assets` フォルダがある場所で Claude Code を起動しているか。
2. [手順7](getting-started-windows.md#7-準備ができたことを確認する)の2つの命令が動くか。
3. [手順9](getting-started-windows.md#9-unity-のプロジェクトで-claude-code-を起動する)の、待ち時間を延ばした方法で起動したか。

## Q. 10分待っても、つながりません。

先にグラフだけを作ります。Claude Code を終了し、`Assets` フォルダがある場所で、次の2行を順に入力します。

```powershell
$script = (Get-ChildItem "$HOME\.claude\plugins" -Recurse -Filter launch.mjs | Where-Object FullName -like "*unity-guidgraph*" | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName
```

```powershell
node $script --update --data-dir "$HOME\.claude\plugins\data\unity-guidgraph-murnana-claude-code-plugin" --project .
```

最後に「database ready」または「Wrote」を含む行が表示されたら、[手順9](getting-started-windows.md#9-unity-のプロジェクトで-claude-code-を起動する)からやり直します。それ以外の場合は、表示された文を確認します。

## Q. 「does not look like a Unity project」と表示されます。

Claude Code を終了します。`Assets` フォルダがある場所へ移動して、起動し直します。

## Q. 解決しない場合はどうすればよいですか。

[GuidGraph の Issues](https://github.com/murnana/unity-guidgraph/issues) で報告できます。報告は誰でも読めます。仕事の情報やファイル名は書かないでください。
