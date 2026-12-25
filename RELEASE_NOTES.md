# DesktopWatchR v2.0.2

メニューを開いているときも時計が進むようになりました。設定の保護、拡縮の操作、小さな数字の見やすさも改善しました。

**[本体をダウンロード](https://github.com/mezon-web/DesktopWatchR-Releases/releases/download/v2.0.2/DesktopWatchR-v2.0.2-Windows-x64.zip)**　｜　v2.0.2・Windows x64・ZIP・約59.0 MB

[全300台の一覧](https://github.com/mezon-web/DesktopWatchR-Releases/blob/v2.0.2/images/Collection-300.png)　｜　[製品紹介](https://github.com/mezon-web/DesktopWatchR-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/DesktopWatchR-Releases/releases/download/v2.0.2/SHA256SUMS.txt)

## 変更内容

- 右クリックや通知領域のメニューを開いている間も、時計が現在時刻を示すようにしました。
- 細かく回せるホイールでも、同じ量を回すと同じ大きさに拡縮できるようにしました。
- F6で開いたテーマ一覧をEscで取り消すと、元のタイルに戻ります。もう一度Escを押すと選択画面を閉じます。
- 配置を調整中に終了すると、確定前の位置・大きさ・角度を取り消します。
- 設定を読み込めなかったときに、初期値で上書きしてしまう問題を修正しました。
- Tangram、Sugarball、Afterglowなど10台で、小さく表示したときの数字を大きくしました。
- Shiftを押したときだけ操作する設定で、時計が静止している間のキー確認を減らしました。

## 起動と更新

Windows x64 と Direct3D 11 に対応しています。`DesktopWatchR-v2.0.2-Windows-x64.zip` を書き込み可能な新しいフォルダーにすべて展開し、`DesktopWatchR.exe` を起動してください。初回は画面右上に「Vesper」が現れます。

- **v2.0.1以降からの更新**　通知領域から時計を終了し、旧版の `UserData` をフォルダーごと新しいEXEの隣にコピーしてから起動してください。
- **v2.0.0以前からの更新**　旧保存先のデータはそのまま残ります。自動移行は行わず、初期状態で起動します。

設定ファイルを開けない場合は、元の設定を守るため、その起動中は変更を保存しません。ほかのアプリでファイルを使用していないか確認し、時計を再起動してください。不正な設定値があった場合は読み取れる値を引き継ぎ、次の保存時に元のファイルを `UserData` 内の `settings.json.bak` などに退避します。

## ファイルの確認

配布ZIPのSHA-256は `ff155a3fd0426bfce5a4819b35769b9ef002db47bae56941741a92c2745f64fa` です。

---

開発・発行　Mezon-R　｜　Created by Mezon-R　｜　© 2026 Mezon-R
