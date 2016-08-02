# ビルドできるまでにやったこと

/pon.xml のコメントにある通り

```bash
# 以下の依存性は次のコマンドでmvn installすることで解決してください。
# ライブラリのダウンロード先  : https://www.free-decompiler.com/flash/download/
mvn install:install-file -Dfile="lib/ffdec_lib.jar" -DgroupId=ffdec -DartifactId=ffdec -Dversion=0 -Dpackaging=jar
mvn install:install-file -Dfile="lib/cmykjpeg.jar" -DgroupId=cmykjpeg -DartifactId=cmykjpeg -Dversion=0 -Dpackaging=jar
mvn install:install-file -Dfile="lib/LZMA.jar" -DgroupId=LZMA -DartifactId=LZMA -Dversion=0 -Dpackaging=jar
```

javafx がいる。
->openjdkからoracleのjdkに。

# 複数環境でのリソース共有

PC複数台(+android)でログなんかを共有できるように考える。

* グローバルIPを持ったサーバーがある
* クライアントは非固定IP

### sshのX11フォワードでやってみる

サーバーにsshで接続、サーバーをプロキシとして設定し画面はX11転送

* ものすごく遅い。
* クライアントにはsshターミナルだけ有ればOK
* sshでのXフォワードだけなんでそんなに難しくない
* androidからこのサーバー経由だとデータ収集だけは可能(logbook-kaiの起動はでいないのでお出かけ前に立ち上げる等

### NFSでログディレクトリをマウント

* 速度的に快適
* ログファイルの共有のみ
* androidからの操作を補足する手段がない
* windowsクライアントの場合、webdabなど、別の方法を考える
* 設定、やること多いくリスキーなものもある
* ファイル名が文字化けする(これはファイル名をasciiに変更して対応か?)

### UIとデータ収集&プロキシを分離する

* 究極的な根本解決
* プロキシ設定のみで複数の端末利用(android含む)をフォロー
* 開発規模がぁぁぁ

