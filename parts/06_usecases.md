# 実践的なユースケース

このセクションでは、tmuxが特に威力を発揮する実践的なシーンを紹介します。「こんな時にtmuxがあれば...」という場面を、Before/After形式で解説します。

## リモートサーバー作業（SSH + tmux）

### こんな時に便利

- サーバーでの長時間作業中にネットワークが切断された
- 自宅で始めた作業を、会社に着いてから続けたい
- 複数のサーバーを同時にモニタリングしたい

### Before: tmuxなしの場合

```
あなた: SSHでサーバーに接続
あなた: 大規模なデータベースマイグレーションを開始
あなた: 「2時間かかるな、コーヒーでも...」

[10分後、Wi-Fiが一瞬切断]

あなた: 「接続が切れた！マイグレーションどうなった!?」
→ プロセスが中断され、データが中途半端な状態に...
```

### After: tmuxありの場合

```
あなた: SSHでサーバーに接続
あなた: tmuxセッションを作成して作業開始
あなた: 「2時間かかるな、コーヒーでも...」

[10分後、Wi-Fiが一瞬切断]

あなた: 「接続が切れた。でも大丈夫」
あなた: 再接続してtmux attachするだけ
→ マイグレーションは何事もなく継続中！
```

### 実際の作業フロー

**ステップ1: サーバーに接続してtmuxセッションを作成**

```bash
# サーバーにSSH接続
ssh user@example.com

# 作業用のセッションを作成（名前を付けておく）
tmux new -s migration
```

**ステップ2: 作業を開始**

```bash
# 長時間かかる処理を実行
./run_migration.sh
```

**ステップ3: 必要に応じてデタッチ**

```bash
# Ctrl+b d でデタッチ（セッションはバックグラウンドで継続）
```

**ステップ4: 後から再接続**

```bash
# 再度SSHで接続
ssh user@example.com

# セッションに再接続
tmux attach -t migration

# 作業が継続していることを確認！
```

### プロのテクニック：SSH切断時の自動復帰

`.bashrc`に以下を追加しておくと、SSH接続時に自動でtmuxに入れます。

```bash
# SSH接続時に既存セッションがあればアタッチ、なければ新規作成
if [[ -n "$SSH_CONNECTION" ]] && [[ -z "$TMUX" ]]; then
    tmux attach -t main 2>/dev/null || tmux new -s main
fi
```

---

## 長時間実行タスクの管理

### こんな時に便利

- ビルドやテストを走らせながら別の作業をしたい
- 複数の処理を同時に監視したい
- ログを見ながらコマンドも打ちたい

### Before: 複数のターミナルウィンドウ

```
[ターミナル1] npm run build（実行中、触れない）
[ターミナル2] テストを実行したいけど、ビルド終わってから？
[ターミナル3] あれ、どのウィンドウがどれだっけ...

→ ウィンドウが散乱して管理不能に
```

### After: tmuxのペイン分割

```
┌─────────────────────────────────────────┐
│ $ npm run build                        │
│ Building... 45%                        │
├─────────────────────────────────────────┤
│ $ npm test                             │
│ Running tests...                       │
├────────────────────┬────────────────────┤
│ $ tail -f app.log  │ $ vim src/app.ts  │
│ [INFO] Request...  │ (編集作業中)       │
└────────────────────┴────────────────────┘

→ 1画面で全てを把握！
```

### 実際の作業フロー

**ステップ1: 開発用セッションを作成**

```bash
tmux new -s dev
```

**ステップ2: ペインを分割して各タスクを配置**

```bash
# 水平分割（上下）
# Ctrl+b "

# 垂直分割（左右）
# Ctrl+b %
```

**ステップ3: 各ペインでタスクを実行**

```bash
# ペイン0: ビルドプロセス
npm run build --watch

# ペイン1に移動（Ctrl+b 矢印キー）して、テスト実行
npm test --watch

# ペイン2: ログ監視
tail -f logs/app.log

# ペイン3: 通常の開発作業
vim src/app.ts
```

