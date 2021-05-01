## Tile を新規登録する

1. `/Assets/Objects/Tilemap/Sprites` を Project ビューで開いて画像ファイルをドラッグアンドドロップ
2. 今追加したファイルについて Inspector ビューを開いて Pixels Per Unit を元画像の一辺の長さに合わせる
3. `/Assets/Objects/Tilemap/Palette` をダブルクリック → Scene ビュー右下に出現した Open Tile Palette をクリック
4. 画面左上のドロップダウンメニューで「Palette」が選択されていることを確認し、先程追加した Sprite を Project ビューからドラッグアンドドロップ。保存場所を聞かれるので `Assets/Objects/Tilemap/Tiles` とする

## 登録済みの Tile を削除する

1. `/Assets/Objects/Tilemap/Palette` をダブルクリック → Scene ビュー右下に出現した Open Tile Palette をクリック
2. 画面左上のドロップダウンメニューで「Palette」が選択されていることを確認する
3. Edit をクリックして Palette 編集モードにする
4. 一番上のツール選択から一番左の選択ツールを選択し、削除したいタイルを選択
5. Inspector ビューの Delete Selection をクリック
6. Tile Palette ビューに戻って Ctrl+S
7. `/Assets/Objects/Tilemap/Sprites`, `/Assets/Objects/Tilemap/Tiles` に残っている削除対象ファイルを削除

## 登録済みの Tile を差し替える

上の説明に沿って、削除してから新規登録

## 登録済みの Tile をゲームシーンに配置する
### Tilemap の概要

- Tilemap はゲームシーンにつきひとつ存在するオブジェクトではなく、「ゲームシーンにある tile で構成されるオブジェクトのうち、ひとつのオブジェクトとみなしたいもの」につきひとつ存在するオブジェクト
  - ひとつのゲームシーンにひとつ以上存在するのが普通
  - 具体例:「当たり判定がある連続した床全体」に対してひとつの Tilemap が対応する
- Hierarchy ビュー上で Tilemap は Grid の直下に配置する
  - ひとつのゲームシーンには原則としてひとつのみの Grid があり、ひとつの Grid はいくつの Tilemap を持ってもいい
- Tilemap を作成するには「＋」ボタンで 2D > Tilemap > Rectangular から Tilemap をクリックする
  - Hierarchy ビューで何も選択せずに上記を実行すれば Grid も同時に自動生成されるはず
  - Grid が既に存在するならばそれを選択してから上記を実行すれば、既存 Grid の下に Tilemap が配置される

### 手順

1. まず概要で説明した手順で Tilemap を作成し、適切な名前に Rename する
2.  Hierarchy ビュー上で今作成した Tilemap を選択すると Open Tile Palette ボタンが出現するのでクリック
3. Palette のブラシツールを使って登録済みの Tile を配置する
4. ここまででひとまず終わり。もしオブジェクトに衝突判定が必要ならば次に進む
5. Hierarchy ビュー上で Tilemap を選択し、Inspector ビューから Add Component をクリック。以下のコンポーネントを配置する: `TilemapColider2D`, `CompositeColider2D` (と、`CompositeColider2D` 追加時に自動追加される `Rigidbody2D`)
6. TilemapColider2D の Used By Composite にチェックを入れる。これで当たり判定が個別の Tile ごとではなく、全体に対して計算されるようになる。簡単に言えばパフォーマンスがよくなる。
7. Rigidbody2D の BodyType を Static にする。これで当たり判定を保ちつつ、絶対座標が固定される。つまり重力に引かれて落ちない。

