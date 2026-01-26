### 復習問題１ UNIX 基本コマンド

「；」は、コマンドの区切りを表し、```mkdir Human;  mkdir Mouse``` と
```
mkdir Human
mkdir Mouse
```
は同義となる。

1. アプリケーション ＞ ユーティリティ ＞ ターミナル
    1. ```cd ~/gitc/data/1_unix/exercise```
    1. ```pwd```
    1. ```ls```

<br>

2.
    1. ```mkdir test```
    1. ```cp *.fasta test```
    1. ```ls test```
    1. ```cd test```
    1. ```mkdir Human;  mkdir Mouse```
    1. ```mv *HUMAN.fasta Human;  mv *MOUSE.fasta Mouse```
    1. ```ls Human; ls Mouse```

<br>

3.
    1. ```cd Mouse```
    1. ```cat *.fasta```
    1. ```cat *.fasta > mouse.fasta```


<br>

4.
    1. ```grep '^>' mouse.fasta```
        * FASTA ファイルの配列名を表す⾏頭⽂字と、コマンド上におけるリダイレクトはどちらも「>」である。リダイレクトではなく⽂字であることを⽰すため '' で囲うこと。
    1. ```grep '^>' mouse.fasta > mouse_list```
    1. ```wc mouse_list```
    1. ```grep '^>' mouse.fasta | wc```

5. <u>＊</u>
    1. ```cd ..``` または ```cd ~/gitc/data/1_unix/exercise/test```
    1. ```tar zcvf human.tar.gz Human```
    1. ```tar ztvf human.tar.gz```
    1. ```rm -rf Human```


6. <u>＊</u>

    * ```find``` コマンドは検索の起点になるディレクトリパスを最初に指定し、評価式 ```-name``` の後ろにファイル名を指定することによって評価式に従ってディレクトリツリーを検索する。この時指定するファイル名にはワイルドカード等を使⽤したパターンマッチによる検索も可能。<br>
```find ~ -name 2D2L_rep1_R1.fastq```

        *（複数あるかもしれません）