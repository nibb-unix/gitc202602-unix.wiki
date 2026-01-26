### 復習問題３　統計学入門
#### 到達目標
- あらかじめ正解を設定したデータ（シミュレーションデータ）を用いて、遺伝子型、反復による影響を推定する線形モデルを行い、結果を確認する。説明変数の組み合わせによって結果が変化するか確認し、結果を解釈できるようになる。
- シミュレーションを通して帰無仮説の概念と第一種過誤率を理解し、帰無仮説下でのp値の分布を学ぶ
- 自身が着目する統計量についての帰無仮説の設定と得られた統計量の評価を、遺伝子発現データ・並べ替え検定を通じて実践する

#### 1. 以下のシミュレートしたデータを使って、線形モデルのあてはめを行う。

標準偏差 `sigma` の大きさを指定してシミュレーションデータを作成する関数を作成する。
`wtValue`、`strain1Value`、`strain2Value`、
`replicate1value`、`replicate2value`、`replicate3value`には設定した値（線形モデルで推定したい値）を代入して、`residualValues` には平均０、関数への引数として渡した`sigma`の値を標準偏差とする正規分布を生成して使用する。



```R
generate.simulated.data <- function(sigma){
  wtValue         <- 3
  strain1Value    <- 5
  strain2Value    <- 7
  replicate1value <- 2
  replicate2value <- 5
  replicate3value <- 1
  replicateValues <- c(replicate1value, replicate2value, replicate3value)
  residualValues  <- rnorm(9, 0, sigma)
  
  dataMatrix <- cbind(
    "genotype"=rep(c(wtValue, strain1Value, strain2Value), each=3),
    "replicate"=rep(replicateValues, 3),
    "residual"=residualValues
  )
  
  dataMatrix <- cbind(dataMatrix, "observed.value"=rowSums(dataMatrix))
  
  dataFrame <- data.frame(
    cbind("strain"=rep(c("control", "strain1", "strain2"), each=3), 
          "rep"=rep(1:3, 3), 
          "value"=dataMatrix[,"observed.value"])
  )
  
  dataFrame$value <- as.numeric(as.vector(dataFrame$value))
  list("dataMatrix"=dataMatrix, "dataFrame"=dataFrame)
}

simulatedData <- generate.simulated.data(0.5)
dataMatrix    <- simulatedData$dataMatrix
dataFrame     <- simulatedData$dataFrame
```

* 問1-1. 生成されたデータ`dataMatrix`の内容を確認し、`barplot`関数で`strain`、`rep`および残差で観察値`observed.value`を構成しているかを確認しなさい（ヒント：行列の転置が必要です）。
* 問1-2.`dataFrame`、`lm`関数を使って`strain`を説明変数、`value`を応答変数とする線形モデルのあてはめを行い、推定された係数を確認しなさい。
* 問1-3. 同様に`strain`と`rep`を説明変数とする線形モデルのあてはめを行い、推定された係数を確認しなさい。

#### 2. t検定における帰無仮説とp値をRを使って確認してみよう。
以下の実験を考えてみる。
> キイロショウジョウバエのある系統を200匹準備し、その中から３匹を使って測定を行う。同一系統からランダムに選ばれた３匹を２セット準備し、平均値を比較した場合には有意な差は観察されないはずである。しかし、p値とは「帰無仮説（この場合は２セットのキイロショウジョウバエ個体からの測定値の平均に差がない）のもと、得られた統計量が観察される確率」であり、慣例的にp値<0.05の場合に２群が同じと判定しにくい（違いがある）と扱われている。同じ集団を比較することによって帰無仮説となるp値を生成し、p値の分布を観察する。

以下のRコードで帰無仮説のもと得られるp値を1000個を取得する。

```R
prep.and.select.samples <- function(N, n){
  replicatePopulation <- rnorm(N, 0, 1)
  sample(replicatePopulation, n)
}

generate.null.t.test <- function(N, n){
  t.test(x=prep.and.select.samples(N, n), y=prep.and.select.samples(N, n), 
  var.equal=TRUE, lower.tail=FALSE)$p.value
}

nullPvalues <- sapply(1:1000, function(x) generate.null.t.test(200,3))
```

