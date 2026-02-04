### 復習問題7 UNIX によるテキストファイル処理

1. ```awk '{print $1}' spo-sce.blastout | head```

1. ```awk '$11 < 1.0e-10' spo-sce.blastout | head```

1. ```grep 'spo:NP_001018187.2' spo-sce.blastout```

1. ```awk 'prev!=$1{print; prev=$1}' sce-spo.blastout```

5. <u>＊</u>　該当するカラムは1,2,11,13番目になる。
    * ```awk 'prev!=$1{print $1,$2,$11,$13; prev=$1}' sce-spo.blastout```