# p5.js Template P

[en](../../README.md) / **ja**

[p5.js](https://p5js.org/) のスケッチを作るためのテンプレートです。以下のツールを使います。

- コードエディター： [Visual Studio Code](https://code.visualstudio.com/)
- その他： [Prettier](https://prettier.io/)

[ほかのテンプレート](https://fal-works.github.io/p5js-templates/ja/)も見てみてください。


## 使いかた

### 環境の準備

一般的に、以下は1回だけやれば大丈夫です。

1. 次のソフトウェアをインストールします。

   - [Visual Studio Code](https://code.visualstudio.com/) (VS Code in short)
   - [Node.js](https://nodejs.org/)

2. 次の VS Code 拡張機能をインストールします。

    - [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)  
    （コマンドラインでやる場合： `code --install-extension esbenp.prettier-vscode`）

### スケッチの作成

このテンプレートを使って新しいスケッチを作るたびに、以下を行ってください。

1. このテンプレートをコピーして、自分のスケッチのフォルダーを作ります。

2. Prettier 用の VS Code 拡張機能（上記参照）がもし無効化されてたら、有効化します。

これで、ソースコードを保存するたびに Prettier が自動的に動作します。

### スケッチの編集

1. `script.js` を自由に編集します。

2. 結果を見るには `index.html` を開きます。


## 豆知識

Prettier 用の VS Code 拡張機能は、それ自体が Prettier をバンドルしています（当該拡張機能の説明を参照）。このテンプレートが npm で依存パッケージを管理しなくても普通に動作するのはそのためです。
