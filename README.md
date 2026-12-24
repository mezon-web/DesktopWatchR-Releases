# DesktopWatchR　<sub><sup>[👏 Web拍手を送る](https://script.google.com/macros/s/AKfycbwu87NOfI1D063CgzvcfWmPQ9T2pOKdOXh_JVX5nop_zGRQxTA-IVnkT5i3uCxl1rCQSg/exec?app=RGVza3RvcFdhdGNoUg)</sup></sub>

Windowsのデスクトップに好きな3D時計をひとつ置けます。動く歯車を眺められる機械式時計、数字がめくれる反転式時計、惑星の位置で時刻を示す天文時計など、20テーマ・全300台から選べます。時計はほかのウィンドウの手前に表示され、Windowsのローカル時刻に合わせて動きます。

**[本体をダウンロード](https://github.com/mezon-web/DesktopWatchR-Releases/releases/download/v2.0.1/DesktopWatchR-v2.0.1-Windows-x64.zip)**　｜　v2.0.1・Windows x64・ZIP・約59.0 MB

<sup>[全300台の一覧](images/Collection-300.png)　｜　[更新内容](https://github.com/mezon-web/DesktopWatchR-Releases/releases/tag/v2.0.1)　｜　[変更履歴](CHANGELOG.md)　｜　[リリース一覧](https://github.com/mezon-web/DesktopWatchR-Releases/releases)　｜　[SHA-256](https://github.com/mezon-web/DesktopWatchR-Releases/releases/download/v2.0.1/SHA256SUMS.txt)</sup>

![Vesper と6台の時計](images/DesktopWatchR-v2.png)

## 起動と更新

ZIPを展開し、`DesktopWatchR-v2.0.1-Windows-x64` フォルダー内の `DesktopWatchR.exe` を起動してください。初回は画面右上に「Vesper」が現れます。Windows x64 と Direct3D 11 に対応しています。時計のモデルと素材はEXEに内蔵しており、オフラインで使えます。

v2.0.1から、時計の選択・配置・大きさ・角度などの設定を起動用EXEの隣の`UserData\settings.json`に保存します。

- **v2.0.0以前からの更新**　旧保存先のデータはそのまま残ります。自動移行は行わず、初期状態で起動します。
- **v2.0.1から次の版への更新**　通知領域から時計を終了し、`UserData` をフォルダーごと新しいEXEの隣にコピーしてください。

## 時計を選ぶ

時計を右クリックし、「時計を選ぶ」を開きます。右上の一覧でテーマの先頭に移動し、使いたい時計をクリックしてください。キーボードでは F6 でテーマ一覧を開き、矢印キーで選んで Enter で適用します。Esc で時計の一覧を閉じます。

**[全300台を一覧で見る](images/Collection-300.png)** · [20テーマの代表作を見る](images/Ateliers-20.png)

テーマを選ぶと各時計の拡大図と読み方が開きます。

| テーマ 01〜10 | テーマ 11〜20 |
|---|---|
| [01　超高級機械式（14台）](images/Theme-01.png) | [11　海洋・深海（16台）](images/Theme-11.png) |
| [02　宝飾時計（14台）](images/Theme-02.png) | [12　自然・生き物（15台）](images/Theme-12.png) |
| [03　アンティーク（16台）](images/Theme-03.png) | [13　自動車（15台）](images/Theme-13.png) |
| [04　高級腕時計（13台）](images/Theme-04.png) | [14　航空・鉄道（16台）](images/Theme-14.png) |
| [05　日本伝統工芸（15台）](images/Theme-05.png) | [15　精密産業機械（15台）](images/Theme-15.png) |
| [06　木工芸（16台）](images/Theme-06.png) | [16　音楽・光学機器（15台）](images/Theme-16.png) |
| [07　ガラス工芸（15台）](images/Theme-07.png) | [17　SF・メカ（15台）](images/Theme-17.png) |
| [08　石材・陶芸（16台）](images/Theme-08.png) | [18　レトロ未来（16台）](images/Theme-18.png) |
| [09　世界の建築（16台）](images/Theme-09.png) | [19　近未来デジタル（14台）](images/Theme-19.png) |
| [10　天文・宇宙（14台）](images/Theme-10.png) | [20　キネティックアート（14台）](images/Theme-20.png) |

## 時計の読み方

選択画面でタイルにポインターを重ねると、読み方が表示されます。

| 時計 | 時刻の読み方 |
|---|---|
| Vesper | 青い短針で時、長針で分、細い赤針で秒を読みます。6時の位置にある輪はてんぷです。 |
| Pleats | 扇を広げた文字盤の内側が時、外側が分です。2本の針がそれぞれの目盛りの終端まで進み、始点に戻ります。 |
| Apiary | 蜂の巣を左から「時の十・一の位、分の十・一の位」と読みます。各列で、光った段の数字を足すとその桁の値になります。足元にも時刻を数字で表示します。 |
| Cassette | 左のリールに時針、右のリールに分針があります。 |

## デスクトップでの操作

| やりたいこと | 操作 |
|---|---|
| 移動・回転 | 時計本体を左ドラッグで移動、右ドラッグで回転します。初期設定ではShiftキーを使わずに操作できます。 |
| 時計越しに作業する | 「Shiftキー押下時のみ操作有効」をオンにします。通常は時計をクリックやスクロールが通り抜け、Shiftを押す間だけ時計本体を操作できます。 |
| 大きさを変える | 時計本体の上で **Ctrl＋ホイール** を回すと、時計ごとにサイズを保存します。Shift必須の設定では **Ctrl＋Shift＋ホイール** です。「配置・サイズ・角度を調整」の中では、ホイールで拡縮、Enterで確定、Escで取り消しができます。 |
| 配置をリセット | 時計本体か通知領域のメニューで「配置をリセット」を選ぶと、メイン画面右上に戻り、選択中の時計が320 DIPと初期角度に戻ります。配置調整中はEnterで確定、Escで取り消せます。 |
| ゆっくり揺らす | 「時計をゆっくり揺らす」をオンにします。設定した角度を中心に、左右と上下にゆっくり向きが変わります。 |
| 一時的に隠す・終了する | 「非表示にする」で表示と描画を休止します。通知領域から「表示する」で再表示、「終了」で常駐を終了します。 |

通常表示でホイールを使うには、Windowsの「ホバーしたときに非アクティブ ウィンドウをスクロールする」を有効にしてください。

置き場所は全時計共通で、大きさと角度は時計ごとに保存されます。次の起動時には、選んだ時計と前回の配置が復元されます。

書き込み可能なフォルダーに展開してください。

## ヘルプとアプリ情報

時計本体を右クリックして「ヘルプ」を選ぶと、移動・回転・拡縮などの操作を一覧で確認できます。表が収まらない場合はホイールや上下キーでスクロールできます。「このアプリについて」ではバージョンとクレジットを確認できます。

時計を非表示にしているときも、通知領域の時計アイコンから両画面を開けます。「閉じる」または Esc で閉じます。

## クレジット

開発・発行　Mezon-R　｜　© 2026 Mezon-R

---

**[Mezon-R 総合カタログ](https://github.com/mezon-web)**　ほかのゲームやWindowsアプリを画像付きで紹介しています。
