### 概要
* Dijkstra APIをたたいた時にどのようなjsonを返すかきめる

### 事前検討
* こんな感じのjsonを返そうと思っている
  * https://drive.google.com/file/d/1rCvYe5DO__Dd4VTFf0jZA-y0FwsuutYw/view?usp=sharing
  * 参考: https://docs.google.com/presentation/d/1EhfbxAE6LtTVsBqoHw1MRpNXZ_GG75qu0dqEH_7ZuzU/edit?usp=sharing
* 探索成功した際には `status` が `OK`, それ以外は `NG`
  * NGの例
    * 入力されたグラフが不正(サイズが合ってない、コスト行列に数値以外の文字列が含まれる、etc)
    * グラフは正しいが、スタートノードからゴールノードに到達することができない
    * その他システムエラー
* `OK` の時は `search_info` に探索結果情報を格納する
* `NG` の時は `message` とかにエラーの理由を格納する

***

### 議事メモ
* `NG` の時は `message` と `error_code` を返す

### 決定事項
* 基本的に上記の構成で問題なし
* Httpレスポンスコードはぜんぶ `200`
* とりあえずGetリクエストでバックエンドサーバにアクセスする
  * ちょっと調べてみてPOSTのほうがよさそうであれば変更する