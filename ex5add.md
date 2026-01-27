### 復習問題５add バイオインフォマティクス基本ツール(Seqkit編）

問題と解答を対にしています。
seqkitでこのようなことが出来る！という理解を深めて下さい。

**計算機を利用する受講生と自分のPCを利用する聴講生では演習環境に差が生じるため、各問題において作業ディレクトリを適宜読み替えること。**<br>
例:  ```~/gitc/data/5_ngs_seqkit``` 等と記載している場合、利用者各自の判断で ```~/Desktop/gitc/data/5_ngs_seqkit``` と読み替える など。

```~/gitc/data/5_ngs_seqkit``` に移動せよ 

---

data set
```
test.fq
test.fa
test2.fa
ids.txt
regions.bed
dup_details.txt
hifi1000.fastq
```
また一部演習はtempolaryのファイルを作成して進める。


## 1. stats コマンド：統計・概観
データの全体像（本数、長さ、クオリティなど）を把握する。

### 1-1.	基本統計
```
seqkit stats test.fa
```
file, format, type, num_seqs, sum_len, min_len, avg_len, max_len
の統計指標を表示

### 1-2.	基本統計 (全項目)
```
seqkit stats -a test.fa
```
全ての統計指標を表示
-a (all): 
1-1に加えQ1, Q2, Q3, sum_gap, N50, N50_num, Q20(%), Q30(%), AvgQual, GC(%), sum_n
など詳細を表示

### 1-3.	TAB区切りで出力
```
seqkit stats -aT test.fa
```
-T:　タブ区切りテキストにする

### 1-4.	パイプでunixコマンドcutに繋ぎ、必要情報だけを出力
```
seqkit stats -aT test.fa|cut -f 1,2,3,4,5,6,7,8,9,10,11,12,13,14
```		

### 1-5.	並列処理による高速化
```
seqkit stats -j 4 test.fa
```
-j : 使用スレッド数（デフォルト4）, 巨大ファイル時に利用、あまり効果ないようだ

### 1-6.	圧縮ファイルの自動認識
```
seqkit stats test.fa.gz
```
.gz を解凍せずにそのまま利用できる。

## 2. seq コマンド：配列操作・変換・基礎フィルタ
変換、整形、単純な条件フィルタリングを行います。

### 2-1. 逆相補鎖 (Reverse Complement)
```
seqkit seq -r -p test.fa
```
-r (reverse): 逆順, -p (complement): 相補鎖。
### 2-2. DNA → RNA変換
```
seqkit seq --dna2rna test.fa
```
T を U に変換。
### 2-3. RNA → DNA変換　　これも与えたファイルの始めがDNAだとそこでRNA配列でないと出て変換しないのでtest.faではダメ
```
echo -e ">tmp1_rnaseq\nAUGCCGU" > tmp1.fa   #tempolaryにtmp1.faを作成
seqkit seq --rna2dna tmp.fa
```
U を T に変換。
### 2-4. 小文字化
```
seqkit seq -l test.fa
```
-l (lower-case): 全て小文字に。
### 2-5. 大文字化
```
seqkit seq -u test.fa
```
-u (upper-case): 全て大文字に（ソフトマスク解除）。
### 2-6. 行化 
```
seqkit seq -w 0 test.fa　　　これはこのテストデータでは見ても違いが分からんな。分かる長さにするのが良い
```
w 0: 改行幅を0（無制限）にして1行にする。
### 2-7. 折り返し
```
seqkit seq -w 12 test.fa
```
-w 12: 12文字ごとに改行を入れる（標準的なFASTA）。
### 2-8. ギャップ除去
```
echo -e ">test1_rna\nATG .-CCGT" > tmp2.fa   #tempolaryにtmp2.faを作成
seqkit seq -g tmp2.fa
```
-g (remove-gaps): - や . やスペースを削除。
### 2-9. 最短長フィルタ
```
seqkit seq -m 100 test.fa 
```
-m (min-len): 100bp未満を除外。
### 2-10. 最長長フィルタ
```
seqkit seq -M 1000 test.fa
```
-M (max-len): 1000bp超を除外。
### 2-11. クオリティフィルタ
```
seqkit seq -Q 20 test.fq
```
-Q (min-qual): 平均クオリティが20未満のリードを破棄。
### 2-12. 空配列の除去
```
seqkit seq -m 1 test.fa
```
長さが0の配列を除くには最小長1を指定。
### 2-13. 名前のみ出力
```
seqkit seq -n test.fa
```
-n (name): 配列を表示せずIDのみ出力。
### 2-14. 配列のみ出力
```
seqkit seq -s test.fa
```
-s (seq): ヘッダーを表示せず配列のみ出力。
### 2-15. IDのみ抽出（Description削除）
```
seqkit seq -i test.fa
```
-i (only-id): ヘッダーの最初のスペース以降（説明文）を削除

## 3. grep コマンド：検索・抽出
IDや配列パターンに基づく抽出と除外を行います。

