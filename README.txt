ハキリア (hakiria) スタンドアロンアプリ版 (PWA) v3

【構成】
- index.html            本体（明朝体ヘッダー・ゼロCDN・IndexedDB永続化・ZIP展開・自動代謝内蔵）
- manifest.webmanifest  Android Chrome「アプリをインストール」設定
- sw.js                 オフライン起動用 Service Worker
- icon-192.png / 512.png アプリアイコン（円弧切り欠き葉片・ハキリアリ）

【Androidスマホへのインストール手順】
1. このZIPを展開し、中身を GitHub Pages / Cloudflare Pages / Netlify 等の静的ホスティング（HTTPS）へ配置する。
2. AndroidのChromeでそのURLを開く。
3. 右上メニュー →「アプリをインストール」を実行。
4. ホーム画面の「ハキリア」アイコンから起動し、「搬入」タブから既存のZIPまたはJSONを読み込む。
