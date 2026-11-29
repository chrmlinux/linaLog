---
image: https://chrmlinux.github.io/linaLog/arduino-setup1loop1/images/img01.jpg
---

# RP2040のsetup1/loop1が素敵なので Arduino でも使えるように実装してみたよっ

2022年6月23日 15:41
<p class="article-tags">タグ: <a href="..?tag=Arduino">Arduino</a> <a href="..?tag=Arduino_IDE">Arduino_IDE</a> <a href="..?tag=Library">Library</a> <a href="..?tag=%E7%96%91%E4%BC%BC%E3%83%9E%E3%83%AB%E3%83%81%E3%82%BF%E3%82%B9%E3%82%AF">疑似マルチタスク</a></p>

![](images/img01.jpg)

# はじめに

こんにちわ リナちゃん@chrmlinux03 です
前回投稿させて頂いた
[RP2040のsetup1/loop1が素敵なので M5Stack/ESP32 にも実装してみたよっ](../m5stack-setup1loop1/) 
が好評だったので
古き良き友人Arduinoにも同じライブラリで使えるように実装したよ

# 変更点
シングルコアなので今回はMsTimer2割り込みを使って動くようにしてみた
<u>MsTimer2(ミリ秒単位で指定するタイマ)</u>

# 前提条件
coreが1個しかない
あまり初心者の方々の手を煩わせたくない
前回と大体同じような仕様で


# 完成形

```c++:tinyCore4Arduino.ino
#include <tinyCore.hpp>

static tinyCore tc;

uint32_t delayMsec = 10;

void setup(void) {
  Serial.begin( 115200 ); while(!Serial);  
  tc.begin(delayMsec);
  // cpu1 で実行したい初期化を記述
}

void loop(void) {
  // cpu1 で実行したい内容を記述
  delay(delayMsec);
}

void setupN(void) {
  // cpu0 で実行したい初期化を記述
}

void loopN(void) {
  // cpu0 で実行したい内容を記述
}
```
<u>**導入方法**
<a href="https://github.com/chrmlinux/tinyCore">github tinyCore</a>
もしくは ライブラリーマネージャーから 'tinyCore' で検索</u>

# 動作例
![tinyCore4Arduino](images/img02.jpg)


# Arduino leonard(ATMEGA32U4)では動くの？
動きましたぁ

<blockquote class="twitter-tweet" data-theme="dark"><a href="https://twitter.com/chrmlinux03/status/1540130457383477249"></a></blockquote>
<script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>

# 最後に
Arduino IDE を使い Arduinoで開発されている方々
さらに上のスーパLチカを目指して
是非こちらをお使いくださいませっ
よろしくお願い申し上げます

<div class="like-wrap"><div data-lyket-type="like" data-lyket-template="twitter" data-lyket-namespace="linalog" data-lyket-color-icon="#b5e853" data-lyket-color-primary="#b5e853" data-lyket-color-text="#eaeaea" data-lyket-color-secondary="#2b2b2b" data-lyket-id="arduino-setup1loop1"></div></div>
