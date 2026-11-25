# アンインストール

GuidGraph を消す方法です。次の順に進めます。

1. [プラグインを消す](#1-プラグインを消す)(Claude Code に追加した機能)
2. GuidGraph 本体を消す([Windows](#2-guidgraph-本体を消すwindows) / [macOS](#2-guidgraph-本体を消すmacos))

プラグインだけを消すこともできます。本体だけを消すと、プラグインは動かなくなります。

会社や学校のパソコンでは、先に管理者の許可を得てください。Unity のプロジェクトは削除されません。

## 1. プラグインを消す

命令は、Windows では「PowerShell」、Mac では「ターミナル」に入力します。

先に、グラフ(調べた結果のファイル)を消すか残すかを決めます。次の2つの命令は、**どちらか一方だけ**を実行します。

グラフも消す場合:

```sh
claude plugin uninstall unity-guidgraph@murnana-claude-code-plugin
```

グラフを残す場合:

```sh
claude plugin uninstall unity-guidgraph@murnana-claude-code-plugin --keep-data
```

完了の表示を確認します。【要確認:表示される文】

## 2. GuidGraph 本体を消す(Windows)

1. Claude Code をすべて終了します。
2. 「設定」を開き、「アプリ」の「インストールされているアプリ」を開きます。【要確認:画面の表示】
3. 一覧の「GuidGraph」で「アンインストール」を選びます。【要確認:画面の表示】
4. 画面の案内に従って進めます。管理者の許可を求められた場合は、許可します。【要確認:表示される画面】
5. PowerShell を閉じて開き直し、次の命令を入力します。`guidgraph` が見つからないという内容が表示されれば、消えています。【要確認:表示される文】

   ```powershell
   guidgraph --help
   ```

Windows の場合は、これで終わりです。最後の「残るファイル」を確認してください。

## 2. GuidGraph 本体を消す(macOS)

**次の命令は、ファイルをすぐに削除します。ごみ箱には入らず、元に戻せません。** コピーして貼り付け、書き換えずに実行します。

パスワードを聞かれた場合は、Mac の管理者のパスワードを入力します。入力した文字は画面に表示されません。【要確認:操作】

手順2と3は、何も表示されなければ削除できています。

1. Claude Code をすべて終了します。
2. GuidGraph のプログラムのフォルダを削除します。

   ```sh
   sudo rm -rf /usr/local/lib/guidgraph
   ```

3. `guidgraph` 命令の入口(リンク)を削除します。

   ```sh
   sudo rm /usr/local/bin/guidgraph
   ```

4. Mac に残っている、入れた記録を削除します。

   ```sh
   sudo pkgutil --forget com.murnana.guidgraph
   ```

5. ターミナルを閉じて開き直し、次の命令を入力します。`guidgraph` が見つからないという内容が表示されれば、消えています。【要確認:表示される文】

   ```sh
   guidgraph --help
   ```

## 残るファイル

自分で場所を指定して作ったグラフは、残ります。不要な場合は、自分で削除してください。

Claude Code と Node.js は残ります。ほかで使わない場合は、それぞれの公式の説明に従って消してください。
