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
 