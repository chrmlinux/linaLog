---
image: https://chrmlinux.github.io/linaLog/pcMirror/images/img0.jpg
---

# pcMirror ― あーやっぱりPCにも出るんぢゃん

2026年12月13日 17:27

<p class="article-tags">タグ: <a href="../?tag=iPhone">iPhone</a> <a href="../?tag=Python">Python</a> <a href="../?tag=pcMirror">pcMirror</a></p>

![pcMirror](images/img0.jpg)

cydMirrorとtab5Mirrorの次はPCにも出せるんぢゃないかと思ったらあーやっぱりPCにも出るんぢゃんPC側でPythonの受け口を動かしてショートカットのPOST先をPCのIPアドレスに変えるだけなのだブラウザでlocalhost:8080を開けばiPhone12miniの画面が出てくる自己犠牲VNCはPCでも自己犠牲


使い方：PCとiPhoneを同じWi-Fiに繋いでPCでpython pcMirror.pyを実行する（WindowsにPythonが無ければwinget install Python.Python.3.12）表示されたPOST先のIPアドレスをショートカットのURLの内容を取得のURLに入れてPOST・ヘッダContent-Typeにimage/jpeg・本文はファイルで「変換済みの画像」にするブラウザでhttp://localhost:8080/を開いてショートカットを実行すればiPhoneの画面が出る

```python
# pcMirror.py
# iPhone ショートカットのスクリーンショット POST を PC で受けて表示する。
# 使い方: python pcMirror.py
#   ブラウザで http://localhost:8080/ を開く。
#   ショートカットの POST 先を http://<PCのIP>:8080/frame にする。
#   iPhone と PC は同じ Wi-Fi に繋いでおくこと。
from http.server import BaseHTTPRequestHandler, HTTPServer
import socket

latest = b""

def extractImage(body):
    # ショートカットの「フォーム」形式（multipart）で包まれていても、
    # 本文の中から画像だけを取り出す（cydMirror / tab5Mirror と同じ）。
    start = body.find(b"\xff\xd8")
    if start >= 0:
        end = body.rfind(b"\xff\xd9")
        if end > start:
            return body[start:end + 2]
    start = body.find(b"\x89PNG\r\n\x1a\n")
    if start >= 0:
        end = body.find(b"IEND", start)
        if end >= 0:
            return body[start:end + 8]
    return b""
page = b"""<!doctype html><meta charset=utf-8><title>pcMirror</title>
<body style="margin:0;background:#000;text-align:center">
<img id=i style="max-height:100vh">
<script>
setInterval(()=>{document.getElementById('i').src='/latest.jpg?t='+Date.now()},500)
</script>"""

class handler(BaseHTTPRequestHandler):
    def do_POST(self):
        global latest
        n = int(self.headers.get("Content-Length", 0))
        image = extractImage(self.rfile.read(n))
        if image:
            latest = image
        print("frame:", len(image), "bytes")
        self.send_response(200)
        self.send_header("Content-Length", "2")
        self.end_headers()
        self.wfile.write(b"ok")

    def do_GET(self):
        if self.path.startswith("/latest.jpg"):
            body, ctype = latest, "image/jpeg"
        else:
            body, ctype = page, "text/html; charset=utf-8"
        self.send_response(200)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *args):
        pass

if __name__ == "__main__":
    ip = socket.gethostbyname(socket.gethostname())
    print("POST先: http://%s:8080/frame" % ip)
    print("表示:   http://localhost:8080/")
    HTTPServer(("0.0.0.0", 8080), handler).serve_forever()
```


自己犠牲VNC三部作：[cydMirror](../cydMirror/) → [tab5Mirror](../tab5Mirror/) → [pcMirror](../pcMirror/)

<div class="lyket" data-lyket-type="like" data-lyket-id="pcMirror" data-lyket-namespace="linalog" data-lyket-color-primary="#b5e853" data-lyket-color-secondary="#eaeaea" data-lyket-color-text="#2b2b2b" data-lyket-template="twitter"></div>
