# 西海ハンディ releases

アプリ内アップデート用の APK 配布リポジトリ。

| ファイル | 内容 |
|---|---|
| `saikai-handy.apk` | 最新版 APK（常に 1 つだけ） |
| `version.txt` | 最新版の versionCode（数字 1 行） |
| `archive/` | 過去の APK（`saikai-handy-v<versionName>-build<versionCode>.apk`） |

現在の最新版：**v1.5.1.16**（build 46）

## 更新ルール

1. 直前の `saikai-handy.apk` を `archive/saikai-handy-v<versionName>-build<versionCode>.apk` に移動する。
2. 新しい APK を `saikai-handy.apk` として置き、`version.txt` を新しい versionCode に書き換える。
3. versionCode は必ず前回より大きくする（表示用の versionName とは別。小さいとアプリが更新を検出せず、上書きインストールもできない）。

アプリは起動時に `https://raw.githubusercontent.com/jyh9521/saikai-handy-release/main/version.txt` を確認する。
