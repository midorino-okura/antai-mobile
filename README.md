# あんたい Mobile 試作版

- `index.html`: 編集画面・基本整形・コピー・TXT読み込み/保存・自動保存
- `manifest.json`: PWA設定
- `sw.js`: オフライン向けキャッシュの簡易設定

## 注意
試作版です。基本整形の内容は暫定で、SmartWrapは未実装。
ブラウザのローカル保存を使います。ファイル保存/クリップボード機能はブラウザや配信環境によって制限があります。
PWAとしてService Workerを使うにはHTTPSまたはlocalhostで開く必要があります。


Diagnostic build v21: temporary IME event logger added for troubleshooting. It records event type, inputType, composition state, cursor positions, and a short text excerpt. It does not insert or complete brackets.
