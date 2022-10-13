## 必要なアプリのインストール
- [Node.js](https://nodejs.org/ja/) (LTS版推奨) JavaScript環境 必須
- [Git](https://git-scm.com/downloads) バージョン管理ツール 必須
- [Visual Studio Code](https://azure.microsoft.com/ja-jp/products/visual-studio-code/) コードエディタ 必須ではないが推奨

## NodeCG
### 導入
NodeCG用の空フォルダを作る
上で作ったフォルダをコマンドプロンプトで開く(エクスプローラーで開いてアドレスバーに`cmd`と入力してEnter)
コマンドプロンプトでNodeCGのセットアップ
```shell
npx nodecg-cli setup
```
NodeCG installedと表示されたら
移動
```shell
cd bundles
```
ダウンロード
```shell
git clone https://github.com/KU-eSports/kuest-streaming.git
```
移動
```shell
cd kuest-streaming
```
必要なライブラリのインストール
```shell
npm install
```
ビルド
```shell
npm run build
```

### 実行
NodeCG用のフォルダをコマンドプロンプトで開く
```shell
npm start
```
表示されたURL(デフォルトだと[http://localhost:9090](http://localhost:9090))をブラウザで開くと操作パネルが表示される