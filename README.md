# GitHub Copilot CLI × Docker Desktop セットアップガイド（Windows 11）

> Windows 11 + Docker Desktop 環境で GitHub Copilot CLI を使えるようにするための手順書です。

---

## 概要

このリポジトリでは、**Windows 11** 上の **Docker Desktop** で Ubuntu コンテナを立ち上げ、
その中から **GitHub Copilot CLI（`gh copilot`）** を利用するための手順をまとめています。

コマンドラインに不慣れな初心者の方でも進められるよう、各ステップを丁寧に解説しています。

---

## できること

- Docker Desktop を使って Ubuntu コンテナを準備する
- コンテナ内に GitHub CLI（`gh`）をインストールする
- GitHub アカウントで認証（HTTPS / Web ブラウザ経由）
- `gh copilot` を使ってコマンドの提案・説明を受ける

---

## 必要なもの

| 必要なもの | 備考 |
|---|---|
| Windows 11 | 管理者権限推奨 |
| Docker Desktop | 起動済みであること |
| GitHub アカウント | |
| GitHub Copilot の契約 | 個人プラン / Business など |
| インターネット接続 | |

---

## 手順書

詳細な手順は以下のファイルをご覧ください。

📄 [GitHubCopilotCLI_DockerDesktop_Windows11_手順書.md](./GitHubCopilotCLI_DockerDesktop_Windows11_手順書.md)

### 手順の流れ

1. Docker Desktop の動作確認
2. Ubuntu コンテナの起動
3. GitHub CLI（`gh`）のインストール
4. `gh copilot` コマンドの確認
5. GitHub 認証（HTTPS / Web）
6. Copilot CLI の実行（提案・説明）
7. コンテナの終了・再開方法
8. よくあるエラーと対処法

---

## クイックスタート

```powershell
# Docker Desktop が起動していることを確認
docker version

# Ubuntu コンテナを起動
docker run -it --name copilot-cli-lab ubuntu:24.04 bash
```

コンテナ内で:

```bash
# GitHub CLI をインストール
apt update && apt install -y curl ca-certificates gnupg
mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  | dd of=/etc/apt/keyrings/githubcli-archive-keyring.gpg
chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
  > /etc/apt/sources.list.d/github-cli.list
apt update && apt install -y gh

# GitHub にログイン
gh auth login --hostname github.com --git-protocol https --web --scopes "read:org,copilot"

# Copilot CLI を使う
gh copilot -p "ls コマンドの使い方を教えてください"
```

---

## ライセンス

本リポジトリのドキュメントは自由にご利用ください。
