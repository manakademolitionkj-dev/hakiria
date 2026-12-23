ハキリア (hakiria) スタンドアロンアプリ版 (PWA) v4

【構成】
- index.html            本体（明朝体ヘッダー・ゼロCDN・IndexedDB永続化・ZIP展開・自動代謝内蔵）
- manifest.webmanifest  Android Chrome「アプリをインストール」設定
- sw.js                 オフライン起動用 Service Worker
- icon-192.png / 512.png アプリアイコン（円弧切り欠き葉片・ハキリアリ）

【対応するインポート形式】
- hakiria-portable-....zip（catalog.json + records/*.md + images/*）
- Hakiria_..._export.zip（data.json + images/*）
- 単体の data.json / catalog.json / バックアップJSON
