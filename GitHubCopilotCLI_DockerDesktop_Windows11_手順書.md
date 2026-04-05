# GitHub Copilot CLI を Docker Desktop の仮想コンテナで使う手順書（Windows 11 初心者向け）

最終更新日: 2026-04-05

---

## 1. この手順書でできること

この手順書では、**Windows 11 + Docker Desktop** 環境で、Ubuntu コンテナ内から **GitHub Copilot CLI（`gh copilot`）** を使えるようにします。

- Windows 側で Docker Desktop を準備
- Ubuntu コンテナを起動
- コンテナ内で GitHub CLI（`gh`）をインストール
- `gh copilot`（組み込みコマンド）を利用
- GitHub 認証して Copilot CLI を実行

---

## 2. 事前準備（必須）

### 必要なもの

1. **Windows 11**（管理者権限があるアカウント推奨）
2. **Docker Desktop**（起動済み）
3. **GitHub アカウント**
4. **GitHub Copilot が利用可能な契約**（個人/Business など）
5. インターネット接続

> 重要: 会社 PC の場合、プロキシやファイアウォール設定で失敗することがあります。うまくいかない場合は社内 IT 管理者に確認してください。

---

## 3. Docker Desktop の確認

1. Windows で Docker Desktop を起動
2. 右下のステータスが **Running** になっていることを確認
3. PowerShell を開いて次を実行

```powershell
docker version
docker run --rm hello-world
```

`hello-world` が成功すれば Docker は正常です。

---

## 4. Ubuntu コンテナを起動

PowerShell で次を実行します。

```powershell
docker pull ubuntu:24.04
docker run -it --name copilot-cli-lab ubuntu:24.04 bash
```

- `docker run` 実行後、プロンプトが `root@...:/#` のように変わればコンテナ内に入れています。
- 以降の作業は**コンテナ内**で実行します。

---

## 5. コンテナ内で GitHub CLI をインストール

以下を順番に実行してください。

```bash
apt update
apt install -y curl ca-certificates gnupg

mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  | dd of=/etc/apt/keyrings/githubcli-archive-keyring.gpg
chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
  > /etc/apt/sources.list.d/github-cli.list

apt update
apt install -y gh
```

確認:

```bash
gh --version
```

---

## 6. Copilot コマンドが使えるか確認（拡張インストール不要）

```bash
gh copilot --help
```

`gh` のバージョンによっては `copilot` は組み込みコマンドです。  
その場合、`gh extension install github/gh-copilot` は不要です。

もし次のメッセージが出たら、正常です（拡張を入れなくて OK）。

```bash
"copilot" matches the name of a built-in command or alias
```

以降はそのまま認証手順へ進んでください。

---

## 7. GitHub にログイン（HTTPS 認証 / Copilot 利用権限を付与）

コンテナ内で次を実行:

```bash
gh auth login --hostname github.com --git-protocol https --web --scopes "read:org,copilot"
gh auth setup-git
```

手順:
1. コマンド実行後に表示される URL を開く
2. 表示されたコードを入力して認証
3. ブラウザで許可を完了
4. コンテナ画面に戻って成功メッセージを確認
5. `gh auth setup-git` により Git の認証ヘルパーを設定（HTTPS で push/pull 可能）

状態確認:

```bash
gh auth status
```

`Git operations for github.com: https` と表示されれば HTTPS 認証設定は完了です。

---

## 8. Copilot CLI を試す

現在の `gh copilot` はプレビュー版のため、以前の `suggest` / `explain` 形式ではなく、`-p` でプロンプトを渡します。

### 対話型（チャット）で使う

```bash
gh copilot
```

- 起動後にそのまま日本語で質問できます（例: `このディレクトリのファイル構成を確認したい`）。
- 終了は `Ctrl + C` または `exit`。

最初の質問を自動で投げて対話を始める場合:

```bash
gh copilot -i "この環境で安全に使えるディスク使用量確認コマンドを教えて"
```

### コマンド提案をしてもらう

```bash
gh copilot -p "現在のディレクトリサイズを大きい順に確認するコマンドを提案してください"
```

### コマンドを説明してもらう

```bash
gh copilot -p "次のコマンドの意味を説明してください: find . -type f -name '*.log' -mtime -7"
```

> 補足: `gh` 側のオプションと Copilot 側のオプションがぶつかる場合は、`--` を入れて区切ります。

---

## 9. コンテナを終了・再開する

### 終了（コンテナ内）

```bash
exit
```

### 再開（Windows PowerShell）

```powershell
docker start -ai copilot-cli-lab
```

### `Ctrl + C` でコンテナ画面から離れてしまった場合

まず状態を確認します。

```powershell
docker ps -a
```

- 状態が `Exited` の場合:

```powershell
docker start -ai copilot-cli-lab
```

- 状態が `Up` の場合:

```powershell
docker exec -it copilot-cli-lab bash
```

> 補足: `Ctrl + C` は実行中の処理を中断することがあります。単にコンテナを抜けたいだけなら `exit` を使う方が安全です。

---

## 10. よくあるエラーと対処

### 1) `gh: command not found`
- `gh` インストール前、またはインストール失敗です。
- 「5. コンテナ内で GitHub CLI をインストール」をやり直してください。

### 2) `gh copilot` が見つからない
- まず `gh --version` を確認し、古い場合は `gh` を更新してください。
- 確認コマンド:

```bash
gh copilot --help
```

- `"copilot" matches the name of a built-in command or alias` はエラーではなく、組み込みコマンドがあるという意味です。

### 3) 認証済みなのに Copilot が使えない
- `gh auth status` でログイン状態を確認
- 必要なら再ログイン:

```bash
gh auth logout
gh auth login --hostname github.com --git-protocol https --web --scopes "read:org,copilot"
gh auth setup-git
```

### 4) 会社ネットワークで接続できない
- プロキシ設定が必要な可能性があります。
- Docker Desktop の Proxy 設定、およびコンテナ内 `HTTP_PROXY` / `HTTPS_PROXY` を確認してください。

### 5) `Ctrl + C` を押してコンテナから外れてしまった
- コンテナが停止したか、起動したままかで再開方法が変わります。
- まず確認:

```bash
docker ps -a
```

- `Exited` なら:

```bash
docker start -ai copilot-cli-lab
```

- `Up` なら:

```bash
docker exec -it copilot-cli-lab bash
```

---

## 11. 初心者向けの運用ポイント

- はじめは `gh copilot -p "次のコマンドの意味を説明してください: <command>"` を多めに使うと安全です。
- 提案されたコマンドは、実行前に必ず意味を確認しましょう。
- 重要データがある環境では、`rm` や `sudo` を含むコマンドを慎重に扱ってください。

---

## 12. 片付け（不要になった場合）

### コンテナ削除（Windows PowerShell）

```powershell
docker rm -f copilot-cli-lab
```

### イメージ削除（任意）

```powershell
docker rmi ubuntu:24.04
```

---

## 13. まとめ

この手順で、Windows 11 の Docker Desktop 上の Ubuntu コンテナから GitHub Copilot CLI を使えるようになります。  
慣れてきたら、同じ設定を `Dockerfile` 化して再利用すると、毎回のセットアップ時間を短縮できます。
