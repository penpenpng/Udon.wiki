# 環境構築
## Unity を導入する
1. [ここ](https://unity3d.com/jp/get-unity/download)から Unity Hub をダウンロードしてインストール
2. Unity Hub を起動し諸設定を済ませる
3. 画面左側のタブから「インストール」を選択し、画面右側の青いボタン「インストール」をクリック
4. 「Unity 2020.3.6f1 (LTS)」をダウンロード

## Git を導入する
1. [ここ](https://gitforwindows.org/) から git をダウンロードしてインストール
2. 色々聞かれるが 「git from the command line and also from 3rd-party software」「checkout windows-style, commit unix-style line endings」「use windows' default console window」が選べていれば後は何でもいいです
3. コマンドプロンプトを開いて `git config --global user.name "ここに任意のハンドルネーム"`
4. `git config --global user.email "ここに任意のメールアドレス"`

## Github に登録する
1. [ここ](https://github.com/) からサインアップ
2. 作ったらアカウント名を penpenpng に教えて下さい

# 開発の手順
## プロジェクトをローカルに持ってくる

1. コマンドプロンプトを開いて Desktop 等のわかりやすいフォルダまで移動
2. `git clone https://github.com/penpenpng/Udon.git` を実行し github の ID とパスワードを入力
3. フォルダと中身のファイルが色々降ってくるはず
4. Unity Hub を起動
5. 「リストに追加」をクリックして、さっき降ってきたフォルダを選択
6. Unity バージョンが「2020.3.6f1」になっていることを確認し、プロジェクトをクリックして Unity を起動

## Github for Unity で Github にログインする (初回のみ)

1. Unity の github ビュー (なければ上のメニューバーから Window > GitHub で出ます) を開いて右上の sign in をクリック
2. ID とパスワードを入力してログイン

## 開発ブランチを作る

main ブランチから分岐した自分の作業用のブランチを作ります

1. Unity の github ビューから「Branches」タブを選択
2. 「Local branches」の下にある「main」をダブルクリックし、「Switch」をクリック
3. 「Pull」をクリックして main ブランチを最新の状態にする
4. 「Local branches」の下にある「main」をクリックし、「New Branch」をクリック
5. 自分のものだとわかるプロジェクトで一意な名前を **半角英数で** 入力し、「Create」をクリック
6. 「Local branches」の下にブランチが増えているはずなのでそれをダブルクリックし、「Switch」をクリック

## 開発する

1. https://github.com/penpenpng/Udon/issues に TODO が並んでいるのでひとつ選んでクリック
2. 右の「Assignees」の下の「assign yourself」をクリック (複数人で重複して仕事しないようにするためのマークです)
3. Unity で開発！

## 開発内容を共有する

1. 区切りのいいところまで開発したら github ビューから「Changes」タブを選択
2. 「All」をクリックし、下の「Commit Summary」に開発内容の説明を一言程度で簡単に書く (「Commit description」は空欄でいい)
3. 右下の「Commit to ...」をクリック
4. 「Push」をクリック
5. https://github.com/penpenpng/Udon/pulls に移動し、New pull request をクリック
6. 自分の開発内容の説明を数行で簡単に書く。対応する issue がある場合、**説明書きの最初の行は `reslove #n` にする** こと。`n` は issue の番号。 
7. 以上まで終わったら プルリク作ったよ～ って人々に伝える
8. プルリクがマージされるとあなたの開発内容が main ブランチに反映されます

ここまで終わったら「開発ブランチを作る」に戻る
