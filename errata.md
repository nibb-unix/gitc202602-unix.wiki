* (2026/2/2 14:40 更新)

## バイオインフォマティクス 基本ツール（後半）
講義資料の更新および、事前の環境構築（BLASTのインストール）と追加データのダウンロードについて、以下の通り追記・修正があります。

### 追加データのダウンロード
講義で使用する以下の追加ファイルをダウンロードし、作業ディレクトリ(gitc/data/5.2_blast)に配置してください。
<br>（リンク先の "Download raw file" アイコンからダウンロード可能です）

* [spo_all.fa](https://github.com/nibb-unix/gitc202602-unix/blob/main/documents/spo_all.fa)
* [sce_chr1.fa](https://github.com/nibb-unix/gitc202602-unix/blob/main/documents/sce_chr1.fa)

### ツールのインストール(BLAST)
講義までにBLASTのインストールをお願いします。OSに合わせて以下のコマンドを実行してください。

* Mac(Homebrew)
  * ```brew install blast```
* Windows (WSL / Ubuntu)
  * ```sudo apt install blast```