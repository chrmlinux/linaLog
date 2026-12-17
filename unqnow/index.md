---
image: https://chrmlinux.github.io/linaLog/unqnow/img0.jpg
---

# UNQNOW
## 副題：ATフィールドも打ち破る UNQNOW

2026年12月17日
<p class="article-tags">タグ: <a href="..?tag=ESP-NOW">ESP-NOW</a> <a href="..?tag=Arduino">Arduino</a> <a href="..?tag=RPINOW">RPINOW</a></p>

![img0](img0.jpg)

図：Raspberry Pi・Arduino UNO Q・ESP32がESP-NOWで相互に行き来する。MAGI風。

また捻り出しました、RPINOW（Raspberry Pi Zero W 内蔵 Wi-Fi だけで ESP-NOW）の次の形です。今度は Arduino UNO Q です。UNO Q の内蔵 Wi-Fi だけで ESP-NOW 双方向、AP ではない、ドングルなし、ESP32 ブリッジなし、しかも SSH で入ったまま送れます。UNQNOW と名付けました。

Raspberry Pi、UNO Q、ESP32。この3台がESP-NOWで相互に行き来できます。こ・・・これはエヴァンゲリオンのマギ！

送信は cfg80211、受信は mac80211 の分類ゲートで止まっていました。ホスト側カーネルの分類判定2箇所を開けるgateで双方向が成立しました。無線ファームウェアは純正のままです。

STM32 側からは直接使えません。無線は Linux 側に付いているからです。がんばれば、STM32 から Linux 側へ橋渡しして送らせる形なら使えます。あなたなら出来るっ！

GitHub: [https://github.com/chrmlinux/UNQNOW](https://github.com/chrmlinux/UNQNOW)

姉妹プロジェクト RPINOW: [https://github.com/chrmlinux/RPINOW](https://github.com/chrmlinux/RPINOW)

動画: [https://x.com/chrmlinux03/status/2133415197738144150](https://x.com/chrmlinux03/status/2133415197738144150)

<div class="like-wrap"><div data-lyket-type="like" data-lyket-template="twitter" data-lyket-namespace="linalog" data-lyket-color-icon="#b5e853" data-lyket-color-primary="#b5e853" data-lyket-color-text="#eaeaea" data-lyket-color-secondary="#2b2b2b" data-lyket-id="unqnow"></div></div>
