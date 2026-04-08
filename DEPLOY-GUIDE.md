# GitHub Pages デプロイ手順ガイド

## 前提

- GitHubアカウントがあること
- Git がPCにインストールされていること

---

## 手順

### 1. GitHubでリポジトリを作成

1. https://github.com/new にアクセス
2. Repository name に `iizuka-dental-estimate` と入力
3. **Private** を選択（医院専用のため非公開推奨）
4. 「Create repository」をクリック

### 2. ローカルからプッシュ

ターミナル（コマンドプロンプト）で `iizuka-dental-ghpages` フォルダに移動し、以下を実行：

```bash
cd iizuka-dental-ghpages

git init
git add .
git commit -m "初回デプロイ"
git branch -M main
git remote add origin https://github.com/<あなたのユーザー名>/iizuka-dental-estimate.git
git push -u origin main
```

### 3. GitHub Pages を有効化

1. GitHubのリポジトリページを開く
2. **Settings** タブをクリック
3. 左メニューの **Pages** をクリック
4. Source で **Deploy from a branch** を選択
5. Branch を **main** 、フォルダを **/ (root)** に設定
6. 「Save」をクリック

### 4. アクセス確認

数分後、以下のURLでアクセスできます：

```
https://<ユーザー名>.github.io/iizuka-dental-estimate/
```

※ Private リポジトリでも GitHub Pages は公開URLになります。
アクセス制限が必要な場合は下記「アクセス制限」を参照してください。

---

## 更新方法

ファイルを修正したら：

```bash
git add .
git commit -m "内容を更新"
git push
```

プッシュ後、1〜2分で自動反映されます。

---

## アクセス制限について

GitHub Pages（無料）は誰でもアクセスできるURLになります。
URLを知っている人だけがアクセスできる状態ですが、完全な制限ではありません。

より厳密なアクセス制限が必要な場合の選択肢：

1. **GitHub Enterprise** - GitHub Pages のアクセス制限が可能（有料）
2. **Cloudflare Pages + Access** - 無料プランでもメール認証によるアクセス制限が可能
3. **Netlify + Password Protection** - パスワード保護が可能（Pro プラン $19/月〜）
4. **Basic認証を追加** - 簡易的なパスワード入力をHTML/JSで実装（完全ではないが抑止力にはなる）

医院専用ツールなので、URLを共有する相手を限定するだけでも十分実用的です。

---

## トラブルシューティング

| 問題 | 対処法 |
|------|--------|
| ページが表示されない | Settings → Pages で設定を確認。反映まで数分かかることがある |
| 404エラー | ファイル名が `index.html` であることを確認 |
| CSSが崩れる | ブラウザのキャッシュをクリア（Ctrl+Shift+R） |
| データが消えた | localStorageはブラウザごと。別ブラウザでは空の状態から始まる |