### プロのテクニック：レイアウトの保存

よく使うレイアウトはシェルスクリプトにしておくと便利です。

```bash
#!/bin/bash
# dev-layout.sh - 開発用レイアウトを一発で構築

tmux new-session -d -s dev

# 最初のペインでビルド
tmux send-keys -t dev 'npm run build --watch' Enter

# 下にペイン追加してテスト
tmux split-window -v -t dev
tmux send-keys -t dev 'npm test --watch' Enter

# 右にペイン追加してログ
tmux split-window -h -t dev
tmux send-keys -t dev 'tail -f logs/app.log' Enter

# セッションにアタッチ
tmux attach -t dev
```

---

## 開発環境の構築例

### こんな時に便利

- フロントエンド、バックエンド、DBを同時に起動したい
- 開発サーバーを複数立ち上げる必要がある
- マイクロサービス構成で複数のプロセスを管理したい

### フルスタック開発環境の例

```
┌─────────────────────────────────────────┐
│ [0] Frontend: npm run dev (port 3000)   │
├─────────────────────────────────────────┤
│ [1] Backend: python manage.py runserver │
├─────────────────────────────────────────┤
│ [2] Database: docker-compose up db      │
├─────────────────────────────────────────┤
│ [3] Shell: 自由に使える作業用           │
└─────────────────────────────────────────┘
```

### 環境構築スクリプト

```bash
#!/bin/bash
# fullstack-dev.sh - フルスタック開発環境を一発起動

SESSION="fullstack"

# 既存セッションがあれば削除
tmux kill-session -t $SESSION 2>/dev/null

# 新規セッション作成（最初のウィンドウはフロントエンド）
tmux new-session -d -s $SESSION -n 'frontend'
tmux send-keys -t $SESSION:frontend 'cd frontend && npm run dev' Enter

# バックエンド用ウィンドウ
tmux new-window -t $SESSION -n 'backend'
tmux send-keys -t $SESSION:backend 'cd backend && source venv/bin/activate && python manage.py runserver' Enter

# データベース用ウィンドウ
tmux new-window -t $SESSION -n 'database'
tmux send-keys -t $SESSION:database 'docker-compose up db' Enter

# 作業用ウィンドウ（ペイン分割）
tmux new-window -t $SESSION -n 'work'
tmux split-window -h -t $SESSION:work
tmux send-keys -t $SESSION:work.0 'cd frontend' Enter
tmux send-keys -t $SESSION:work.1 'cd backend && source venv/bin/activate' Enter

# 最初のウィンドウに戻る
tmux select-window -t $SESSION:frontend

# セッションにアタッチ
tmux attach -t $SESSION
```

### 使い方

```bash
# スクリプトを実行するだけで環境が整う
./fullstack-dev.sh

# ウィンドウの切り替え
# Ctrl+b 0  → フロントエンド
# Ctrl+b 1  → バックエンド
# Ctrl+b 2  → データベース
# Ctrl+b 3  → 作業用
```

---

## ペアプログラミング

### こんな時に便利

- リモートで同僚と一緒にコーディングしたい
- 画面共有よりも軽量な方法で協業したい
- 先輩にリアルタイムでコードレビューしてもらいたい

### Before: 画面共有ツールを使用

```
問題点:
- 帯域を大量に消費
- 遅延が発生する
- 操作権の切り替えが面倒
- ツールのインストールが必要
```

### After: tmuxでセッション共有

```
メリット:
- 軽量（テキストのみ）
- ほぼリアルタイム
- 両者が同時に操作可能
- SSHさえあればOK
```

### 実際の作業フロー

**方法1: 同じサーバー上でセッション共有**

```bash
# ホスト側: 共有用セッションを作成
tmux new -s pair

# ゲスト側: 同じサーバーにSSHして、セッションに参加
ssh user@server.com
tmux attach -t pair

# これで両者が同じ画面を共有！
```

