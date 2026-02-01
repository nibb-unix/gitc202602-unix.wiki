### 復習問題５.1 バイオインフォマティクス基本ツール

1. ```seqkit stats ecoli.[23].fastq```
2. ```bowtie2 -x eco -U ecoli.2.fastq,ecoli.3.fastq -S eco_ex.sam```
    * ファイルのカンマ区切りの後にスペースを⼊れないこと
3. ```samtools view -bS eco_ex.sam -o eco_ex.bam```
4. ```samtools sort eco_ex.bam -o eco_ex_sorted.bam```
    * 4, 5 は現⾏samtools なら一括で可能 ```samtools sort eco_ex.sam –o eco_ex_sorted.bam```
5. ```samtools index eco_ex_sorted.bam```
6.     
    * ```samtools view eco_ex_sorted.bam chr:337-2799 | wc```　277 リード
    * ```samtools view eco_ex_sorted.bam chr:4179268-4183296 | wc```　1,015 リード