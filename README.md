# iPad "Now" ダッシュボード

Google カレンダーの予定から「今やるべきこと」を iPad に表示し続けるWebアプリ。

```
Google カレンダー
   ↓  Code.gs（Google Apps Script：今日〜明日の予定を JSON で返す）
index.html（GitHub Pages で公開）
   ↓
iPad Pro（「ホーム画面に追加」で全画面表示）
```

`index.html` はそのまま開くと**デモ表示**になる（サンプルの予定）。

---

## 1. Apps Script（カレンダー → JSON）

1. https://script.google.com →「新しいプロジェクト」
2. `Code.gs` の中身をすべて貼り付ける
3. `TOKEN` を長いランダム文字列に変更する（Mac のターミナルで生成できる）
   ```bash
   openssl rand -hex 16
   ```
4. 左の ⚙「プロジェクトの設定」→ タイムゾーンを **(GMT+09:00) 東京** にする
5. 関数 `testFetch` を選んで「実行」→ 権限を承認 → 実行ログに今日の予定と色IDが出ればOK
6. 右上「デプロイ」→「新しいデプロイ」→ 種類「ウェブアプリ」
   - 次のユーザーとして実行：**自分**
   - アクセスできるユーザー：**全員**（トークンがないとデータは返らない）
7. 表示されたウェブアプリ URL（`https://script.google.com/macros/s/…/exec`）を控える
8. 確認：ブラウザで `…/exec?token=あなたのトークン` を開いて JSON が出ればOK

> コードを直したら「デプロイ」→「デプロイを管理」→ 編集（鉛筆）→ バージョン「新バージョン」→ デプロイ。URL は変わらない。

## 2. GitHub Pages（ページを公開）

```bash
cd ipad-now
git init
git add index.html README.md
git commit -m "first version"
git branch -M main
git remote add origin https://github.com/nooonine9/ipad-now.git
git push -u origin main
```

GitHub のリポジトリ → Settings → Pages → Source「Deploy from a branch」→ `main` / `(root)` → Save。
数分後に `https://nooonine9.github.io/ipad-now/` で開ける。

> `Code.gs` のトークンを書き換えた後はリポジトリに入れないこと（公開リポジトリだと誰でも読める）。
> URL とトークンはページ内の設定画面から入力し、iPad の中にだけ保存する。

## 3. iPad の設定

1. Safari で `https://nooonine9.github.io/ipad-now/` を開く → 共有 →「ホーム画面に追加」
2. ホーム画面のアイコンから開く → 右下の ⚙︎ → Apps Script URL とトークンを入力 →「保存」
3. 設定 →「画面表示と明るさ」→「自動ロック」→ **なし**
4. 充電したまま置く
5. （任意）設定 →「アクセシビリティ」→「アクセスガイド」をオン → アプリを開いてサイドボタンを3回押して固定

## 4. カスタマイズ

`index.html` の `CONFIG` を編集する。

- `TYPES`：色ID → 種類名。`label` を自分の種類（例：`"2": { label: "研究", … }`）に書き換える
- `MAX_NOW`：予定が重なったときに並べる数（短い予定が上）
- `TIMELINE_START` / `TIMELINE_END`：タイムラインの表示範囲
- `NIGHT`：夜間に暗くする時間帯と明るさ
- `SHIFT_PX`：焼き付き対策で画面をずらす幅

## 動作メモ

- カレンダーは5分ごとに取得、表示は5秒ごとに更新
- 取得に失敗しても前回のデータで表示を続け、左下にエラーを表示
- 焼き付き対策：黒背景・1分ごとに数pxずらす・夜間減光
