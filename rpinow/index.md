---
image: https://chrmlinux.github.io/linaLog/rpinow/images/ESP32.png
---

# ESPNOW? そこRPINOWでしょ

2026年12月12日 14:07
<p class="article-tags">タグ: <a href="..?tag=ESPNOW">ESPNOW</a> <a href="..?tag=ESP32">ESP32</a> <a href="..?tag=RaspberryPi">RaspberryPi</a> <a href="..?tag=RPINOW">RPINOW</a></p>

<p><img src="images/ESP32.png" alt="RPINOW: Raspberry Pi Zero W と ESP32 ノード"></p>

ESP-NOW は Espressif のチップ同士のもの、という思い込みがありました。しかし ESP-NOW の実体は 802.11 のベンダー固有アクションフレーム（カテゴリ 127、OUI 18:FE:34）です。形式を合わせれば、アクションフレームを送れる無線機なら相手を選ばないはずです。

「誰も出来ない事に挑戦！やりましょう by 孫社長」ということで、Raspberry Pi Zero W の内蔵チップ（BCM43438）だけで ESP-NOW 双方向を目指しました。外付けドングルや ESP32 ブリッジは「それは RPINOW ではない」として最初から除外しました。

発端は5年前です。M5StickC 2台で録音音声を250バイトずつ ESP-NOW ブロードキャストする M5WalkyTalky を作っていました。ずっと同じ事をやっています。ロマンですから。

## 純正ファームウェアのまま

無線ファームウェアは純正のまま、ドライバの通常動作である Wi-Fi Direct（P2P）のアクションフレーム経路を使います。送信経路は純正ドライバ内に一通りあり、壁はホスト側の分類ゲート2箇所だけでした。

モデムの FW は当然絶対に変えません。完成品のバイナリを同梱するのは個人的なポリシーによりご法度で、apt 等で取得させて各自の Pi 上でバイナリを生成することはソースがあるから許可、配布はソース（gate.patch）と生成スクリプト（buildGate.sh）のみです。

## 白ヤギさん問題

送信は成立しましたが、受信は不成立でした。純正ファームウェアはブロードキャストのベンダーアクションフレームをホストへ報告しないのです。白ヤギさんが手紙を食べてしまうのです。

そこでいろいろ考え抜いて、各ノードが自分の MAC を名乗り、送る側がピアへユニキャストで送る形を考案しました。フレームのヘッダにある送信元 MAC アドレスをそのまま使います。名簿を別に配らなくても、hello のヘッダが名乗りです。

結果は成立。Pi Zero W / M5AtomS3 / M5NanoC6 の3台で、ESP 同士はブロードキャスト、ESP から Pi はユニキャスト、Pi から全員はブロードキャストで、全方向の送受信が成立しました。ESP-NOW v2（最大1470バイト）も実機確認済みです。

## AP モードは RPINOW ではない

他者さまが AI を駆使して鬼の首を取ったように同様のシステムを構築したという噂がありますが、それは AP モードであり、P2P デバイス方式ではありませんので RPINOW とは呼べません。

コードは「手をつかって自分の頭で考えてっ」書いた方が良いです。

## 公開しました

- [GitHub: chrmlinux/RPINOW](https://github.com/chrmlinux/RPINOW)
- Arduino Library Manager: RPINOW
- [Hackaday: RPINOW](https://hackaday.io/project/207713-rpinow-esp-now-on-a-raspberry-pi-zero-ws-onboard)

公開するにあたり、使われる皆様に大変申し訳ないのですが、"人柱"となり RPINOW を検証頂きたいです。Pi 3／4／5 は実機未確認です。

<div class="like-wrap"><div data-lyket-type="like" data-lyket-template="twitter" data-lyket-namespace="linalog" data-lyket-color-icon="#b5e853" data-lyket-color-primary="#b5e853" data-lyket-color-text="#eaeaea" data-lyket-color-secondary="#2b2b2b" data-lyket-id="rpinow"></div></div>
