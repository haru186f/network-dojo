# network-dojo

## 目的

ネットワークトラフィックの収集および可視化を行い、通信状況を定量的に把握・分析するためのダッシュボードを構築することである。

## 環境構成

| 項目           | 使用するもの |
| -------------- | ------------ |
| OS             | Windows 11   |
| Python         | 3.14.0       |
| 仮想環境       | `venv`       |
| パッケージ管理 | `pip`        |

## 環境構築方法（Linuxの場合）

### 1. 事前準備

Python 3 と venv パッケージが入っていない場合はインストールする。

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip
```

### 2. 仮想環境の作成

プロジェクトフォルダで仮想環境を作成する。

```bash
python3 -m venv .venv
```

その後 `Ctrl + Shift + P` → `Python: Select Interpreter` で `.venv` の Python を選択する。

### 3. 仮想環境の確認

仮想環境を有効化し、ターミナルに `(.venv)` が表示されることを確認する。

```bash
source .venv/bin/activate
python --version
which python
```

`which python` の表示が `.../network-dojo/.venv/bin/python` を指していることを確認する。

### 4. 依存パッケージのインストール

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 5. 動作確認

```bash
python -c "import requests, pandas, streamlit; print('Environment OK')"
```

`Environment OK` と表示されれば準備完了。

### 6. リポジトリをクローン

```
git clone https://github.com/haru186f/network-dojo
```

### 6. Dashboard の起動

```bash
streamlit run level5/dashboard/app.py
```

## ディレクトリ構成

```text
network-dojo/
├─ .venv/                  # 仮想環境（Git管理対象外、環境ごとに作成）
├─ level1/
├─ level2/
├─ level3/
├─ level4/
│  ├─ scripts/
│  └─ data/                # 測定ログ（Git管理対象外）
├─ level5/
│  └─ dashboard/           # Streamlit Dashboard
├─ README.md
├─ requirements.txt
└─ .gitignore
```
