1.	ファイルが 1,2,3,...の順に表示されるのはB)の方。
```
$ paste results/ecoli.{?,1?}.htseq > ecoli.count_all.tmp1
```

2.	cut で該当する列を抽出する。
```
$ cut –f 1,2,4,6,8,10,12,14,16,18,20,22,24 ecoli.count_all.tmp1 > ecoli_count_all.tmp2
```

3.	'_' で始まる行を除く。grep –v はマッチする行を除いて、それ以外の行を出力する。
```
$ grep -v '^_' ecoli_count_all.tmp2 > ecoli.count_all
```