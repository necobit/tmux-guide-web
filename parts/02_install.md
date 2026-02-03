# tmuxのインストール方法

このセクションでは、各OS環境でのtmuxのインストール方法を解説します。

## macOSでのインストール（Homebrew）

Homebrewを使用してインストールします。

```bash
# Homebrewでtmuxをインストール
brew install tmux
```

インストール後、バージョンを確認します。

```bash
tmux -V
```

## Ubuntu/Debianでのインストール（apt）

aptパッケージマネージャーを使用します。

```bash
# パッケージリストを更新
sudo apt update

# tmuxをインストール
sudo apt install tmux -y
```

インストール後、バージョンを確認します。

```bash
tmux -V
```

## CentOS/RHELでのインストール（yum/dnf）

CentOS 7以前ではyum、CentOS 8以降およびRHEL 8以降ではdnfを使用します。

### CentOS 7 / RHEL 7（yum）

```bash
# EPELリポジトリを有効化
sudo yum install epel-release -y

# tmuxをインストール
sudo yum install tmux -y
```

### CentOS 8以降 / RHEL 8以降（dnf）

```bash
# tmuxをインストール
sudo dnf install tmux -y
```

インストール後、バージョンを確認します。

```bash
tmux -V
```

## Windowsでのインストール（WSL経由）

Windows環境では、WSL（Windows Subsystem for Linux）を使用してtmuxをインストールします。

### 前提条件

WSL 2がインストールされていることを確認してください。WSLのインストール方法は[Microsoftの公式ドキュメント](https://docs.microsoft.com/ja-jp/windows/wsl/install)を参照してください。

### WSL（Ubuntu）でのインストール

WSLのターミナルを開き、以下のコマンドを実行します。

```bash
# パッケージリストを更新
sudo apt update

# tmuxをインストール
sudo apt install tmux -y
```

インストール後、バージョンを確認します。

```bash
tmux -V
```

## インストール確認方法

tmuxが正しくインストールされているか確認するには、以下のコマンドを実行します。

```bash
# バージョン表示
tmux -V
```

正常にインストールされている場合、以下のような出力が表示されます。

```
tmux 3.x
```

（xはマイナーバージョン番号）

### 動作確認

実際にtmuxを起動してみます。

```bash
# tmuxを起動
tmux
```

緑色のステータスバーが画面下部に表示されれば成功です。

tmuxを終了するには、以下のコマンドを入力します。

```bash
exit
```

---

これでtmuxのインストールは完了です。次のセクションでは、tmuxの基本的な使い方を学びましょう。