**方法2: tmate（tmuxのペアプログラミング特化版）を使用**

```bash
# tmateをインストール（macOS）
brew install tmate

# tmateセッションを開始
tmate

# 表示されるURLをペアに共有
# 例: ssh xxxxxx@nyc1.tmate.io

# ペアはそのURLにSSH接続するだけ
ssh xxxxxx@nyc1.tmate.io
```

### セッション共有のTips

```bash
# 読み取り専用で参加（見るだけ）
tmux attach -t pair -r

# 別々のウィンドウで作業して、必要な時だけ同じウィンドウに
# Ctrl+b w でウィンドウ一覧を表示
```

---

## 複数プロジェクトの同時管理

### こんな時に便利

- 複数のプロジェクトを並行して作業している
- プロジェクト間を素早く切り替えたい
- 各プロジェクトの状態を保持したまま移動したい

### Before: ディレクトリを行ったり来たり

```bash
cd ~/projects/project-a
# 作業...
cd ~/projects/project-b
# 作業...
cd ~/projects/project-a  # また戻る
# 「あれ、さっきどこまでやったっけ...」
```

### After: プロジェクトごとにセッション

```
[セッション: project-a]
├── ウィンドウ0: エディタ
├── ウィンドウ1: 開発サーバー
└── ウィンドウ2: テスト

[セッション: project-b]
├── ウィンドウ0: エディタ
├── ウィンドウ1: 開発サーバー
└── ウィンドウ2: ドキュメント

→ Ctrl+b s でセッション一覧、瞬時に切り替え！
```

### 実際の作業フロー

**ステップ1: プロジェクトごとにセッションを作成**

```bash
# プロジェクトAのセッション
tmux new -s project-a -c ~/projects/project-a

# デタッチして（Ctrl+b d）、プロジェクトBのセッション
tmux new -s project-b -c ~/projects/project-b
```

**ステップ2: セッション間の切り替え**

```bash
# tmux内でセッション一覧を表示
# Ctrl+b s

# または、コマンドで直接切り替え
# Ctrl+b :
# switch-client -t project-a
```

**ステップ3: セッション一覧の確認**

```bash
# 全セッションの一覧
tmux list-sessions

# 出力例:
# project-a: 3 windows (created Mon Jan 27 10:00:00 2025)
# project-b: 2 windows (created Mon Jan 27 11:30:00 2025)
```

### プロのテクニック：セッション起動スクリプト

プロジェクトごとに起動スクリプトを用意しておくと便利です。

```bash
#!/bin/bash
# ~/bin/start-project.sh

PROJECT=$1
PROJECT_PATH=~/projects/$PROJECT

if [ -z "$PROJECT" ]; then
    echo "使い方: start-project.sh <project-name>"
    exit 1
fi

# 既存セッションがあればアタッチ
tmux attach -t $PROJECT 2>/dev/null && exit 0

# なければ新規作成
tmux new-session -d -s $PROJECT -c $PROJECT_PATH
tmux send-keys -t $PROJECT 'git status' Enter
tmux attach -t $PROJECT
```

使い方:

```bash
# プロジェクトを起動（既存があればアタッチ、なければ新規）
start-project.sh project-a
```

---

## まとめ：tmuxが変える作業効率

| シーン | Before | After |
|--------|--------|-------|
| リモート作業 | 切断で作業が消える | セッションが生き続ける |
| マルチタスク | ウィンドウが散乱 | 1画面で全て把握 |
| 開発環境 | 毎回手動で起動 | スクリプトで一発 |
| ペアプロ | 重い画面共有 | 軽量なセッション共有 |
| 複数プロジェクト | cd地獄 | セッション切り替え |

tmuxを使いこなすことで、ターミナル作業の効率が劇的に向上します。最初は覚えることが多く感じるかもしれませんが、基本操作を身につければ、すぐに「tmuxなしでは作業できない」と感じるようになるでしょう。

---

次のセクションでは、tmuxをさらに使いやすくするカスタマイズ方法を解説します。
