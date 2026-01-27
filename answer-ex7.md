### 復習問題7 UNIX によるテキストファイル処理

1. ```grep '^@' ex7.sam```

1. ```grep -v '^@' ex7.sam > ex7_2.sam```

1. ```awk '{print $2}' ex7_2.sam```

1. ```awk '{print $2}' ex7_2.sam | sort | uniq```

5. <u>＊</u>　２カラム⽬の値が「4」である、フラグメント名を抽出することになる
    * ```awk '$2==4 {print}' ex7_2.sam | awk '{print $1}'```