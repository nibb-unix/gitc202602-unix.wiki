### 復習問題5.3  BLAST

1. 
   1.
      ```
       M  I  V  F  V
       L  S  I  Y  V
      +2 -2 +3 +3 +4  = 10
      ```

2. 
      ```
      blastp -query spo_all.fa -db sce -num_threads 8 -outfmt 6 -evalue 0.001 -max_target_seqs 10 > spo_sce.blastout
      ```
3.
   1.
      ```
      formatdb -in sce_chr1.fa -out sce_chr -dbtype nucl
      ```

   1.
      ```
      tblastn -query sce.fa -db sce_chr1 -outfmt 6 -num_threads 4 > sce_chr1.blastout
      ```

    1. a) UNIXコマンドで実行する場合
    ```
    awk '$3>=98{print}' sce_chr1.blastout | sort -k 9,9n | head -6
    ```
   b) Rで実行する場合
    ```
    blast <- read.table("sce_chr1.blastout")
    blast98 <- subset(blast, V3 >= 98)  # ３カラム目が98以上
    head( blast98[ order(blast98$V9), ] )      # 9カラム目でソートして先頭行を表示
    ```
    結果ファイルの先頭は以下の様になっている。
    ```
    sce:NP_076873.1 sce:I   100.000 42      0       0       1       42      1935    1810    1.47e-25        89.7    100
    sce:NP_010831.3 sce:I   98.947  95      1       0       26      120     2094    1810    2.89e-62        198     79
    sce:NP_009332.1 sce:I   100.000 120     0       0       1       120     2169    1810    1.48e-63        202     100
    sce:NP_010865.1 sce:I   98.333  120     2       0       1       120     2169    1810    2.10e-62        198     100
    sce:NP_011253.1 sce:I   100.000 120     0       0       1       120     2169    1810    1.48e-63        202     100
    sce:NP_011810.1 sce:I   98.333  120     2       0       1       120     2169    1810    2.10e-62        198     100
    ```

    
