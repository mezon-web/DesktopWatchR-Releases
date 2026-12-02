# 変更履歴

## v1.0.4

- 右クリックと通知領域のメニューで、時計一覧の項目名を「時計を選ぶ」、Shift設定の項目名を「Shftキー押下時のみ操作有効」に変更しました。

[v1.0.4 の配布ページ](https://github.com/mezon-web/DesktopWatchR-Releases/releases/tag/v1.0.4)

## v1.0.3

- 発光管時計 Nixie の数字をガラス管の奥行きの中央に移動し、下の端子も同じ位置に揃えました。

[v1.0.3 の配布ページ](https://github.com/mezon-web/DesktopWatchR-Releases/releases/tag/v1.0.3)

## v1.0.2

- 通常表示で、時計本体の上でCtrl＋ホイールを回すと拡縮できます。変更したサイズは時計ごとに保存します。Shift必須の設定ではCtrl＋Shift＋ホイールです。

[v1.0.2 の配布ページ](https://github.com/mezon-web/DesktopWatchR-Releases/releases/tag/v1.0.2)

## v1.0.1

- 配布ZIPを展開すると、版番号付きのフォルダーに起動ファイルと説明書がまとまります。
- 分単位で時刻が変わる12台は、静止中の再描画を休みます。Folioはカードのめくれと着地を描いてから、次の分を待つようになりました。
- 70台のモデルと質感、通常30 fps・操作中60 fpsの目標、輪郭のアンチエイリアスを保ち、描画結果をGPUから受け取る際のCPUの待ち方とドラッグ中の処理を改善しました。

[v1.0.1 の配布ページ](https://github.com/mezon-web/DesktopWatchR-Releases/releases/tag/v1.0.1)

## v1.0.0

Windows x64向けの初公開版です。

- 機械式・振り子・リング・デジタルなど70種類の3D時計を収録しました。車輪、二重らせん、算盤、風車といった題材の30種類も選べます。
- 実描画のサムネイル一覧から時計を切り替えられます。初回はスケルトン機械式「Aurel」を表示します。
- 時計本体のドラッグで移動・回転、配置調整中のホイールで拡縮できます。Shiftを押したときだけ直接操作する設定に切り替えると、時計越しに背後のアプリを操作できます。
- 時計を穏やかに揺らす表示を用意しました。位置は全時計で共有し、角度と大きさは時計ごとに保存します。
- 描画・モデル・素材を含むネイティブC++アプリをZIPで配布します。別途の.NETランタイムは不要です。

[v1.0.0 の配布ページ](https://github.com/mezon-web/DesktopWatchR-Releases/releases/tag/v1.0.0)
