復習問題5.3 BLAST

1. 以下はBLASTのアライメント出力の一部である。

      ```
      Query  1    MIVFVRFNSSHGFPVEVDSDTSIFQLKEVVAKRQGVPADQLRVIFAGKELRNDWTVQNCD  60
                  + ++V+ N+     V ++    I  +KE+VA + G+  D L++IFAGKEL +  T++ CD
      Sbjct  30   LSIYVKTNTGKTLTVNLEPQWDIKNVKELVAPQLGLQPDDLKIIFAGKELSDATTIEQCD  89
      ```

    1. アライメント先頭の、```MIVFV```と```LSIYV```の間の類似性スコアはいくらか。テキスト4ページのBLOSUM62類似性スコア行列を元に計算せよ。
    1. アライメント中央の行は、アミノ酸が一致したときにそのアミノ酸を表示するほか、類似性スコアが正のときに```+```と表示される。先頭5文字分についてこれを確認せよ。

2. 出芽酵母と分裂酵母の遺伝子（アミノ酸）配列比較について、講義では時間の都合で分裂酵母の一部の遺伝子のみをクエリに用いた。分裂酵母の全遺伝子の翻訳配列は spo_all.fa というファイルとしておいてあるので、これをクエリとして、出芽酵母の全遺伝子翻訳配列データベース (データベース名sceとして作成ずみ)に対して検索せよ。出力形式はタブ区切り (outfmt 6)とし、12カラムの標準の出力に加えて、データベース配列のタイトル行を付加すること(テキスト15ページ参照）。その他の検索のオプションは、講義で使ったもの（テキスト16ページ参照)を用いること。結果は、spo-sce.blastout に格納すること。

