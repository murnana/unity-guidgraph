# アンインストール(プラグインを消す)

Claude Code に追加した GuidGraph のプラグインを消す方法です。Windows と macOS で同じ命令を使います。命令は、Windows では「PowerShell」、Mac では「ターミナル」に入力します。

**次の命令は、グラフも削除します。** Unity のプロジェクトは削除されません。

```sh
claude plugin uninstall unity-guidgraph@murnana-claude-code-plugin
```

グラフを残す場合は、代わりに次の命令を入力します。

```sh
claude plugin uninstall unity-guidgraph@murnana-claude-code-plugin --keep-data
```
