# 復習問題３　統計学入門
## 検定、p値
#### 1. t検定における帰無仮説とp値をRを使って確認してみよう。
* 問1-1. nullPvaluesのヒストグラムを描き、この帰無仮説のもとのp値の分布を求めなさい。

```R
 hist(nullPvalues)
```
ヒストグラムのビンの幅を指定して再度ヒストグラムを描いてみる(breaks引数）。

```R
 hist(nullPvalues, breaks=seq(0,1, by=0.05))
```

* 問1-2. nullPvaluesのうち、0.05以下の検定はいくつあったか？　length, which等を使って確認しなさい。
```R
length(which(nullPvalues <= 0.05))
```

* 問1-3. このシミュレーションを再度行った際には同様な結果が得られるか？確認しなさい。
`sapply(1:1000, function(x) generate.null.t.test(200,3))`から再度行うことで確認できる。

```R
nullPvalues <- sapply(1:1000, function(x) generate.null.t.test(200,3))
hist(nullPvalues, breaks=seq(0,1, by=0.05))
length(which(nullPvalues <= 0.05))
```
（もう一歩踏み込んだ場合）上記を繰り返してp値が0.05以下となる頻度を調べてみる。

```R
NlowerThan0.05 <- sapply(1:100, function(x)
  length(which(sapply(1:1000, function(x) generate.null.t.test(200,3)) <= 0.05))
)
hist(NlowerThan0.05)
```

### 2. 以下はシロイヌナズナのトランスクリプトームデータからコサイン係数（類似度）を求め、あるコサイン係数が統計的にも有意かを調べる例です。
(コサイン係数については実践編の「多変量解析」の資料を参照）
相関係数が0ではないことを検定する方法は別にありますが、この例では「このデータが取りうるランダムな相関係数とは有意に異なるか」の２つの帰無仮説について調べます。
#### 2-1: データ中のある遺伝子の発現プロファイルと他のある遺伝子の発現プロファイルのコサイン係数が、データ内の数値から偶然得られる値とは有意に異なるかを_p_=0.05_を基準に評価する。

```R
library(coop)　　# コサイン係数を高速に計算する関数が含まれているcoopパッケージを呼び出す
```

まずは関数の定義を見ていきましょう。わかりにくそうな箇所はコメントをつけました。

```R
## function

# random sampling of values across samples:
# check whether or not observed correlation value can be observed in a random data

compute.null.cosine.gene <- function(row){
  x <- dat                             # 元の発現量比をオブジェクトxに代入（コピー）する
  #rownames(x) <- colnames(x) <- NULL  # この関数で作られる無作為化した発現量比データ(オフジェクトpermutated)は
                                       # サンプルをランダムに並び替えるので、サンプル名が残っていても意味がないので、お好みでNULLに置き換え
 
  permutated <- x                      # オブジェクトのコピー：　上記の行名・列名をNULLにしない場合はコードとして冗長　
  colnames(x) <- sample(colnames(x))　　　　 # サンプル名を無作為化

  permutated <- rbind(                 # サンプルの名前を無作為化した発現量比データの1行目を
    x[row,], permutated                # rbind関数でオブジェクトpermutatedに行として追加する
  )
  tcosine(permutated)[row,-row]        # 無作為化データからコサイン係数を計算し、計算結果を取り出す
}

# random sampling of correlations to collect correlation of random gene pairs:
# get distribution of correlation for random gene pairs to check a correlation 
# of interest is particularly high or low in the data
compute.null.cosine.genes <- function(alpha){
  rhoMatrix <- tcosine(dat)
  rhoDist   <- as.dist(rhoMatrix)

  nullCosines <- sample(rhoDist, nrow(dat), replace=TRUE)
  quantile(nullCosines, c(alpha/2, 1-alpha/2))
}
```

以下、計算を順に追っていきます。
まず、発現量比データの読み込みです。

```R
## main
dat <- read.delim("~/gitc/data/3_statistics/Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_full.txt", header=TRUE, row.names=1)
```

次に帰無仮説となるコサイン係数の分布と実測データのコサイン係数を求めます。
```R
nullCosineMatrixForGene  <- sapply(1:1000, function(x) compute.null.cosine.gene(1))

obs <- tcosine(dat)[1,-1]
```

次は、帰無仮説の相関係数（無作為化したデータから求めた相関係数）の大きい値から2.5パーセンタイルの値（ランダムに起きたと考えにくい値: p < 0.05の両側検定の場合は片側は0.025の値）を求め、閾値とします。

```R
RhoThreshold  <- round(quantile(nullCosineMatrixForGene, 0.975), 3) 
```

以上をまとめて可視化します。

```R
par(mfrow=c(2,1))
par(mar=c(4,4,1,1))
histData   <- hist(
  obs, main="", 
  xlab=expression(paste("Observed correlations (", italic(R), ")"))
)
abline(v=RhoThreshold, col="magenta")
labelX      <- RhoThreshold
labelString <- as.character(RhoThreshold)
text(x=RhoThreshold+0.05, y=max(histData$count), 
     label=expression(paste(italic("R")[p=0.05])),
     adj=c(1,1))
par(mar=c(5,4,1,1))
hist(nullCosineMatrixForGene,
  main="", 
  xlab=expression(paste("Null distribution (", italic(R), ")"))
)
abline(v=RhoThreshold, col="magenta")
```

#### 2-2.データ中のある遺伝子の発現プロファイルと他のある遺伝子の発現プロファイルのコサイン係数が、データ内の全ての遺伝子ペアから偶然得られる値とは有意に異なるかを_p_=0.05を基準に評価するための閾値となるコサイン係数を求める。

こちらも考え方は基本的には2-1と同じです。検定のモチベーションとして違うのは「データ内の全ての遺伝子ペアから偶然得られる値」を帰無仮説としているところです。

```R
## function
# random sampling of correlations to collect correlation of random gene pairs:
# get distribution of correlation for random gene pairs to check a correlation 
# of interest is particularly high or low in the data
compute.null.cosine.genes <- function(alpha){
  rhoMatrix <- tcosine(dat)
  rhoDist   <- as.dist(rhoMatrix)

  nullCosines <- sample(rhoDist, nrow(dat), replace=TRUE)
  quantile(nullCosines, c(alpha/2, 1-alpha/2))
}

## main
## 上記2-1から継続
nullCosineMatrixForGenes <- sapply(1:1000, function(x) compute.null.cosine.genes(0.05))
RhoThresholdAllGenes     <- rowMeans(nullCosineMatrixForGenes)

cat("Null correlation values at p-value in two-sided:", 
    RhoThresholdAllGenes, sep="\n")
```

ここで得られる両側検定の値は毎回異なるが目安として`-0.8587046, 0.8947758`程度の値が得られる。

注目して欲しいのは異なる帰無仮説を仮定することによって、帰無仮説のコサイン係数の計算の仕方が異なり、それにより閾値として得られる値の大きさが異なる点です。
相関係数を求めた際に得られるp値は「相関係数がゼロと異なるか」を検定していますが、それでは甘い（遺伝子発現プロファイルのような何らかの数字を入力として相関係数を計算してもゼロではない数値が得られる）と考える場合、2-1のようにランダムなデータから得られた値を帰無仮説とします。
2-2の場合は、ある遺伝子ペアの相関が「他の遺伝子ペアすべてに比べて」有意に大きいかを調べたい場合を想定しています。