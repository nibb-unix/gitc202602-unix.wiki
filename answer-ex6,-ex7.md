### 復習問題６　エディタとスクリプト

1. テキストを参照せよ。
2. 省略
3. 実⾏結果は以下のようになる。実⾏できない(Permission denied 等が出る)場合、```chmod u+x example4.sh``` として実⾏権を付与すること。

    ```
    The number of exons:
    45122 line.tmp
    ```

4. 以下に⼀例を挙げる。この例では最後に.tmp ファイルをrm コマンドで消去するようにしている。

    ```
    #!/bin/sh
    param=$1
    grep "${param}" human_chr1.gtf > line.tmp
    echo "The number of ${param}s:"
    wc -l line.tmp
    rm line.tmp
    ```
5. 省略 操作がわからなくなったらテキストを参照

6. 修正された exampleEX.sh は下記の通りとなる

```
#!/bin/sh

# リスト内のファイルを順番にチェックする
for f in human_chr1.gtf missing.txt; do  # 修正1: ; do を追加
    if [ -f "$f" ]; then                 # 修正2: [ ] の内側にスペースを追加
        echo "$f を発見しました。"
        wc -l "$f"                       # 修正3: 変数 $f に修正
    else
        echo "$f は見つかりません。"
    fi
done
```
* 修正点1 (do の不足):
  * for 文の行末には `; do` をつけるか、次の行に `do` を記述する必要がある。これがないとループが開始されない。
* 修正点2 ([ ] のスペース):
  * if 文の条件式を書く際、[ の直後と ] の直前には必ず半角スペースが必要。[-f ...] のように詰めて書くとエラーになる。
* 修正点3 (変数の $ 忘れ):
  * wc -l f と書くと、変数 f の中身（ファイル名）ではなく、単に "f" という名前のファイルを探しに行ってしまう。変数の中身を参照するには "$f" と記述する。

### 復習問題7 UNIX によるテキストファイル処理

1. ```grep '^@' ex7.sam```

1. ```grep -v '^@' ex7.sam > ex7_2.sam```

1. ```awk '{print $2}' ex7_2.sam```

1. ```awk '{print $2}' ex7_2.sam | sort | uniq```

5. <u>＊</u>　２カラム⽬の値が「4」である、フラグメント名を抽出することになる
    * ```awk '$2==4 {print}' ex7_2.sam | awk '{print $1}'```