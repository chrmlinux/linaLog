---
image: https://chrmlinux.github.io/linaLog/cydMirror/images/img01.jpg
---

# iPhoneの画面をCYDに出す自己犠牲VNC

2026年12月13日 07:55

<p class="article-tags">タグ: <a href="../?tag=ESP32">ESP32</a> <a href="../?tag=CYD">CYD</a> <a href="../?tag=iPhone">iPhone</a> <a href="../?tag=cydMirror">cydMirror</a></p>

![cydMirror](images/img01.jpg)

iPhoneの画面をCYDに出したくなったんだけどAirPlayはH.264でCYDにデコーダなんか無いしRaspberry Piに受けさせて中継する手もあるけどそれじゃCYDを使う意味が無い3980円の背面画面を買えば良いという悲しい現実が残るだけなのでiPhone自身に自己犠牲してもらう事にしたショートカットでスクリーンショットを撮って幅240に縮めてJPEGに変換してCYDが立てたWi-FiアクセスポイントcydMirrorへHTTP POSTするのを繰り返すだけCYD側はLovyanGFXのdrawJpgで縦向き240x320に幅を合わせて上下中央で切り取って表示する待ち画面にはWi-Fi参加用のQRコードが出るのでiPhoneのカメラで読めば参加できるフレームレートは0.2fps紙芝居であるでも出る出る事が大事なのだ

ショートカットは全部「繰り返す」の中に入れてスクリーンショットを撮る→イメージのサイズを変更（幅240）→イメージを変換（JPEG）→URLの内容を取得（POST http://192.168.4.1/frame、ヘッダContent-Typeにimage/jpeg、本文はファイルで「変換済みの画像」）→待機1秒、で繰り返す本文のファイル欄を長押しして「変数を選択」から「変換済みの画像」を選ぶのが要点でここが「サイズ変更済みの画像」のままだとJPEG変換が効かずPNGのまま届いて表示されないヘッダをimage/jpegにしても本文の形式は変わらないので注意

ソースはcydMirror.inoでショートカットの内容もコメントに入れてある