### 3-1.	IDリストによる抽出
```
seqkit grep -f ids.txt test.fa
```
-f (pattern-file): IDリストファイルを指定。
### 3-2.	IDリストによる除外
```
seqkit grep -v -f ids.txt test.fa
```
-v (invert-match): マッチしないものを出力。
### 3-3.	正規表現によるID検索
```
seqkit grep -r -p "^Chr\d+" test.fa
```
-p (search pattern):パターン検索
-r (use-regexp): パターンを正規表現として扱う。
### 3-4.	部分一致検索
```
seqkit grep -p "seq1" test.fa
```
デフォルトは部分一致。完全一致させたい場合は正規表現 ^seq1$ を使う。
### 3-5.	フルヘッダー検索
```
seqkit grep -n -p "mitochondria" test.fa
```
-n (by-name): IDだけでなくDescriptionも含めて検索される。test.faにはないという結果。
### 3-6.	配列モチーフ検索
```
seqkit grep -s -r -p '"A{3,}"' test.fa
```
-s (by-seq): ヘッダーではなく配列中身を検索。Aの3連などを探す。正規表現の記述括りに注意
### 3-7.	ミスマッチ許容検索
```
seqkit grep -s -m 1 -p "ATGC" test.fa
```
-m (mismatches): 1塩基違いまで許容して検索。
### 3-8.	Nを含む配列の除外
```
seqkit grep -s -v -p "N" test.fa
```
クオリティコントロールでNを含むリードを捨てる際によく使う
### 3-9.	大文字小文字無視
```
seqkit grep -s -i -p "atgc" test.fa
```
-i (ignore-case): ケースインセンシティブ検索

## 4. fx2tab / tab2fx コマンド：表形式変換・メタデータ抽出
FASTA/Qをタブ区切りテキストに変換し、長さやGC含量などの情報を抽出します。

### 4-1.	基本のTab変換
```
seqkit fx2tab test.fa
```
tab区切りの出力
### 4-2.	長さとGC含量の算出
```
seqkit fx2tab -l -g test.fa
```
-l (length), -g (gc): 列を追加して出力
### 4-3.	名前・GC・長さのみ（配列なし）
```
seqkit fx2tab -l -g -n -i test.fa
```
-n (name): 名前を出力, -i (only-id): IDのみ
### 4-4.	特定塩基の含有率カウント
```
seqkit fx2tab -B A test.fa
```
-B (base-content): 指定した塩基（Aなど）の数をカウント
### 4-5.	ヘッダー行の追加
```
seqkit fx2tab -H -l test.fa
```
-H (header-line): 1行目に列名を出力（Pandas/R読み込み用）
### 4-6.	平均クオリティ値の算出
```
seqkit fx2tab -q -n -i test.fq
```
-q (avg-qual): FASTQの平均クオリティ値を算出
### 4-7.	配列ハッシュ値の計算
```
seqkit fx2tab -s test.fa
```
-s (seq-hash): 配列のMD5ハッシュなどを計算（重複チェック用）

## 5. subseq コマンド：部分配列抽出
座標を指定して配列の一部を切り出します

### 5-1.	先頭からの切り出し
```
seqkit subseq -r 1:10 test.fa
```
-r (region): 1-based index で指定
### 5-2.	末尾からの切り出し
```
seqkit subseq -r -10:-1 test.fa
```
マイナス指定で末尾からカウント。
### 5-3.	BEDファイルによる切り出し
```
seqkit subseq --bed regions.bed test.fa
```
--bed: chr start end 形式のファイルで指定。
bed formatでの塩基の数え方に注意
### 5-4.	フランキング領域（上流・下流）
```
seqkit subseq --bed regions.bed -u 10 -d 10 test.fa
```
-u (up-stream), -d (down-stream): 指定領域の前後を含める。
### 5-5.	先頭トリミング(シーケンスreadとすべきでないものが含まれている場合)
```
seqkit subseq -r 20:-1 test.fa
```
先頭19bpを捨てて、20bp目から最後までを取得。

## 6. replaceコマンド：置換・変異・編集
ヘッダーや配列内容を書き換えます。
【replace: ヘッダー・配列の正規表現置換】 
### 6-1. IDのシンプル化
基本的にheaderがdefault
-sにすると配列が置換される
```
seqkit replace -p "\s.+" -r "" test.fa
```
最初のスペース以降を空文字に置換して削除。
### 6-2. 正規表現によるID書き換え
```
seqkit replace -p "^(seq\d+).*" -r '$1' test.fa
キャプチャグループ $1 を使ってIDを書き換える。
```
### 6-3. 連番IDの付与
```
seqkit replace -p ".+" -r "read_{nr}" test.fa
```
 {nr} は連番変数。read_1, read_2... となる。
### 6-4. 配列内の塩基置換 (Nマスク)
```
seqkit replace -s -p "N" -r "A" test.fa
```
-s (seq): IDではなく配列を対象にする。NをAに置換。
### 6-5. 特定モチーフのマスク
```
seqkit replace -s -p "ATGC" -r "NNNN" test.fa
```
制限酵素サイトなどをNでマスク等に活用。

