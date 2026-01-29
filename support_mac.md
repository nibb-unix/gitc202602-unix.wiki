# macOSの聴講環境構築

本ページでは、macOSでUNIXコマンドを使用するための環境構築手順について説明します。
以下の2つのステップを順に行い、環境を整えてください。

---

## 1. ターミナルの設定

macOSに標準搭載されている「ターミナル (Terminal.app)」の設定を行います。
以下のPDF資料を参照し、プロンプトの表示設定などを完了させてください。

* **[ターミナルの設定 (PDF)](https://github.com/nibb-unix/gitc202602-unix/blob/main/documents/terminal.pdf)**

> **注意**  
> 上記PDF内で触れられているシェル（zsh/bash）の確認については、macOS 10.15 (Catalina) 以降はデフォルトで `zsh` が採用されています。本講義では標準の `zsh` を前提に進めますので、特に変更する必要はありません。

---

## 2. 解析用ソフトウェアの導入

### Step 0: Homebrewのインストール

**このステップは「1. ターミナルの設定」でも実行しています。**

ターミナルを開き、以下のコマンドをコピー＆ペーストして実行（Enterキーを押下）してください。  
途中でパスワードを求められた場合は、Macのログインパスワードを入力してください（入力中、画面には何も表示されませんが、入力はされています）。
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

> **インストール完了後の注意（Pathの設定）**  
> インストール完了時に、ターミナル画面の最後に `==> Next steps:` という表示が出ることがあります。  
> その場合、そこに表示されている `Run these two commands in your terminal to add Homebrew to your PATH:` の下の2行のコマンドを順に実行してください。これを行わないと `brew` コマンドが認識されません。

---

### Step 1: Homebrewの動作確認と更新

Homebrewが正しくインストールされていることを確認し、インストール可能なソフトウェアのリスト（Formula）を最新の状態に更新します。

#### 1-1. インストールの確認

以下のコマンドを実行し、Homebrewのバージョンが表示されるか確認してください。
```bash
brew --version
```

`Homebrew X.X.X` のようにバージョン番号が表示されれば、brew コマンドは正しく認識されています。

※ もし `command not found` と表示される場合は、ターミナルを一度終了して再起動するか、Step 0 の「Pathの設定」コマンドが正しく実行されたか確認してください。

#### 1-2. Formulaの更新

解析用ソフトウェアをインストールする前に、データベースを最新版に更新しておきます。
```bash
brew update
```

※ 初回の実行には数分かかる場合があります。

---

### Step 2: 生物学用リポジトリ (Tap) の追加

Homebrew に生物学用のパッケージ (formula) が収録されている `brewsci/bio` を追加します。
```bash
brew tap brewsci/bio
```

---

### Step 3: 解析ツールのインストール

Homebrew を用いて、講習会で使用する各種ソフトウェアをインストールします。  
以下のコマンドをまとめてコピー＆ペーストし、実行してください。
```bash
brew install bowtie2
brew install fastqc
brew install seqkit
brew install cutadapt
brew install sratoolkit
brew install samtools
brew install blast # 2026/01/29追記
```

---

### Step 4: Python環境の確認と構築

#### 4-1. Python 3のバージョン確認

まず現在の Python 3 のバージョンを確認します。
```bash
python3 -V
```

**表示結果による次の手順:**

- **Python 3.9.6 以上が表示された場合** → 手順 4-3 へ進んでください
- **`python3: command not found` と表示された場合** → 手順 4-2 へ進んでください

#### 4-2. Python 3のインストール（必要な場合のみ）

Homebrew を用いて最新の Python 3 をインストールします。
```bash
brew install python3
```

インストール後、再度バージョンを確認してください。
```bash
python3 -V
```

#### 4-3. ライブラリ（numpy, HTSeq）のインストール

pip3 コマンドを使って必要なライブラリをインストールします。
```bash
pip3 install numpy
pip3 install HTSeq
```

> **注意**  
> もし `pip3: command not found` と表示される場合は、以下のコマンドを試してください。
> 
> ```bash
> python3 -m pip install numpy
> python3 -m pip install HTSeq
> ```

---

### Step 5: FastQC の起動確認

Step 3 でインストールされた fastqc が正しく起動するか確認します。  
ターミナルで以下のコマンドを実行してください。
```bash
fastqc
```

FastQCのGUIウィンドウが起動すれば、インストールは成功です。

---