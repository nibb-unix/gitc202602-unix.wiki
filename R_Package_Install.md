## CRANパッケージ：GUIインストールかコマンドインストールかどちらかを選べる
* GUIインストールはコマンド入力が不要だが、一つづつインストールしていく必要がある
* プランA or B お好きな方法で

#### プランA：CRANパッケージ　GUIインストール
1. メニュー「パッケージとデータ」-「パッケージインストーラ」
2. CRAN（バイナリ）
3. 検索窓にパッケージ名を入れる
4. 「一覧を取得」
5. パッケージの行を選択 (今回はcoopとgplots)
6. 「依存パッケージも含める」にチェック
7. 「選択をインストール」


インストール結果やエラーなどは、Rのコマンド画面に出る

#### プランB：CRANパッケージ　コマンドで一括インストール

```
> install.packages(c("coop", "gplots"), dependencies = TRUE)

```

#### もし下記のようなエラーが出た場合


```
 警告:   リポジトリー https://cran.ism.ac.jp/bin/macosx/contrib/4.2 に対する索引にアクセスできません :
   URL 'https://cran.ism.ac.jp/bin/macosx/contrib/4.2/PACKAGES' を開けません 
```

リポジトリ cran.ism.ac.jp が死んでいる。Rのターミナルでリポジトリを変更する

```
> chooseCRANmirror()
```

何を選んでもよいが、おすすめは一番上の「0-Cloud[https]」