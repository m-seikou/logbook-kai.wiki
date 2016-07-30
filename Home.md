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

### sshのX11フォワードでやってみる

ものすごく遅い。

### NFSでログディレクトリをマウント

わりと快適