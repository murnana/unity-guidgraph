# テスト用のデータ(フィクスチャ)

テストの多くは、実際の Unity プロジェクトを解析して、件数や既知の参照が正しいかを確かめます。そのプロジェクトは Asset Store のコンテンツのため、**このリポジトリには含めていません**。テスト用のデータがない環境(CI を含む)では、それらのテストは `[FixtureFact]` / `[FixtureTheory]` によって**スキップ**(`Skipped` と表示)されます。実行されるのは、テストのコードに書いたデータだけで完結する単体テストです。

## データを用意して、すべてのテストを実行する

環境変数 `GUIDGRAPH_FIXTURES` に、次の構成のフォルダを指定します。

```
$GUIDGRAPH_FIXTURES/
├─ SampleProject/                  # Unity プロジェクト(Assets/ ProjectSettings/ Packages/)
├─ Addressables/                   # Addressables の設定一式(Assets/ からの相対位置で配置)
└─ unity-select-dependencies.txt   # AssetDatabase.GetDependencies の出力を保存したもの
```

macOS:

```sh
GUIDGRAPH_FIXTURES=/path/to/fixtures dotnet test
```

- `SampleProject/` — [Fantasy Kingdom in Unity 6 | URP](https://assetstore.unity.com/packages/essentials/tutorial-projects/fantasy-kingdom-in-unity-6-urp-298128) を Unity **6000.0.78f1** で開き、保存形式を Force Text にしてから、一部を削ったものです。テストの期待値は、削った後の内容に合わせて固定しています。そのため、Asset Store 版をそのまま置いても、件数を確かめるテストは一致しません。
- `SampleProject/Library/PackageCache` がある場合にだけ、PackageCache を必要とするテストも有効になります(Unity でプロジェクトを一度開くと作られます)。
- `Addressables/` — SampleProject の複製に `com.unity.addressables` 2.3.16 を追加し、Unity をバッチモード(画面を出さない実行)で動かして作った、設定、グループ、動作確認用のシーンです。登録されている項目は、SampleProject のアセットを指します。
- `unity-select-dependencies.txt` — 6 個のアセットに対する `AssetDatabase.GetDependencies` の結果です(アセット自身は除きます)。`UnitySelectDependenciesTests` が、解析結果との照合に使います。

## ルール

- テスト用の YAML は、実際の Unity Editor が出力したものです。**手作業でも AI でも、作成や編集をしないでください。** 変更が必要な場合は、プロジェクトを複製し(APFS のクローン機能など)、使い捨てのエディタスクリプトをバッチモードで実行して作り直します。
- テスト用のデータを使うテストを追加するときは、`[Fact]` ではなく `[FixtureFact]` を付けます。`Fixtures.SampleProject` などは、環境変数が未設定だと例外を発生させます。そのため、静的フィールドの初期化では参照せず、プロパティにしてください。
