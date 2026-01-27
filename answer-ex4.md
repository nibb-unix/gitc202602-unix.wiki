### 復習問題４ バイオインフォマティクスデータフォーマット

1.
    1. NCBI（```https://www.ncbi.nlm.nih.gov```）にアクセスし、```SRR073576``` で検索をかけ、情報を得ることができる。シングルリードであることが分かる。
    1. カレントディレクトリにsra 形式のファイルをダウンロードしたい場合

        ```
        prefetch SRR073576 --output-directory .
        ```

    3. 今回はシングルリードなので、```--split-files``` オプションはなくても良い

        ```
        fastq-dump SRR073576.sra
        ```

        * 補⾜：```fastq-dump``` コマンドはアクセッション番号を指定して直接fastq データを取ることも可能である。

        ```
        fastq-dump SRR073576
        ```

2.
    1. 第21 染⾊体
    1. 41 ( ```wc ex4.bed``` )
    1. 4
    1. 33031813, 33025906

3.
    1. ```bed <- read.table("ex4.bed", header=F, sep="\t")```,　```head(bed)```
    1. ```table(bed[,10])```

4.
    1. 10
    1. 3