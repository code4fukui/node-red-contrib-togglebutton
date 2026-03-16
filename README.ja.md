# node-red-contrib-togglebutton
English README is here: [README.md](README.md)

Node-REDのトグルボタンノードです。

## 機能
- 1/0を出力するシンプルなトグルボタンノード
- `POST`リクエストによりボタンの状態を切り替えられる

## 使い方
1. Node-REDのパレットにノードが表示されます。
2. ノードをキャンバスにドラッグ&ドロップします。
3. ノードの設定で名前を変更できます。  
4. ボタンをクリックすると、1/0が出力されます。
5. `/toggle-button/:id`エンドポイントに`POST`リクエストを送信することで、ボタンの状態を切り替えられます。

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