## 7. mutate コマンド：置換・変異・編集
【mutate: ポイント変異・編集】
### 7-1. ポイント変異導入 
```
seqkit mutate -p 10:A test.fa 
```
-p (point): 10番目の塩基をAにする
### 7-2. 配列の削除 (Deletion)			範囲指定の記述を誤っている、修正した
```
seqkit mutate -d 2:3 test.fa
```
-d (delete): 2-3番目の2塩基削除
### 7-3. 配列の挿入 (Insertion)
```
seqkit mutate -i 5:TTT test.fa
```
-i (insert): 5番目にTTTを挿入

## 8. locate / amplicon コマンド：パターン検索　　まだ未検証、これ優先度低い
配列上の特定の場所を探します。 DNA配列だけのtest2.faを使う必要がある

### 8-1. モチーフ位置の検索
```
seqkit locate -p "ATGC" test2.fa	
```
出力: seqID, patternName, strand, start, end, matched
### 8-2. 縮重塩基を含む検索
```
seqkit locate -p -d "RGY" test2.fa	マッチするものが複数ある配列に変更、説明も入れた
```
Option: -d (degenerate): R(A/G), Y(C/T)などIUPAC codeを解釈する。
### 8-3. ミスマッチ許容位置検索
```
seqkit locate -m 1 -p "ATGC" test2.fa
```
-m: ミスマッチ数。
### 8-4. BED形式での出力
```
seqkit locate -p "ATGC" --bed test2.fa
```
--bed: 結果をBEDファイルとして出力。
### 8-5 In-Silico PCR (産物抽出)			配列を変えた
   seqkit amplicon -F ATG -R AAC test2.fa
   -F (forward), -R (reverse): プライマーを指定。
### 8-6 増幅領域のみ出力（トリミング）
```
seqkit amplicon -F ATG -R AAC --bed test2.fa
```
プライマー領域を除いた増幅部分の座標を取得。
### 8-7 ミスマッチ許容PCR
```
seqkit amplicon -m 2 -F ATG -R AAC test2.fa
```
プライマーのマッチングを緩くする。
### 9. split コマンド：ファイル分割
巨大なファイルを扱いやすいサイズに分割します。
### 9-1. 部分数指定分割
```
seqkit split -p 4 test.fa
```
-p (parts): 4ファイルに均等分割。
### 9-2. 配列数指定分割
```
seqkit split -s 1000 test.fa
```
-s (size): 1ファイルあたり1000配列に分割。
### 9-3. IDごとの分割
```
seqkit split -i test.fa
```
-i (by-id): 1配列1ファイルにする。
### 9-4. IDの接頭辞による分割
```
seqkit split --by-id-prefix 3 test.fa
```
解説: IDの先頭3文字が同じものを同じファイルに。

## 10. sample / shuffle / sort コマンド：順序と抽出
データの並び替えやサンプリングを行います。

### 10-1. 個数サンプリング
```
seqkit sample -n 100 test.fa
```
-n (number): 100本をランダム抽出。
### 10-2. 割合サンプリング
```
seqkit sample -p 0.1 test.fa
```
-p (proportion): 10%を抽出。
### 10-3. シード固定サンプリング
```
seqkit sample -p 0.1 -s 11 test.fa
```
-s: 乱数シード。再現性確保に必須。
### 10-4. シャッフル
```
seqkit shuffle -s 23 test.fa
```
-s: 乱数シード。再現性確保に必須。
順序をランダムに混ぜる。
### 10-5. 長さソート（昇順）dupがあるデータだと動かないようだ。
```
seqkit sort -l test.fa
```
 -l (by-length).
### 10-6. 長さソート（降順）dupがあるデータだと動かないようだ。
```
seqkit sort -l -r test.fa
```
-r (reverse).
### 10-7. 名前ソート　dupがあるデータだと動かないようだ。
```
seqkit sort -n test.fa
```
-n (by-name).
### 10-8. 配列ソート　dupがあるデータだと動かないようだ。
```
seqkit sort -s test.fa
```
-s (by-seq): 配列文字列でソート（重複確認前などに）。
### 10-9. 2段階ソート　dupがあるデータだと動かないようだ。
```
seqkit sort -l -n test.fa
```
長さでソートし、同じ長さなら名前でソート。
## 11. translate コマンド：翻訳
DNAをアミノ酸配列に変換します。
### 11-1. 標準翻訳
```
seqkit translate test.fa
```
Standard Genetic Code (table 1) を使用。
### 11-2. 翻訳テーブル指定
```
seqkit translate -T 2 test.fa
```
-T: NCBI Genetic Code番号（2=脊椎動物ミトコンドリアなど）。
### 11-3. フレーム指定
```
seqkit translate -f 3 test.fa
```
-f: 1, 2, 3, -1, -2, -3 を指定可能。
### 11-4. ストップコドンの除去
```
seqkit translate --trim test.fa
```
--trim: 末尾の * を削除して出力。






















|染⾊体名|開始位置-終了位置|遺伝⼦名|
| --------- | --------- | --------- |
|chr|337 - 2799|thrA|
|chr|4179268 - 4183296|rpoB|