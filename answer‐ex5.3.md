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

    1. UNIXコマンド
    ```
    awk '$3>=98{print}' sce_chr1.blastout | sort -k 9,9n
    ```
