---
image: https://chrmlinux.github.io/linaLog/cydMirror/images/cover.jpg
---

# iPhoneの画面をCYDに出す自己犠牲VNC

2026年12月13日 07:55

<p class="article-tags">タグ: <a href="../?tag=ESP32">ESP32</a> <a href="../?tag=CYD">CYD</a> <a href="../?tag=iPhone">iPhone</a> <a href="../?tag=cydMirror">cydMirror</a></p>

![cydMirror](images/cover.jpg)

iPhoneの画面をCYDに出したくなったんだけどAirPlayはH.264でCYDにデコーダなんか無いしRaspberry Piに受けさせて中継する手もあるけどそれじゃCYDを使う意味が無い3980円の背面画面を買えば良いという悲しい現実が残るだけなのでiPhone自身に自己犠牲してもらう事にしたショートカットでスクリーンショットを撮って幅240に縮めてJPEGに変換してCYDが立てたWi-FiアクセスポイントcydMirrorへHTTP POSTするのを繰り返すだけCYD側はLovyanGFXのdrawJpgで縦向き240x320に幅を合わせて上下中央で切り取って表示する待ち画面にはWi-Fi参加用のQRコードが出るのでiPhoneのカメラで読めば参加できるフレームレートは0.2fps紙芝居であるでも出る出る事が大事なのだ

ショートカットは全部「繰り返す」の中に入れてスクリーンショットを撮る→イメージのサイズを変更（幅240）→イメージを変換（JPEG）→URLの内容を取得（POST http://192.168.4.1/frame、ヘッダContent-Typeにimage/jpeg、本文はファイルで「変換済みの画像」）→待機1秒、で繰り返す本文のファイル欄を長押しして「変数を選択」から「変換済みの画像」を選ぶのが要点でここが「サイズ変更済みの画像」のままだとJPEG変換が効かずPNGのまま届いて表示されないヘッダをimage/jpegにしても本文の形式は変わらないので注意

ソースはcydMirror.inoでショートカットの内容もコメントに入れてある

<div class="lyket" data-lyket-type="like" data-lyket-id="cydMirror" data-lyket-namespace="linalog" data-lyket-color-primary="#b5e853" data-lyket-color-secondary="#eaeaea" data-lyket-color-text="#2b2b2b" data-lyket-template="twitter"></div>
