### 復習問題５add バイオインフォマティクス基本ツール(Seqkit編）

**計算機を利用する受講生と自分のPCを利用する聴講生では演習環境に差が生じるため、各問題において作業ディレクトリを適宜読み替えること。**<br>
例:  ```~/gitc/data/5_ngs_seqkit``` 等と記載している場合、利用者各自の判断で ```~/Desktop/gitc/data/5_ngs_seqkit``` と読み替える など。

```~/gitc/data/5_ngs_seqkit``` に移動せよ 

---

data set
```
test.fq
test.fa
test2.fa
ids.txt
regions.bed
dup_details.txt
hifi1000.fastq
```


## 1. stats コマンド：統計・概観
データの全体像（本数、長さ、クオリティなど）を把握する。

### 1-1.	基本統計
```
seqkit stats test.fa
```
file, format, type, num_seqs, sum_len, min_len, avg_len, max_len
の統計指標を表示

### 1-2.	基本統計 (全項目)
```
seqkit stats -a test.fa
```
全ての統計指標を表示
-a (all): 
1-1に加えQ1, Q2, Q3, sum_gap, N50, N50_num, Q20(%), Q30(%), AvgQual, GC(%), sum_n
など詳細を表示

### 1-3.	TAB区切りで出力
```
seqkit stats -aT test.fa
```
-T:　タブ区切りテキストにする

### 1-4.	パイプでunixコマンドcutに繋ぎ、必要情報だけを出力
```
seqkit stats -aT test.fa|cut -f 1,2,3,4,5,6,7,8,9,10,11,12,13,14
```		

### 1-5.	並列処理による高速化
```
seqkit stats -j 4 test.fa
```
-j : 使用スレッド数（デフォルト4）, 巨大ファイル時に利用、あまり効果ないようだ

### 1-6.	圧縮ファイルの自動認識
```
seqkit stats test.fa.gz
```
.gz を解凍せずにそのまま利用できる。





```















```2D2L_rep1_R1.fastq``` と ```2D2L_rep1_R2.fastq``` ファイルはアラビドプシスの発芽・緑化後の芽⽣えをサンプリング、ライブラリー作製した paired-end read (76base x2) の RNA-Seq の⽣リードの fastq ファイルである。```cutadapt``` のパラメータは以下を参考にせよ。

```
-q 30
-O 7
-m 50
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA
-A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT
```

1.
    1. 上記のパラメータを用い、```2D2L_rep1_R1.fastq``` と ```2D2L_rep1_R2.fastq``` を paired-endでの ```cutadapt``` にかけよ。
    1. ```cutadapt``` のlog を⾒て、pass したpair 数、quality trim されたbase 数を調べよ。
    1. ```cutadapt``` 処理前後の fastq ファイルを ```less``` コマンド等で⾒⽐べよ
    1. ```wc``` コマンドで ```cutadapt``` 前後のread 数を調べよ。
    1. ```cutadapt``` 処理前後の fastq ファイルを ```fastqc``` にかけ、```cutadapt``` 処理による、低品質配列が除かれていることを確認せよ。

1. ```seqkit``` を使ってリードファイル ```ecoli.2.fastq```  ```ecoli.3.fastq``` の statistic 情報を確認せよ。

1. ```bowtie2``` を使って、リードファイル ```ecoli.2.fastq``` ```ecoli.3.fastq``` を、リファレンス ```eco``` にマッピングし、結果をファイル ```eco_ex.sam``` に出⼒せよ。その際、リードファイルはカンマ区切りで複数指定できることを使え。

1. ```samtools``` を使って、```eco_ex.sam``` を bam フォーマットに変換し、```eco_ex.bam``` として保存せよ

1. ```samtools``` を使って、```eco_ex.bam``` をソートし、```eco_ex_sorted.bam``` として保存せよ。現⾏ ```samtools``` は4および5 の作業は⼀度にできうるが過程確認のため、今回は個別に⾏う。

1. ```samtools``` を使って、```eco_ex_sorted.bam``` にインデックスを作成せよ
1. ```samtools``` を使って、```eco_ex_sorted.bam``` から以下の遺伝⼦にマップされたリードを取り出して数を数えよ。抽出された⾏を数えるには、```wc``` コマンドを使うこと。


|染⾊体名|開始位置-終了位置|遺伝⼦名|
| --------- | --------- | --------- |
|chr|337 - 2799|thrA|
|chr|4179268 - 4183296|rpoB|