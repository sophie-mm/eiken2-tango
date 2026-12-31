# 英検2級 単語アプリ

語彙対策と長文対策、全3,160語（語彙対策1,798語／長文対策1,362語）を品詞ごとにブロックで学べる、英検2級の単語アプリです。WORD / HINT / QUIZ / SPELL の4つのモードがあります。

公開URL（想定）: https://sophie-mm.github.io/eiken2-tango/

## 学習記録について

「覚えた／覚えてない」の記録や、自分で追加した単語は、**各利用者の端末内（ブラウザの localStorage）にのみ保存**されます。サーバーには送信されません。別の端末や別のブラウザでは記録は引き継がれず、ブラウザのサイトデータを削除すると記録も消えます。

## GitHub Pages への公開手順

1. GitHub で新しいリポジトリを作成します。
   - Repository name: `eiken2-tango`
   - Public を選択します。
2. この zip を解凍し、中身（`index.html`、`sw.js`、`manifest.webmanifest`、`.nojekyll`、`README.md`、`assets` フォルダ）をすべて、リポジトリのトップ（直下）にアップロードします。
   - zip ファイルそのものや、解凍してできたフォルダごとではなく、**中身を直下に**置いてください。
   - アップロードは、リポジトリ画面の「Add file」→「Upload files」から、ファイルと `assets` フォルダをまとめてドラッグ＆ドロップできます。
3. リポジトリの「Settings」→ 左メニューの「Pages」を開きます。
4. 「Build and deployment」の Source で「Deploy from a branch」を選び、Branch は `main`、フォルダは `/ (root)` にして「Save」します。
5. 数分待つと https://sophie-mm.github.io/eiken2-tango/ で公開されます（Settings → Pages の上部にもURLが表示されます）。

## スマホのホーム画面に追加する方法

ホーム画面に追加すると、白猫のアイコンからアプリのように起動できます。

### iPhone（Safari）

1. Safari で https://sophie-mm.github.io/eiken2-tango/ を開きます。
2. 画面下の共有ボタン（四角から矢印が出ているアイコン）をタップします。
3. 「ホーム画面に追加」を選び、「追加」をタップします。

### Android（Chrome）

1. Chrome で https://sophie-mm.github.io/eiken2-tango/ を開きます。
2. 右上のメニュー（︙）をタップします。
3. 「ホーム画面に追加」または「アプリをインストール」を選びます。

## ファイル構成

- `index.html` … アプリ本体（単語データ込み）
- `audio/` … 見出し3,160件の生成音声（32ブロックmp3。最初に全部は読み込まず、必要な分だけ読み込んで端末に残します。読み込めなかったときと自分で追加した語は端末の読み上げで読みます）
- `eiken2-audio-index.json` … 音声の開始・終了位置の索引
- `manifest.webmanifest` … PWA用マニフェスト（アプリ名・アイコン）
- `sw.js` … service worker（network-first。オンライン時は常に最新版を表示し、オフライン時だけキャッシュを使います）
- `assets/` … アイコン類（icon-192 / icon-512 / maskable / apple-touch-icon / favicon）
- `.nojekyll` … GitHub Pages でそのまま配信するための空ファイル
