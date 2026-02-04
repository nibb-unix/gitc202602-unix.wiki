# 演習問題３　統計学入門
## 目標
- 多数の行、列から構成される数値データを可視化する。
- 多数の行、列から構成される数値データの特徴を可視化する。
- 多数の行、列から構成される数値データの低次元表現を計算し、可視化する。

## 使用データセットの説明
シロイヌナズナの自然免疫応答に関わる遺伝子の変異体にバクテリアを接種して６時間後のトランスクリプトームデータ([Sato et al. (2010)](https://journals.plos.org/plospathogens/article?id=10.1371/journal.ppat.1001011))。
[9種のホルモンシグナル伝達や機能に関する22種の変異体](https://journals.plos.org/plospathogens/article/figure?id=10.1371/journal.ppat.1001011.t001)のデータがあるため、クラスタリング（グループ分け）の練習データとして選定している。
- `sato_et_al_2010_plos_pathog_SBQed.tsv`:
  - ノーマライゼーション済みのトランスクリプトームデータ（数値は二進対数）
- `sato_et_al_2010_plos_pathog_exp-ratio_full.tsv`:
  - 'sato_et_al_2010_plos_pathog_SBQed.tsv'を線型モデルで解析し、野生型-変異体間で遺伝子発現量に差があったと判定した遺伝子セットのデータ。数値は二進対数の発現量比（log2(変異体）-log2(野生型))
- `sato_et_al_2010_plos_pathog_exp-ratio_small.tsv`: 
  - 練習用に'sato_et_al_2010_plos_pathog_exp-ratio_small.tsv'の一部を抽出したデータ(61遺伝子x8遺伝子型）


## 演習問題
* 準備: コース講義中に受講生が取り組む際には時間の都合上、以下のコードをRコンソールにペーストして実行して下さい。
```R
setwd("~/Desktop/gitc/data/3-statistics")
norm_data <- read.delim(
  "./sato_et_al_2010_plos_pathog_SBQed.tsv", 
  header=TRUE, row.names=1
)
exp_data <- dat[, grep("_exp_val$", colnames(norm_dat))]
g1_data  <- exp_data[,grep("^g01_", colnames(exp_data))]
colnames(g1_data) <- gsub(
  "(g\\d{2}_|_Pst.aR2_6h_exp_val)",
  '', 
  colnames(g1_data)
)
```

## スライド24
1. 反復データの散布図を描画する
2. 個々のデータの分布を確認する
3. 分布をもとに相関係数を求める

以下のコードのタイピングを簡便にするために、初めにこの例で繰り返し使用するデータをオブジェクトとして定義しておく：
```R
col0_1 <- g1_data[,1]
col0_2 <- g1_data[,9]
```

### 1. 反復データの散布図を描画する
```R
plot(x=col0_1, y=col0_2)
# 軸にラベルもつけたい人は
# plot(x=col0_1, y=col0_2, xlab="Col-0 rep1", ylab="Col-0 rep2")
```

### 2. 個々のデータの分布を確認する
```R
# 複数のサンプルの分布を同じ横軸（階級）で比較するために一旦、全データでヒストグラムを計算しておく
hist_data <- hist(unlist(g1_data))
layout(matrix(1:2, nrow=2))
hist(col0_1, breaks=hist_data$breaks)
abline(v=mean(col0_1), lty=2)
hist(col0_2, breaks=hist_data$breaks)
abline(v=mean(col0_2), lty=2)
```

### 3. 分布をもとに相関係数を求める
```R
cor(x=col0_1, y=col0_2)
cor(col0_1, col0_2, method="spearman")
```


## スライド 25-29の内容
col0_rps2_data <- g1_data[,c(1,7,9,15,17,23)]
cor_table <- cor(col0_rps2_data)
dis_table <- as.dist(1-cor_table)
plot(hclust(dis_table))










データセット`Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_small.txt`(61遺伝子x8遺伝子型）をRで読み込んで、`image`関数、`heatmap`関数で可視化し、`image`関数と`heatmap`関数の違いを確認する。

```R
# getwd() で現在のディレクトリを確認すること。

ex3_dir     <- "~/Desktop/gitc/data/3-statistics/"
data_small_path <- file.path(dataset_dir, "Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_small.txt")

inputMatrix <- read.delim(
  data_small_path,
  header=TRUE, row.name=1
)

str(inputMatrix)       # 読み込んだデータの構造を確認する
```
`image` 関数で読み込んだ数値行列をカラーコードとして可視化する。
```R
image(t(inputMatrix))  
```
`heatmap` 関数で階層クラスタリングしてデータを並び替えて可視化する。
```R
heatmap(as.matrix(inputMatrix)) 
```

## ex601-1: 階層クラスタリング

データセット`Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_small.txt`(61遺伝子x8遺伝子型）を使って、ユークリッド距離、コサイン係数でクラスタリングした時の違いを調べなさい。なお、クラスタリング結果の違いの可視化はdendextendライブラリーを使うのが便利である。このデータはシロイヌナズナ変異体に_P.syringae_を感染させた際の発現プロファイルを取り、野生型との対数比（底：2)である。PR-1(At2g14610)は_P.syringae_に対する防御応答の主要なホルモンであるサリチル酸を介したシグナル伝達経路のマーカー遺伝子である。

コサイン係数での距離、クラスタリングは下記のカスタム関数を用いてよい。また、`heatmap`および`heatmap.2`(gplotsパッケージ）では、引数に
- `Rowv=as.dendrogram`(行のクラスタリング結果オブジェクト)
- `Colv=as.dendrogram`(列のクラスタリング結果オブジェクト)
と指定することで任意のクラスタリング結果でヒートマップを描くことができる。

### 準備

```R
library(coop)
library(dendextend)
library(gplots)

source("~/Desktop/gitc/data/MS/multivariate_analysis_source.R")

```
### 実行
#### 1. ユークリッド距離、コサイン係数を使ってクラスタリングする。
``` R
rowClusters1 <- hclust(
  as.dist( dist( as.matrix(inputMatrix) ) ) 
)

rowClusters2 <- hclust(
  as.dist(1-tcosine(as.matrix(inputMatrix)))
)
```
それぞれのクラスタリング結果を可視化する。
```R
layout(matrix(1:2, ncol=2))
plot(rowClusters1)
plot(rowClusters2)
```

---
[補足] コサイン係数の扱いを検討する。コサイン係数は-1から1までの範囲の有理数をとり、コサイン係数=1は２つのプロファイルの角が0°、コサイン係数=-1は180°、コサイン係数=0は90°（直角、独立）である。今回のデータは野生型と変異体の発現プロファイルの対数比であり、ある遺伝子Aから計算したコサイン係数=1の遺伝子Bとコサイン係数=-1の遺伝子Cがある場合には、遺伝子B、Cは対数比の+/-が反転した遺伝子である。
![cosine_theta_image_](https://github.com/user-attachments/assets/6a684ec7-0dac-491a-82b2-2b61ec579004)

研究者がこれらA、B、Cをどのようにクラスリングしたいかは目的による。ある転写制御メカニズムによって同時に制御される状況（活性化・抑制）をまとめる形で解析したい場合、分けて解析したい場合などがそれにあたる。ここでは、それぞれを想定してコサイン係数の扱いを例示する。受講者には可視化による確認をしてもらいたい。

```R
# 活性化・抑制を同じクラスターにまとめたい場合
rowClusters2.1 <- hclust(
  as.dist(1-abs(tcosine(as.matrix(inputMatrix))))
)

layout(matrix(1:2, ncol=2))
plot(rowClusters2) # 活性化・抑制を分けてクラスターしたい場合
plot(rowClusters2.1)
```
---

#### 2. ユークリッド距離でのクラスタリング結果の可視化
``` R
heatmapColors <- colorpanel(10, low="blue", mid="white", high="orange")
heatmap.2(as.matrix(inputMatrix), 
          Rowv=as.dendrogram(rowClusters1),
          scale="none",           # 発現量比のスケーリング無し
          trace="none",           # heatmap.2デフォルトのトレースをキャンセル

          # ヒートマップのマス目設定
          sepcolor="black", 
          colsep=0:ncol(inputMatrix), 
          rowsep=0:nrow(inputMatrix),
          sepwidth=c(0.01, 0.01), 

          density.info="none",    # ヒストグラムなし
          col=heatmapColors,
          cexRow=(0.2 + 1/log10(nrow(inputMatrix)))/3*2,  #この値はマニュアルで調整した
          RowSideColors=ifelse(rownames(inputMatrix)=="At2g14610", "magenta", "grey")
)
```

#### 3. 次にコサイン係数（ベクトルの角度）を距離尺度としたクラスタリング結果を可視化する。

コサイン係数を距離尺度とした行データ（遺伝子）のクラスタリング結果は上記で`rowClusters2`として定義してある。
列データ（サンプル）も同様にコサイン係数の距離行列を求め、hclust関数でクラスタリングを実行する。

```R
# 行のクラスタリング: rowClusters2として計算済み
# 列のクラスタリング：
colClusters <- hclust(
  as.dist(1-cosine(as.matrix(inputMatrix)))
)
```
#### 4. ヒートマップを描く。Rowv, Colv引数にはas.dendrogram関数を介して上記クラスタリング結果を渡す。
``` R
heatmap.2(
  as.matrix(inputMatrix), 
  Rowv=as.dendrogram(rowClusters2), Colv=as.dendrogram(colClusters), 
  scale="none", trace="none", 
  sepcolor="black", colsep=0:ncol(inputMatrix), rowsep=0:nrow(inputMatrix), 
  sepwidth=c(0.01, 0.01), 
  density.info="none", col=heatmapColors, 
  cexRow=(0.2 + 1/log10(nrow(inputMatrix)))/3*2, 
  RowSideColors=ifelse(rownames(inputMatrix)=="At2g14610", "magenta", "grey")
)
```
#### 5. ユークリッド距離、コサイン係数を使ったクラスタリング結果の違いをdendextendパッケージに含まれる関数を使って可視化する。
``` R

rowDendrogramList <- dendlist(as.dendrogram(rowClusters1), as.dendrogram(rowClusters2))

# png("tanglegram_row.png", 
#     width=480*4, height=480*2, res=200 # 適宜、図の大きさ・解像度はこれら３つの引数で調節する
# )

tanglegram(
  rowDendrogramList, 
  common_subtrees_color_branches = TRUE, 
  columns_width= c(10,3,10), lab.cex=0.6, lwd=2, 
  main_left="Euclidian", main_right="Cosine"
)

# dev.off()
```


## ex601-2

同じデータセットを主成分分析を用いて解析しなさい。この演習ではPR-1(At2g14610)の主成分得点、npr1-1, sid2-2の負荷量などサリチル酸シグナル伝達経路に注目して主成分分析の結果を評価しなさい。

#### 1. 主成分分析を行うPCA関数を定義する。
(PCA関数はmultivariate_analysis_source.R の中で定義している。
 ここまでの作業をしていれば、source()コマンドで読み込み済み。)
```R
source("~/Desktop/gitc/data/MS/multivariate_analysis_source.R")
```

#### 2. 主成分分析の実行内容を理解できる低次元データで試してみる。
２次元で可視化できるようにするために２サンプル分だけのデータで主成分分析を行う。ここではサリチル酸シグナル伝達変異体のnpr1-1とsid2-2を用いる。
```R
test_PCA <- PCA(inputMatrix[,7:8])
plot(inputMatrix[,7], inputMatrix[,8]) #元データ
abline(h=0, v=0)
plot.PCA(test_PCA,"scores") #主成分得点
``` 
主成分得点が元データ（npr1-1, sid2-2の遺伝子発現データ）を、主成分分析で回転させた座標に投射したデータになったことがわかる。
主成分分析はこのようにデータの分散を説明する軸を見つけて回転させるアルゴリズムである。

#### 3. 主成分分析を実行する。

``` R
PCAresults <- PCA(inputMatrix)
```

#### 4. サリチル酸シグナル伝達経路のマーカー遺伝子(PR-1: At2g14610), 変異体（npr1-1, sid2-2)を手がかりに。結果を主成分得点、因子負荷量を用いて評価しなさい。

``` R
# 因子負荷量（loadings）と主成分得点(scores)から評価
for (kPC1 in 1:(ncol(inputMatrix)-1)){
  for (kPC2 in (kPC1+1):ncol(inputMatrix)){
      png(paste0("ex601-2_PCA_loadings_PC", kPC1, "-", kPC2, ".png"), 
          width=210/2, height=210/2, unit="mm", res=200 # 適宜、図の大きさ・解像度はこれら３つの引数で調節する
      )
      plot.PCA(PCAresults, which="loadings", pc.no=c(kPC1, kPC2), cex=0.5, markers=c("npr1.1", "sid2.2"))
      dev.off()

      png(paste0("ex601-2_PCA_scores_PC", kPC1, "-", kPC2, ".png"), 
          width=210/2, height=210/2, unit="mm", res=200 # 適宜、図の大きさ・解像度はこれら３つの引数で調節する
      )
      plot.PCA(PCAresults, which="scores", pc.no=c(kPC1, kPC2), cex=0.5, markers=c("At2g14610"))
      dev.off()
    }
}

```

----
`source`関数で読み込んだ関数のコード内容
#### multivariate_analysis_source.R
```R

PCA <- function(input_matrix, scale=FALSE, center=FALSE){
  input_rownames <- rownames(input_matrix)
  INPUT_NROW     <- nrow(input_matrix) # sample size
  INPUT_NCOL     <- ncol(input_matrix) # No of variables
  if (is.null(input_rownames)) input_rownames <- paste("#", 1:INPUT_NROW, sep="")  
  input_matrix   <- subset(input_matrix, complete.cases(input_matrix)) # remove cases with NAs

  if (is.null(colnames(input_matrix))) {
    colnames(input_matrix) <- paste("X", 1:INPUT_NCOL, sep="")
  }

  variable_names <- colnames(input_matrix)
  mean_values    <- colMeans(input_matrix)
  variances      <- apply(input_matrix, 2, var)
  SDs            <- sqrt(variances)
  r              <- cor(input_matrix)

  PCA_result     <- prcomp(input_matrix, scale=scale, center=center)
  eigenvalues    <- sqrt(PCA_result$sdev)
  eigenvector    <- PCA_result$rotation # this is rotation matrix
  contribution   <- eigenvalues/INPUT_NCOL*100
  cumulative_contribution <- cumsum(contribution)
  PCA_loadings <- t(sqrt(eigenvalues)*t(eigenvector))
  PCA_scores   <- 
    scale(input_matrix) %*% eigenvector * sqrt(INPUT_NROW/(INPUT_NROW-1))
  names(mean_values) <- 
    names(variances) <- names(SDs)  <-
    rownames(r)      <- colnames(r) <- rownames(PCA_loadings) <- 
    colnames(input_matrix)
  names(eigenvalues)        <- 
    names(contribution)    <- names(cumulative_contribution) <-
    colnames(PCA_loadings) <- colnames(PCA_scores) <- 
    paste("PC", 1:INPUT_NCOL, sep="")

  return(structure(
    list(
      mean=mean_values, variance=variances,
      standard.deviation=SDs, r=r,
      factor.loadings=PCA_loadings, eval=eigenvalues, 
      evec=eigenvector, nr=INPUT_NROW,  # added for subsequent PCA projection
      contribution=contribution,
      cum.contribution=cumulative_contribution, fs=PCA_scores), 
    class="pca"))
}

# print メソッド
print.PCA <- function(
  pca_returned_object,
  N_PCs_to_visualize=NULL,
  digits_to_visualize=3)
{
  eval <- pca_returned_object$eval
  nv <- length(eval)
  
  if (is.null(N_PCs_to_visualize)) {
    N_PCs_to_visualize <- sum(eval >= 1)
  }

  eval <- eval[1:N_PCs_to_visualize]
  cont <- eval/nv
  cumc <- cumsum(cont)
  fl <- pca_returned_object$factor.loadings[, 1:N_PCs_to_visualize, drop=FALSE]
  rcum <- rowSums(fl^2)
  vname <- rownames(fl)
  max.char <- max(nchar(vname), 12)
  fmt1 <- sprintf("%%%is", max.char)
  fmt2 <- sprintf("%%%is", digits_to_visualize+5)
  fmt3 <- sprintf("%%%i.%if", digits_to_visualize+5, digits_to_visualize)
  cat("\nResult of PCA\n\n")
  cat(sprintf(fmt1, ""),
      sprintf(fmt2, c(sprintf("PC%i", 1:N_PCs_to_visualize), "  Contribution")), "\n", sep="", collapse="")
  
  for (i in 1:nv) {
    cat(sprintf(fmt1, vname[i]),
	sprintf(fmt3, c(fl[i, 1:N_PCs_to_visualize], rcum[i])),
        "\n", sep="", collapse="")
  }

  cat(sprintf(fmt1, "Eigenvalue"),   sprintf(fmt3, eval[1:npca]), "\n", sep="", collapse="")
  cat(sprintf(fmt1, "Contribution"), sprintf(fmt3, cont[1:npca]), "\n", sep="", collapse="")
  cat(sprintf(fmt1, "Cum.contrib."), sprintf(fmt3, cumc[1:npca]), "\n", sep="", collapse="")
	
}

# summary メソッド
summary.PCA <- function(pca_returned_object, output_digits=5){
  print.default(pca_returned_object, digits=output_digits)
}

# plot メソッド
plot.PCA <- function(
  pca_returned_object,
  which=c("loadings", "scores"),
  pc.no=c(1,2),
  draw_axes=TRUE,			        # 座標軸を描き込むかどうか
  label.cex=0.6,			# 主成分負荷量のプロットのラベルのフォントサイズ
  markers=NULL,
  draw.names=FALSE,
  col="black",
  ...)				# plot に引き渡す引数
{
  which <- match.arg(which)

  if (which == "loadings") {
    d <- pca_returned_object$factor.loadings
  } else {
    d <- pca_returned_object$fs
  }
    
  label <- sprintf("PC%i", pc.no)
  plot(d[, pc.no[1]], d[, pc.no[2]], 
       xlab=label[1], ylab=label[2], col=col, ...)
    
  if (which == "loadings") {
    labelPosition <- ifelse(d[, pc.no[1]] < 0, 4, 2)
        
     if (is.null(markers) == FALSE){
     
       for (marker in markers){
         points(x=d[marker, pc.no[1]], y=d[marker, pc.no[2]],
		col="magenta", pch=16)
       }
     }

     if (draw.names == TRUE){
         text(x=d[, pc.no[1]], y=d[, pc.no[2]], 
	      labels=rownames(pca_returned_object$factor.loadings), 
              pos=labelPosition, cex=label.cex
         )
     }
  } else {
    if (which == "scores" && is.null(markers) == FALSE){
      for (marker in markers){
        points(x=d[marker, pc.no[1]], y=d[marker, pc.no[2]], col="magenta", pch=16)
        #text(x=d[marker, pc.no[1]], y=d[marker, pc.no[2]], 
        #     labels=marker, col="red")# At2g14610
      }
    }
  }
}

```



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