```cpp
// cydMirror.ino
// iPhone のスクリーンショットを HTTP POST で受けて CYD に表示する実験用スケッチ。
// CYD 自身が Wi-Fi AP「cydMirror」になり、iPhone がそこへ参加して
// http://192.168.4.1/frame へ画像を POST する。自宅の SSID / パスワードは不要。
// iPhone 側ショートカット（全部「繰り返す」の中に入れる）:
//   1. 繰り返す（例：1000回）
//   2. スクリーンショットを撮る
//   3. イメージのサイズを変更（幅 240、高さは自動）
//   4. イメージを変換（JPEG）
//   5. URLの内容を取得
//        URL：http://192.168.4.1/frame
//        方法：POST
//        ヘッダ：Content-Type に image/jpeg
//        リクエスト本文：ファイル、ファイルは「変換済みの画像」
//        （ファイル欄を長押し→「変数を選択」→「変換済みの画像」。
//          「サイズ変更済みの画像」のままだと PNG のまま届く）
//   6. 待機（1秒）
//   7. 繰り返しの終了
// 実行前に、待ち画面の QR コードを iPhone のカメラで読んで
// cydMirror に参加しておくこと。
// ショートカットの「フォーム」形式（multipart）で包まれていても、
// 本文の中から画像の先頭を探して取り出す。

#define LGFX_USE_V1
#include <LovyanGFX.hpp>
#include <WiFi.h>
#include <esp_heap_caps.h>

// ---- CYD (ESP32-2432S028R) 表示設定 ----
class lgfxCyd : public lgfx::LGFX_Device {
  lgfx::Panel_ILI9341 panel_;
  lgfx::Bus_SPI bus_;
  lgfx::Light_PWM light_;
public:
  lgfxCyd(void) {
    {
      auto cfg = bus_.config();
      cfg.spi_host = SPI3_HOST;          // 旧 VSPI。現行コアではこの名前
      cfg.spi_mode = 0;
      cfg.freq_write = 40000000;
      cfg.freq_read = 16000000;
      cfg.spi_3wire = true;
      cfg.use_lock = true;
      cfg.dma_channel = SPI_DMA_CH_AUTO;
      cfg.pin_sclk = 14;
      cfg.pin_mosi = 13;
      cfg.pin_miso = 12;
      cfg.pin_dc = 2;
      bus_.config(cfg);
      panel_.setBus(&bus_);
    }
    {
      auto cfg = panel_.config();
      cfg.pin_cs = 15;
      cfg.pin_rst = -1;
      cfg.pin_busy = -1;
      cfg.panel_width = 240;
      cfg.panel_height = 320;
      cfg.offset_x = 0;
      cfg.offset_y = 0;
      cfg.offset_rotation = 0;
      cfg.dummy_read_pixel = 8;
      cfg.dummy_read_bits = 1;
      cfg.readable = true;
      cfg.invert = false;
      cfg.rgb_order = false;
      cfg.dlen_16bit = false;
      cfg.bus_shared = false;
      panel_.config(cfg);
    }
    {
      auto cfg = light_.config();
      cfg.pin_bl = 21;
      cfg.invert = false;
      cfg.freq = 44100;
      cfg.pwm_channel = 7;
      light_.config(cfg);
      panel_.setLight(&light_);
    }
    setPanel(&panel_);
  }
};

static lgfxCyd lcd;
static WiFiServer server(80);

static const char *apSsid = "cydMirror";
// パスワード無し（実験用）。必要ならここに8文字以上を設定する。
static const char *apPass = "";

static uint8_t *frameBuf = nullptr;
static size_t frameBufSize = 0;
static uint32_t frameCount = 0;
static uint32_t lastFrameMs = 0;

// JPEG の SOF マーカーから幅・高さを読む。読めなければ false。
static bool jpegSize(const uint8_t *d, size_t len, int *w, int *h) {
  if (len < 4 || d[0] != 0xFF || d[1] != 0xD8) return false;
  size_t i = 2;
  while (i + 4 <= len) {
    if (d[i] != 0xFF) return false;
    uint8_t marker = d[i + 1];
    if (marker == 0xC0 || marker == 0xC1 || marker == 0xC2) {
      if (i + 9 > len) return false;
      *h = (d[i + 5] << 8) | d[i + 6];
      *w = (d[i + 7] << 8) | d[i + 8];
      return (*w > 0 && *h > 0);
    }
    size_t segLen = (d[i + 2] << 8) | d[i + 3];
    if (segLen < 2) return false;
    i += 2 + segLen;
  }
  return false;
}

// PNG の IHDR から幅・高さを読む。読めなければ false。
static bool pngSize(const uint8_t *d, size_t len, int *w, int *h) {
  static const uint8_t sig[8] = {0x89, 'P', 'N', 'G', 0x0D, 0x0A, 0x1A, 0x0A};
  if (len < 24) return false;
  for (int i = 0; i < 8; i++) if (d[i] != sig[i]) return false;
  if (d[12] != 'I' || d[13] != 'H' || d[14] != 'D' || d[15] != 'R') return false;
  *w = (d[16] << 24) | (d[17] << 16) | (d[18] << 8) | d[19];
  *h = (d[20] << 24) | (d[21] << 16) | (d[22] << 8) | d[23];
  return (*w > 0 && *h > 0);
}

// 本文の中から JPEG / PNG の先頭を探す（multipart の包みを剥がすため）。
// 見つかれば開始位置を返し、isPng に形式を入れる。無ければ -1。
static long findImage(const uint8_t *d, size_t len, bool *isPng) {
  static const uint8_t pngSig[8] = {0x89, 'P', 'N', 'G', 0x0D, 0x0A, 0x1A, 0x0A};
  for (size_t i = 0; i + 3 <= len; i++) {
    if (d[i] == 0xFF && d[i + 1] == 0xD8 && d[i + 2] == 0xFF) {
      *isPng = false;
      return (long)i;
    }
    if (i + 8 <= len && d[i] == pngSig[0]) {
      bool match = true;
      for (int k = 1; k < 8; k++) if (d[i + k] != pngSig[k]) { match = false; break; }
      if (match) {
        *isPng = true;
        return (long)i;
      }
    }
    // 包みは先頭付近にしか無い。画像データの中を探し回らない。
    if (i >= 4096) break;
  }
  return -1;
}

static void showWaiting(void) {
  lcd.fillScreen(TFT_BLACK);
  lcd.setTextColor(TFT_WHITE, TFT_BLACK);
  lcd.setTextSize(2);
  lcd.setCursor(8, 16);
  lcd.println("cydMirror");
  lcd.setTextSize(1);
  lcd.setCursor(8, 56);
  lcd.printf("Wi-Fi AP : %s\n", apSsid);
  lcd.setCursor(8, 72);
  lcd.printf("POST     : http://%s/frame\n", WiFi.softAPIP().toString().c_str());
  lcd.setCursor(8, 96);
  lcd.println("waiting for frame...");
  // Wi-Fi参加用QRコード（iPhoneのカメラで読むと cydMirror に参加できる）
  char wifiQr[64];
  snprintf(wifiQr, sizeof(wifiQr), "WIFI:T:nopass;S:%s;;", apSsid);
  lcd.qrcode(wifiQr, 30, 120, 180, 3, true);
}

static void drawFrame(const uint8_t *d, size_t len) {
  bool isPng = false;
  long off = findImage(d, len, &isPng);
  int iw = 0, ih = 0;
  bool ok = (off >= 0) &&
            (isPng ? pngSize(d + off, len - off, &iw, &ih)
                   : jpegSize(d + off, len - off, &iw, &ih));
  if (!ok) {
    // 何が来たか画面とシリアルに出す（無言で捨てない）。
    Serial.printf("unknown frame: %u bytes, head %02X %02X %02X %02X\n",
                  (unsigned)len, len > 0 ? d[0] : 0, len > 1 ? d[1] : 0,
                  len > 2 ? d[2] : 0, len > 3 ? d[3] : 0);
    lcd.fillScreen(TFT_BLACK);
    lcd.setTextColor(TFT_RED, TFT_BLACK);
    lcd.setTextSize(2);
    lcd.setCursor(8, 16);
    lcd.println("unknown format");
    lcd.setTextSize(1);
    lcd.setCursor(8, 56);
    lcd.printf("%u bytes  head %02X %02X %02X %02X\n", (unsigned)len,
               len > 0 ? d[0] : 0, len > 1 ? d[1] : 0,
               len > 2 ? d[2] : 0, len > 3 ? d[3] : 0);
    lcd.setCursor(8, 72);
    lcd.println("send JPEG or PNG");
    return;
  }
  d += off;
  len -= off;
  // multipart の末尾（境界文字列）を切り落とす。
  if (!isPng) {
    for (size_t i = len; i >= 2; i--) {
      if (d[i - 2] == 0xFF && d[i - 1] == 0xD9) { len = i; break; }
    }
  } else {
    static const uint8_t iend[8] = {'I', 'E', 'N', 'D', 0xAE, 0x42, 0x60, 0x82};
    for (size_t i = len; i >= 8; i--) {
      bool match = true;
      for (int k = 0; k < 8; k++) if (d[i - 8 + k] != iend[k]) { match = false; break; }
      if (match) { len = i; break; }
    }
  }
  Serial.printf("draw: %s %dx%d len=%u off=%ld\n", isPng ? "PNG" : "JPEG",
                iw, ih, (unsigned)len, off);
  int sw = lcd.width();
  int sh = lcd.height();
  // 幅を画面に合わせ、上下は中央で切り取る（黒帯なし）
  float scale = (float)sw / iw;
  int dw = sw;
  int dh = (int)(ih * scale);
  int dx = 0;
  int dy = 0;
  int offY = 0;
  if (dh > sh) {
    offY = (int)((ih - sh / scale) / 2);
    dh = sh;
  } else {
    dy = (sh - dh) / 2;
  }
  Serial.printf("heap: free=%u largest=%u\n",
                (unsigned)heap_caps_get_free_size(MALLOC_CAP_INTERNAL | MALLOC_CAP_8BIT),
                (unsigned)heap_caps_get_largest_free_block(MALLOC_CAP_INTERNAL | MALLOC_CAP_8BIT));
  lcd.fillScreen(TFT_BLACK);
  bool drawn = isPng ? lcd.drawPng(d, len, dx, dy, dw, dh, 0, offY, scale, scale)
                     : lcd.drawJpg(d, len, dx, dy, dw, dh, 0, offY, scale, scale);
  Serial.printf("drawn: %d scale=%.3f at %d,%d %dx%d\n",
                drawn ? 1 : 0, scale, dx, dy, dw, dh);
  if (!drawn) {
    lcd.setTextColor(TFT_RED, TFT_BLACK);
    lcd.setTextSize(2);
    lcd.setCursor(8, 16);
    lcd.println("draw failed");
    lcd.setTextSize(1);
    lcd.setCursor(8, 56);
    lcd.printf("%s %dx%d %u bytes\n", isPng ? "PNG" : "JPEG", iw, ih,
               (unsigned)len);
  }
  frameCount++;
  uint32_t now = millis();
  float fps = 0.0f;
  if (lastFrameMs != 0 && now > lastFrameMs) fps = 1000.0f / (now - lastFrameMs);
  lastFrameMs = now;
  lcd.setTextSize(1);
  lcd.setTextColor(TFT_GREEN, TFT_BLACK);
  lcd.setCursor(2, 2);
  lcd.printf("#%lu %.1ffps", (unsigned long)frameCount, fps);
}

// ヘッダを読み、Content-Length と Expect を拾う。本文の開始位置まで進める。
// 戻り値: 本文長。-1 はエラー、-2 は /frame 以外。
static long readHeaders(WiFiClient &client) {
  long contentLength = -1;
  bool isFrame = false;
  bool expectContinue = false;
  uint32_t deadline = millis() + 5000;
  String line;
  bool firstLine = true;
  while (millis() < deadline) {
    if (!client.connected() && !client.available()) return -1;
    if (!client.available()) { delay(1); continue; }
    line = client.readStringUntil('\n');
    line.trim();
    if (line.length() == 0) break;  // ヘッダ終了
    if (firstLine) {
      firstLine = false;
      Serial.printf("req: %s\n", line.c_str());
      if (line.startsWith("POST /frame")) isFrame = true;
      continue;
    }
    String lower = line;
    lower.toLowerCase();
    if (lower.startsWith("content-length:")) {
      contentLength = line.substring(15).toInt();
    } else if (lower.startsWith("expect:") && lower.indexOf("100-continue") >= 0) {
      expectContinue = true;
    }
  }
  Serial.printf("headers: isFrame=%d contentLength=%ld expect=%d\n",
                isFrame ? 1 : 0, contentLength, expectContinue ? 1 : 0);
  if (!isFrame) return -2;
  if (expectContinue) client.print("HTTP/1.1 100 Continue\r\n\r\n");
  return contentLength;
}

static void handleClient(WiFiClient &client) {
  long len = readHeaders(client);
  if (len == -2) {
    client.print("HTTP/1.1 404 Not Found\r\nContent-Length: 0\r\nConnection: close\r\n\r\n");
    return;
  }
  if (len < 0) {
    client.print("HTTP/1.1 411 Length Required\r\nContent-Length: 0\r\nConnection: close\r\n\r\n");
    return;
  }
  if ((size_t)len > frameBufSize) {
    client.print("HTTP/1.1 413 Payload Too Large\r\nContent-Length: 0\r\nConnection: close\r\n\r\n");
    return;
  }
  size_t got = 0;
  uint32_t deadline = millis() + 10000;
  while (got < (size_t)len && millis() < deadline) {
    if (!client.connected() && !client.available()) break;
    int avail = client.available();
    if (avail <= 0) { delay(1); continue; }
    size_t want = (size_t)len - got;
    if ((size_t)avail < want) want = avail;
    int r = client.read(frameBuf + got, want);
    if (r > 0) got += r;
  }
  Serial.printf("body: got %u / %ld bytes\n", (unsigned)got, len);
  if (got == (size_t)len) {
    client.print("HTTP/1.1 200 OK\r\nContent-Length: 2\r\nConnection: close\r\n\r\nok");
    drawFrame(frameBuf, got);
  } else {
    client.print("HTTP/1.1 400 Bad Request\r\nContent-Length: 0\r\nConnection: close\r\n\r\n");
  }
}

void setup(void) {
  Serial.begin(115200);
  lcd.init();
  lcd.setRotation(0);  // 240x320 縦向き（iPhone画面に合わせる）
  lcd.setBrightness(255);

  // フレームバッファ: PSRAM 優先、無ければ内蔵RAM。
  // 内蔵RAMでは取り過ぎない。PNG 展開（pngle）は約44KBの連続領域を
  // 別に確保するので、受け口を大きく取ると展開側が確保できず絵が出ない。
  // 幅160の PNG は数十KBなので、96KBあれば足りる。
  const size_t sizes[] = {96 * 1024, 80 * 1024, 64 * 1024};
  for (size_t s : sizes) {
    frameBuf = (uint8_t *)heap_caps_malloc(s, MALLOC_CAP_SPIRAM | MALLOC_CAP_8BIT);
    if (!frameBuf) frameBuf = (uint8_t *)heap_caps_malloc(s, MALLOC_CAP_INTERNAL | MALLOC_CAP_8BIT);
    if (frameBuf) { frameBufSize = s; break; }
  }
  Serial.printf("frameBuf: %u bytes\n", (unsigned)frameBufSize);

  WiFi.mode(WIFI_AP);
  if (apPass[0] == '\0') WiFi.softAP(apSsid);
  else WiFi.softAP(apSsid, apPass);
  Serial.printf("AP %s  IP %s\n", apSsid, WiFi.softAPIP().toString().c_str());

  server.begin();
  showWaiting();
}

void loop(void) {
  static int lastStations = -1;
  int stations = WiFi.softAPgetStationNum();
  if (stations != lastStations) {
    lastStations = stations;
    Serial.printf("stations: %d\n", stations);
  }
  WiFiClient client = server.available();
  if (client) {
    Serial.printf("client: %s\n", client.remoteIP().toString().c_str());
    handleClient(client);
    client.stop();
  }
  delay(1);
}
```


自己犠牲VNC三部作：[cydMirror](../cydMirror/) → [tab5Mirror](../tab5Mirror/) → [pcMirror](../pcMirror/)

<div class="lyket" data-lyket-type="like" data-lyket-id="cydMirror" data-lyket-namespace="linalog" data-lyket-color-primary="#b5e853" data-lyket-color-secondary="#eaeaea" data-lyket-color-text="#2b2b2b" data-lyket-template="twitter"></div>
