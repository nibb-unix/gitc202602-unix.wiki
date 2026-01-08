# win11の聴講環境構築

本ページでは、Windows 11 (WSL: Windows Subsystem for Linux) でUNIXコマンドを使用するための環境構築手順について説明します。 以下の手順を順に行い、環境を整えてください。

---

## 1. WSL (Ubuntu) のインストール

Windows11上でLinux環境を実行するための「Ubuntu」をインストールします。

* **[ターミナルの設定 (PDF)](https://github.com/nibb-unix/gitc202602-unix/blob/main/documents/WSL_win11.pdf)**
  * このPDF資料で、お使いのwindows11にWSLという機能を追加し、windowsを操作しながら解析を行うためのLinux環境である「Ubuntu」というOSを導入し、動作するようにします。
  * また、Ubuntuをより扱いやすくするため、ターミナルというソフトウェアの設定も行います。設定を行うことで、Ubuntu上でWindowsのデスクトップに置いたファイルの操作を行いやすくなります。
    * Windowsのデスクトップファイルは、通常 `/mnt/c/Users/[ユーザー名]/Desktop`に存在します。
      * OneDriveをお使いの場合は /mnt/c/Users/[ユーザー名]/OneDrive/Desktop になることがあります。
    * 一方でUbuntuの初期の操作場所は `/home/[ユーザー名]`となります。
    * 上記操作を完了させ、Ubuntuでの操作場所をDesktopにすることを強くお勧めします。

---

## 2. 解析用ソフトウェアの導入

Ubuntu標準のパッケージ管理ツール (apt) を使用して、必要なソフトウェアをインストールします。

### Step 0: データベースの更新

まず、インストール可能なソフトウェアのリストを最新の状態に更新します 。 以下のコマンドをコピー＆ペーストして実行してください。(パスワードを求められたら入力します。)

```bash
sudo apt update
sudo apt dist-upgrade
```

### Step 1: 基本ツールのインストール

以下のコマンドを実行し、講義で使用するツールを一括インストールします。
※途中で Do you want to continue? [Y/n] と聞かれた場合は、Y を入力して Enterキーを押してください。

```bash
sudo apt install bowtie2
sudo apt install samtools
sudo apt install cutadapt
sudo apt install fastqc
sudo apt install wget
sudo apt install python3-pip
```

### Step 2: Pythonライブラリのインストール

ライブラリをインストールする前に、Python 3 が正しくインストールされたか確認します。
```bash
python3 -V
```
Python 3.x.x のようにバージョン番号が表示されれば、次のステップへ進んでください。

apt コマンドを使って、解析に必要なPythonライブラリをインストールします。
```bash
sudo apt install python3-numpy
sudo apt install python3-htseq
```
※ already satisfied と表示された場合は、既にインストール済みですのでそのままで問題ありません。

### Step 3: 手動インストールのツール (sratoolkit, seqkit)

apt で入らないツールは、個別にダウンロードして設定します。

1. ツール格納用ディレクトリの作成

```bash
mkdir -p ~/bin
```

2. sratoolkit の導入

```bash
cd ~/bin
wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-ubuntu64.tar.gz
tar zxvf sratoolkit.current-ubuntu64.tar.gz
ls # ダウンロードされたフォルダ名を確認
# パスを通す（バージョン番号は適宜読み替えてください）
echo 'export PATH=$PATH:~/bin/sratoolkit.3.1.1-ubuntu64/bin' >> ~/.profile
```
※ ダウンロードされたフォルダ名（例: sratoolkit.3.1.1-ubuntu64）は時期により異なるため、ls コマンド等で確認して正しいパスを指定してください。

3. seqkit の導入

```bash
cd ~/bin
wget https://github.com/shenwei356/seqkit/releases/download/v2.6.1/seqkit_linux_amd64.tar.gz
tar zxvf seqkit_linux_amd64.tar.gz
# 実行ファイルをbin直下に置く
mv seqkit ~/bin/
# binへのパスを通す
echo 'export PATH=$PATH:~/bin' >> ~/.profile
```

4. 設定の反映

インストールを完了させるため、ここで一度 ターミナルを完全に閉じて、再起動してください。

---