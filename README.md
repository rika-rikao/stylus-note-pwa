# スタイラスチューニング・ノート試作（GitHub Pages + PWA）

## 配置手順

1. GitHub で新しいリポジトリを作成（例: `stylus-note`、Public）
2. このフォルダの中身をすべてリポジトリ直下にアップロード
   - `index.html` / `manifest.webmanifest` / `sw.js`
   - `icon-192.png` / `icon-512.png` / `icon-maskable-512.png`
   - `icon.svg`（ベクター形式。拡大しても粗くならないマスター用）
3. リポジトリの **Settings → Pages** で、Source を「Deploy from a branch」、
   Branch を `main` / `(root)` にして Save
4. 数分後に `https://rika-rikao.github.io/<リポジトリ名>/` で公開される

## インストール（Android Chrome）

公開 URL を Chrome で開く → メニュー（⋮）→「アプリをインストール」
（出ない場合は「ホーム画面に追加」でも可）。ホーム画面から全画面の
スタンドアロンアプリとして起動でき、一度開けばオフラインでも動きます。

## 更新方法

新しい版に差し替えるときは、`index.html` を差し替えて **sw.js の
`CACHE` のバージョンを上げる**（例: `stylus-note-v2` → `stylus-note-v3`）。
これを忘れると、インストール済みの端末に古い版が残り続けます。

## 備考

- フォント（Google Fonts）と PDF 取り込み用のライブラリはオンライン
  読み込みです。オフライン時はフォントが代替表示になります。
- アプリ内のデータ保存（プロファイル等）はブラウザの localStorage を
  使うため、インストールした端末・ブラウザごとに保持されます。