* 問2-1. `nullPvalues`のヒストグラムを描き、この帰無仮説のもとのp値の分布を求めなさい。
* 問2-2. `nullPvalues`のうち、0.05以下の検定はいくつあったか？　`length`, `which`関数等を使って確認しなさい。
* 問2-3. このシミュレーションを再度行った際には同様な結果が得られるか？確認しなさい。

#### 3. 以下は[シロイヌナズナのトランスクリプトームデータ](https://www.dropbox.com/scl/fi/ohfixakeptjrr8m12gu3p/Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_full.txt?rlkey=ehkh6qjhp4ajbh2t4ass9nuwv&st=ton92m2m&dl=1)からコサイン係数（類似度）を求め、あるコサイン係数が統計的にも有意かを調べる例です。
(コサイン係数については[実践編の「多変量解析」の資料](https://github.com/nibb-gitc/gitc2025sep-rnaseq/wiki/多変量解析-%28Multivariate-analysis%29)を参照）
相関係数が0ではないことを検定する方法は別にありますが、この例では「このデータが取りうるランダムな相関係数とは有意に異なるか」の２つの帰無仮説について調べます。
##### 3-1: データ中のある遺伝子の発現プロファイルと他のある遺伝子の発現プロファイルのコサイン係数が、データ内の数値から偶然得られる値とは有意に異なるかを_p=0.05_を基準に評価する。


[シロイヌナズナのトランスクリプトームデータ](https://www.dropbox.com/scl/fi/ohfixakeptjrr8m12gu3p/Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_full.txt?rlkey=ehkh6qjhp4ajbh2t4ass9nuwv&st=ton92m2m&dl=1)をダウンロードし、受講生はデスクトップ上の`gitc`フォルダ内の`3_statistics`内にファイルを置いてください。


```R
library(coop)

## function

# random sampling of values across samples:
# check whether or not observed correlation value can be observed in a random data
compute.null.cosine.gene <- function(row){
  x <- dat
  #rownames(x) <- colnames(x) <- NULL
 
  permutated <- x
  colnames(x) <- sample(colnames(x))

  permutated <- rbind(
    x[row,], permutated
  )
  tcosine(permutated)[row,-row]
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


## main
dat <- read.delim("~/gitc/data/3_statistics/Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_full.txt", header=TRUE, row.names=1)

nullCosineMatrixForGene  <- sapply(1:1000, function(x) compute.null.cosine.gene(1))

obs <- tcosine(dat)[1,-1]

RhoThreshold  <- round(quantile(nullCosineMatrixForGene, 0.975), 3)

par(mfrow=c(2,1))
par(mar=c(4,4,1,1))
histData   <- hist(
  obs, 
  xlim=c(-1,1),
  main="", 
  xlab=expression(paste("Observed correlations (", italic(R), ")"))
)
abline(v=RhoThreshold, col="magenta")
labelX <- RhoThreshold
labelString <- as.character(RhoThreshold)
text(x=RhoThreshold+0.05, y=max(histData$count), 
     label=expression(paste(italic("R")[p=0.05])),
     adj=c(1,1))
par(mar=c(5,4,1,1))
hist(nullCosineMatrixForGene,
  xlim=c(-1,1),
  main="", 
  xlab=expression(paste("Null distribution (", italic(R), ")"))
)
abline(v=RhoThreshold, col="magenta")

```

#### 3-2.データ中のある遺伝子の発現プロファイルと他のある遺伝子の発現プロファイルのコサイン係数が、データ内の全ての遺伝子ペアから偶然得られる値とは有意に異なるかを p=0.05 を基準に評価するための閾値となるコサイン係数を求める。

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

### main
### 上記3-1から継続
nullCosineMatrixForGenes <- sapply(1:1000, function(x) compute.null.cosine.genes(0.05))
RhoThresholdAllGenes     <- rowMeans(nullCosineMatrixForGenes)

cat("Null correlation values at p-value in two-sided:", 
    RhoThresholdAllGenes, sep="\n")
```

ここで得られる両側検定の値は毎回異なるが目安として-0.8587046, 0.8947758程度の値が得られる。