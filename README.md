# Rust 学習用リポジトリ (`projects_rust`) 運用ワークフロー

このリポジトリでは、Cargo Workspace を使った Rust の試作プログラム管理と、ブランチ運用・プルリクエスト（PR）・セルフレビューを実践します。

---

## 1. ディレクトリ構成

リポジトリのルートにある `Cargo.toml` で、全サブプロジェクトを一元管理します。

```text
projects_rust/
├── .gitignore
├── Cargo.toml
├── README.md
├── rust_test1/
│   ├── Cargo.toml
│   ├── src/
│   │   └── main.rs
│   └── doc/
└── rust_test2/
    ├── Cargo.toml
    ├── src/
    │   └── main.rs
    └── doc/
```

作成前は、まだサブプロジェクトやルートの `Cargo.toml` が存在しない場合があります。

---

## 2. 日常の開発サイクル

`main` ブランチでは直接作業せず、対象プログラムごとの作業ブランチを作成します。

### Step 1: 作業ブランチを作成する

作業を開始する前に `main` を最新化します。

```bash
git switch main
git pull origin main
git switch -c dev_test1
```

ブランチ名は対象に応じて変更します。

```text
rust_test1 の作業: dev_test1
rust_test2 の作業: dev_test2
```

### Step 2: プロジェクト雛形を作成する

サブディレクトリ内に独立した `.git` が作られないよう、必ず `--vcs none` を指定します。

```bash
cargo new rust_test1 --vcs none
mkdir -p rust_test1/doc
```

作成後、ルートの `Cargo.toml` にサブプロジェクトを追加します。

```toml
[workspace]
resolver = "2"
members = [
    "rust_test1",
]
```

複数のサブプロジェクトがある場合は、`members` に各プロジェクト名を追加します。

### Step 3: 実装・動作確認を行う

`src/` に実装し、`doc/` に学習メモや設計メモを作成します。

ルートディレクトリから、対象パッケージを指定して実行・テストします。

```bash
cargo run -p rust_test1
cargo test -p rust_test1
cargo fmt --all --check
```

問題がないことを確認してからコミットします。

```bash
git add .
git diff --cached
git commit -m "Add rust_test1"
```

### Step 4: リモートへプッシュし、PR を作成する

作業ブランチをリモートへプッシュします。

```bash
git push -u origin dev_test1
```

GitHub 上で `dev_test1` から `main` への Pull Request を作成します。

PR の説明には、少なくとも次を記載します。

- 実装・変更内容
- 動作確認方法
- 確認した環境
- 未解決事項や注意点

### Step 5: 別デバイスで動作確認する

必要に応じて別端末で作業ブランチを取得し、動作を確認します。

```bash
git fetch origin
git switch dev_test1
cargo run -p rust_test1
cargo test -p rust_test1
```

環境依存の問題がないか確認したら、GitHub の PR の **Files changed** タブでコードと `doc/` の差分を確認します。

### Step 6: マージとブランチ整理を行う

レビューと動作確認が完了したら、GitHub 上で PR を Merge します。

その後、開発機側で `main` を同期し、不要になったローカルブランチを削除します。

```bash
git switch main
git pull origin main
git branch -d dev_test1
```

リモートブランチも不要になった場合は、GitHub 上または次のコマンドで削除します。

```bash
git push origin --delete dev_test1
```

---

## 3. ワークフロー自体を更新する場合

運用ルールを変更する場合も、`main` を直接編集せず、ドキュメント用の作業ブランチを作成して PR を経由します。

```bash
git switch main
git pull origin main
git switch -c docs/update-workflow
```

`README.md` を編集したら、変更内容を確認してコミットします。

```bash
git diff
git add README.md
git commit -m "Docs: update workflow in README"
git push -u origin docs/update-workflow
```

GitHub 上で `docs/update-workflow` から `main` への Pull Request を作成し、レビュー後に Merge します。
