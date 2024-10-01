# はじめに

開発環境として Android Studio を利用し、インストール後の各種設定は準備されていることを前提にした手順となります。

# 対応バージョン

- Android 8.0 以降(API Level 26)

# 導入の流れ

- SDKのバイナリファイルを[ダウンロード](https://github.com/Locationvalue/arutana_Android_SDK/raw/refs/heads/main/libs/arutana-0.0.14.aar)ください。

#### プロジェクトに SDK を追加

1. File > New > New Module > Import.JAR/.AAR Package を選択する
2. ダウンロードした `arutana-x.x.x.aar` を選択する
3. プロジェクトツールウィンドウ（Project ビュー）で、追加したモジュールを選択し、右クリック > `Open Module Settings` を選択する
4. アプリモジュールを選択し、`Dependencies`タブから「+」ボタンを押し、`Module Dependency`を選択する
5. `:arutana-x.x.x` を選択する

# 2. AndroidManifest.xml を修正する

ハードウェアアクセラレーションを有効にしてください。
ハードウェアアクセラレーションを有効にするには、AndroidManifest.xml で”android:hardwareAccelerated“属性の値を true に設定します。
以下設定例です。

```
<application
  android:hardwareAccelerated="true">
    (省略)
</application>
```

# 3. 依存するライブラリを追加する

依存するライブラリを追加します。
必要なライブラリは以下のとおりです。

- libs.browser: 広告をクリックした際にアプリ内ブラウザを起動するために利用

**build.gradle**:
```
dependencies {
    implementation libs.browser // 広告クリック時の動作に必要
    implementation libs.androidx.lifecycle.process // SDKの制御に必要
}
```