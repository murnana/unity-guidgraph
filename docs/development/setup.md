# 開発環境のセットアップ

GuidGraph を開発する人向けに、ソースの取得から、手元のソースを Claude Code で使うまでを説明します。使うだけの場合は、[利用者マニュアル](../manual/README.md)を見てください。

進め方と守る制約は [CONTRIBUTING.md](../../CONTRIBUTING.md) にあります。

## 必要なもの

- Git
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- Node.js(`claude-plugins/` のテストを実行する場合)

Unity Editor は必要ありません。

## ソースを取得する

変更を送る場合は、先にリポジトリを fork し、下の URL を自分の fork に置き換えます。

```sh
git clone https://github.com/murnana/unity-guidgraph.git
```

```sh
cd unity-guidgraph
```

作業ブランチは `develop` から作ります。

```sh
git switch develop
```

## ビルドとテスト

`10.` で始まる番号が表示されることを確認します。

```sh
dotnet --version
```

`dotnet` が見つからない場合は、PATH に追加します。次は `~/.dotnet` に入れた場合の例です。

macOS:

```sh
export PATH="$HOME/.dotnet:$PATH"
```

Windows(PowerShell):

```powershell
$env:PATH = "$HOME\.dotnet;$env:PATH"
```

ビルドします。

```sh
dotnet build
```

テストを実行します。実際の Unity プロジェクトを使うテストは、フィクスチャがないとスキップされます([fixtures.md](fixtures.md))。

```sh
dotnet test
```

Claude Code プラグインのテストは、`claude-plugins` フォルダで実行します。

```sh
node --test
```

## ソースから実行する

[CLI リファレンス](../manual/reference/cli.md)の例の `guidgraph` を、`dotnet run --project src/Analyzer --` に置き換えます。

```sh
dotnet run --project src/Analyzer -- analyze "<Unity プロジェクト>" --db graph.db
```

`<` と `>` で囲んだ部分は、記号ごと自分の場所に置き換えます。

## 手元のソースを Claude Code に登録する

調べる Unity プロジェクトのフォルダへ移動し、命令を1行で入力します。場所はすべて絶対パスで書きます。`"` の中の `~` は置き換わらないため、`~` は使いません。Windows の PowerShell での動きは未確認です。

```sh
claude mcp add guidgraph -- dotnet run --project "<ソースのフォルダ>/src/Analyzer" -- serve --db "<graph.db>" --project "<Unity プロジェクト>"
```

- 登録の確認:`claude mcp list`
- 登録の削除:`claude mcp remove guidgraph`
- 起動時に `dotnet` が見つからない場合は、命令の `dotnet` を絶対パスにして登録し直します。
