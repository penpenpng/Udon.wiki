開発の上で人間が触る部分は基本的に `/Assets` 以下のみ (その他の部分は Unity が都度自動的に更新する) なので、その部分だけ解説します。

- `/Objects`: ゲームに登場する形を伴う GameObject (キャラクター, 地形, 弾) とそれに関連する諸ファイルを格納する
  - `/(ObjectName)`: `(ObjectName)` の Prefab と、それにアタッチする Script, Animation, Texture を格納する
- `/Plugins`: 人間が触る部分ではありません
- `/Scenes`: 各シーンとそれに関連する諸ファイルを格納する
  - `/(SceneName)`: `(SceneName)` のシーンオブジェクトと、シーン遷移を管理するためのマネージャオブジェクトの Prefab、およびそれにアタッチする Script を格納する
- `/Script`: 以上のどこにも含まれない Script を格納する