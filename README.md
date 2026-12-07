# 西海ハンディ releases

アプリ内アップデート用の APK 配布リポジトリ。各 Release に `saikai-handy.apk` と `version.txt`（versionCode）を添付する。

## 更新方法

`saikai-handy.apk` と `version.txt`（versionCode の数字 1 行）を main に上書きコミットするだけ。アプリは起動時に
`https://raw.githubusercontent.com/jyh9521/saikai-handy-release/main/version.txt` を確認する。
