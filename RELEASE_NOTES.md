# DesktopWatchR v2.0.3

時計の一覧が素早く開くようになりました。配置の調整中に時計を切り替えるときは、変更を保存するかどうかを選べます。

**[本体をダウンロード](https://github.com/mezon-web/DesktopWatchR-Releases/releases/download/v2.0.3/DesktopWatchR-v2.0.3-Windows-x64.zip)**　｜　v2.0.3・Windows x64・ZIP・約59.0 MB

[全300台の一覧](https://github.com/mezon-web/DesktopWatchR-Releases/blob/v2.0.3/images/Collection-300.png)　｜　[製品紹介](https://github.com/mezon-web/DesktopWatchR-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/DesktopWatchR-Releases/releases/download/v2.0.3/SHA256SUMS.txt)

## 変更内容

- 「時計を選ぶ」を開くまでの待ち時間を短くしました。画面を最小まで縮めても、時計の名前と説明が1段分表示されます。
- F6でテーマを選んでいる途中にEscを押すと、右上のテーマ表示も元に戻ります。テーマ確定の直後にもう一度Enterを押すと、移動先の時計を選べます。
- 配置調整中に別の時計を選ぶときや非表示にするときは、変更の確定・取り消し・調整の続行を選べます。
- 調整中にドラッグしながら拡縮しても、ボタンを離したときに位置や角度がずれないようにしました。手を止めている間の処理も減らしました。
- ケーブルカーの時計「Incline」を傾けたとき、終点付近の車両が上端で切れる問題を修正しました。
- サイズや上下角が範囲外でも、保存前に元の設定ファイルを退避します。位置の片方だけが不正な場合は、もう片方の座標を引き継ぎます。

## 起動と更新

Windows x64 と Direct3D 11 に対応しています。`DesktopWatchR-v2.0.3-Windows-x64.zip` を書き込み可能な新しいフォルダーにすべて展開し、`DesktopWatchR.exe` を起動してください。初回は画面右上に「Vesper」が現れます。

- **v2.0.1以降からの更新**　通知領域から時計を終了し、旧版の `UserData` をフォルダーごと新しいEXEの隣にコピーしてから起動してください。
- **v2.0.0以前からの更新**　旧保存先のデータはそのまま残ります。自動移行は行わず、初期状態で起動します。

設定ファイルを開けない場合は、元の設定を守るため、その起動中は変更を保存しません。ほかのアプリでファイルを使用していないか確認し、時計を再起動してください。サイズや上下角が範囲外など、設定に不正な値がある場合は読み取れる値を引き継ぎ、次の保存時に元のファイルを `UserData` 内の `settings.json.bak` などに退避します。

## ファイルの確認

配布ZIPのSHA-256は `1488336e3d813e265c073a3add2382f5c160f96f3475053ac764d51cf83506b0` です。

---

開発・発行　Mezon-R　｜　Created by Mezon-R　｜　© 2026 Mezon-R
