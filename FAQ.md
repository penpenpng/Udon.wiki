## コンソールに `Github.Unity.Window.Update()` という文字列とともに無限にエラーが出力される

[既知のバグ](https://github.com/github-for-unity/Unity/issues/1068)です。Github ビューを閉じて開き直すと直ります。


## GameObject に Script をアタッチしようとすると `The script don't inherit a native class ~` とか言われて失敗する

以下を満たすことを確認してください:

- Script のファイル名と Script に含まれるクラス名が一致している
- 対象のクラスが `MonoBehaviour` を継承している