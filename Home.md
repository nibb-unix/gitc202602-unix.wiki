# NIBB GITC 2026 春 生命科学者のためのインフォマティクス入門

**2026年2月 開催**

基礎生物学研究所 ゲノムインフォマティクス・トレーニングコース (GITC)  
**生命科学者のためのインフォマティクス入門**

[公式HP@NIBB](https://www.nibb.ac.jp/gitc/2025-3rd/)

---

## 聴講参加のための環境構築について
コース開始前に、必ず以下の手順で環境を準備してください。

* [[聴講環境の構築|support]]

## 宿題
参加者の皆さんは、以下の宿題を終わらせてトレーニングコースにのぞんでください。

* [[宿題|homework]]

## 日程

* [[Program|program]]

---

## 講義資料
カラー版PDF (正常に表示されない場合はダウンロードしてご覧ください)

### 2/4分
* [演習環境への移動](https://github.com/nibb-unix/gitc202602-unix/blob/main/documents/%E6%BC%94%E7%BF%92%E7%92%B0%E5%A2%83%E3%81%B8%E3%81%AE%E7%A7%BB%E5%8B%95.pdf) (聴講生の方は1日目開始前までに必ず目を通してください)
* [GITC概要] 後日アップロードいたします。今しばらくお待ちください。
* [UNIX基本コマンド](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/1_unix.pdf)
* [R入門](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/2_R.pdf) 2/2(月) 09:40 内容更新
* [統計学入門](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/3_%E7%B5%B1%E8%A8%88%E5%AD%A6%E5%85%A5%E9%96%80.pdf)

### 2/5分
* [バイオインフォマティクス データフォーマット](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/4_format.pdf)
  * [[補足|suppl]] 公的データベースからのRNA-Seqデータのダウンロード
* バイオインフォマティクス 基本ツール
  * 前半 [バイオインフォマティクス 基本ツール](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/5.1_%E5%9F%BA%E6%9C%AC%E3%83%84%E3%83%BC%E3%83%AB.pdf)
  * 後半 [バイオインフォマティクス 基本ツール ホモロジー検索](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/5.2_BLAST.pdf) 2/2(月)09:40更新
    * 追加データのダウンロードをお願いします。(Download raw fileからダウンロード)
      * [spo_all.fa](https://github.com/nibb-unix/gitc202602-unix/blob/main/documents/spo_all.fa) 
      * [sce_chr1.fa](https://github.com/nibb-unix/gitc202602-unix/blob/main/documents/sce_chr1.fa)
    * BLASTのインストールをお願いします。
      * mac: ```blew install blast```
      * win: ```sudo apt install blast```
* [エディタとスクリプト](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/6_editor.pdf)
* [UNIXによるテキストファイル処理](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/7_text.pdf)
* [おわりに] 講義当日にアップロードいたします。

### 講義資料補足
* [macOSにおけるhomebrewの使い方](https://github.com/nibb-unix/gitc202602-unix/blob/main/documents/brew.pdf)
* [[ジョブ管理システムを介したジョブの実行|]]

> **講義資料、サンプルデータおよびZoomでの配信についての注意事項**
>
> * 使用する講義資料、サンプルデータおよび配信の著作権は基礎生物学研究所に帰属します。引用等のお問い合わせは内山准教授まで (uchiyama＠nibb.ac.jp：＠は半角に)
> * 使用する講義資料、サンプルデータおよび配信は個人的な使用範囲内でお使いいただけますが、営利目的での使用、複製、加工、転載、販売、再配布は一切禁止致します。
> * ダウンロードした講義資料、サンプルデータおよび配信に関連して参加者に直接的または間接的に発生する一切の損害（ハードウェア、ソフトウェアの破損、不具合等を含む。また、通常損害、特別損害、結果損害を問わない）および第三者からなされる請求について、基礎生物学研究所はその責任を一切負いません。

---

## 演習問題
* [[Exercise|exercise]]

## サンプルデータ
* [サンプルデータ](https://www.nibb.ac.jp/gitc/dataset/gitc202602.html)

## よくある質問
* [[FAQ|faq]]

## Errata (正誤表)
* [[Errata|errata]]

## アンケート
* [受講生(現地参加)の方]
* [聴講生(Zoom参加)の方]

---

## Web links

### 計算科学研究センター
* [RCCSホームページ](https://ccportal.ims.ac.jp/)

### R
* [R home](https://www.r-project.org/) : R本家サイト

### 次世代シーケンサー解析コマンド
* [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) : ショートリードのリファレンスデータへのマッピング
* [samtools](http://www.htslib.org) : マッピング結果ファイルの処理
* [HTSeq](https://htseq.readthedocs.io/en/latest/) : マッピング結果を領域ごとにカウント
* [Seqkit](https://github.com/shenwei356/seqkit) : 高速 FASTA/FASTQ 操作ツール
* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) : シーケンスのクオリティチェックツール
* [Cutadapt](https://cutadapt.readthedocs.io/en/stable/index.html) : アダプター配列を除去するツール

## 参考図書
自習による発展学習の参考に。

* **[マスタリングLinuxシェルスクリプト 第2版](https://www.oreilly.co.jp/books/9784814400119/)**
    * 高度なシェルスクリプト作成を目指す方に
* **[Rによる統計解析](https://www.ohmsha.co.jp/book/9784274067570/)**
    * インストールから実際の解析まで
* **[Rの基礎とプログラミング技法](https://www.maruzen-publishing.co.jp/item/b294191.html)**
    * Rプログラミングの基礎からパッケージ作成法まで
* **[改訂版RNA-Seqデータ解析　WETラボのための超鉄板レシピ](https://www.yodosha.co.jp/yodobook/book/9784758122672/)**
    * ヒトから非モデル生物まで 公共データの活用も充実 (2023年9月発行)
* **[次世代シークエンサーＤＲＹ解析教本 改訂第2版](https://hon.gakken.jp/book/1415809830)**
    * Macを使った解析の基本、Mac購入から設定等の情報も (2019年に全面改訂された)
* **[バイオサイエンスの統計学　正しく活用するための実践理論](https://www.nankodo.co.jp/g/g9784524220366/)**
    * 発行年月は古いですが、統計の基礎や検定の選び方について充実した教科書。分散を計算する際にn-1を使う証明も丁寧に記載されています。
* **[実験計画と分散分析のはなし【第3版】](https://www.juse-p.co.jp/products/view/995)**
    * こちらも発行年月は古いですが、実験計画法の入門書として簡単に概念を掴める良書。この本から次に本格的な実験計画法の教科書にステップアップしてください。