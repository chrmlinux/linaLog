# spreMp4Player

![spreMp4Player](img0.svg)

2026年12月22日

Tears of Steel 12分
320x134 => 320x134
14.9 fps

## 動画

Blender Foundation CC BY

- Big Buck Bunny http://www.bigbuckbunny.org/
  - https://ftp.nluug.nl/pub/graphics/blender/demo/movies/BBB/bbb_sunflower_1080p_30fps_normal.mp4.zip
  - Drive https://drive.google.com/file/d/1V07CF1s_37Uw5KcnoIkZjnAVWJQwkXXH/view?usp=drivesdk
- Sintel http://www.sintel.org/
  - https://ftp.halifax.rwth-aachen.de/blender/demo/movies/Sintel.2010.720p.mkv.zip
  - Drive https://drive.google.com/file/d/1s4sAhSXj3CoRyOe8h7yOmuUcACCs4Q-B/view?usp=drivesdk
- Tears of Steel http://mango.blender.org/
  - https://mirror.clarkson.edu/blender/demo/movies/ToS/tears_of_steel_720p.mov
  - Drive https://drive.google.com/file/d/18ykd6XYrN4MyngW-UAG1NVxPXcspnXnn/view?usp=drivesdk

## BINにMP4DECとILI9341が並んだ日

こんにちわっ  
リナちゃん　X@chrmlinux03　です

spreMp4Playerはver103まで来ました  
形はプレイヤー本体を薄くして、デコーダはBIN/MP4DEC、画面はBIN/ILI9341、どちらもBINから読み込む形です  
画面もBINで分ける話になって、最初はSCRNなんて名前を付けかけたけど、CYDもSpresenseも液晶はILI9341ぢゃん💦  
だったら名前はILI9341でいい、抽象化し過ぎは美しくないのです

BINの中にはMP3DECとかWAVDECとか、Sonyさんが用意してくれたDSPが並んでいて、そこへ自作MP4DECと自作ILI9341が並ぶ姿はなかなか良い眺めです💕  
目玉は液晶があるかどうかぢゃなくて、mp4を自前でデコードして、デコーダを別ファイルで置ける事で、そうなればあとはストリーミングで流せるだろうに、という最初からの形です

## ABIは約束

あれ、ABIは？　という話です

ABIは、プレイヤーとBINの中身が交わす約束です  
「画面を初期化しろ」「このストリップを描け」「fpsを出せ」と呼ぶ時の、関数の一覧と引数の形です  
CYDとSpresenseで約束を同じにすれば、プレイヤーは同じで、BINの中身だけ基板ごとに替える形になります

MP4DECにもILI9341にもABIがあって、ILI9341側はinit、画面寸法、ストリップ描画、fillRect、カラーバー、extracting、文字、fps表示です  
versionも持っていて、約束が変わったら分かる形にしています

Xの投稿にABI解説の画像も付けました  
呼び出し規約、データ配置、シンボル・実行形式、システムコール、APIとの違いまで書いてある画面で、APIがソースレベルの約束なら、ABIは機械語レベルの約束です  
ズレると、コンパイルは通っても動かない、という所が怖い所です💦

## 実機で確認した事

ver99でBIN/ILI9341をsd0から読み込む所までは実機で成立して、160と240と320x134は開けたのに320x240だけdecode error: out of memory in decodeで止まりました  
3の方が12分で長さはあるのに、320x240が駄目というのはフレームの大きさと参照フレームの枚数の話で、ver100でMP4DECのロード像を削ったり確保の順番を直したりして、320x240も再生できるようになりました  
fpsは約11〜14で、320で15fpsとはまだ言いません、測定していない事は言わないのです

ver101では、audio extract doneから再生開始まで時間が掛かる問題を直しました  
何をしていたかというと、今のファイル以外の音声tmp削除をその場でやっていて、spifの削除が容量に比例して遅かったのです  
掃除自体は無くさず再生開始後の別スレッドへ回して、cache checkも音声サンプル全部読みから3サンプル判定へ変えました

そして320x240は全画面です  
再生バーとデバッグ帯を引いて299x224へ縮めていたら、誰が画角を変えて良いっていった、という話になりました  
その通りで、大きさを変える許可は出ていません  
ver102で320x240全画面にしてバーとfpsを重ねたら今度はちらついて、ver103でバーとfpsを映像ストリップへ合成して1回で送る形に直して、実機でOKが出ました

Tears of Steelは12分、320x134、14.9fps表示で再生できています  
Blender Foundationの作品でCC BY、クレジットを付けて使えます  
http://mango.blender.org/

## まだ確認していない事

CYD移植もBIN/MP4DECとBIN/ILI9341の形でver2まで作ってあって、音は8kHz monoまで落とす形です  
でもCYDは実機未確認で、今日はSpresenseでやる、明日だな、という所です  
出来ているようには書きません  
CYD本体にスピーカは無くて、GPIO26のDACからアンプを通ってスピーカ用コネクタへ出ている形で、スピーカを繋ぐ所から明日です

12分最後まで音が出るか、バーちらつきが完全に消えたかも、実機で最後まで見た訳ぢゃないので未確認です

## クリスマスイヴ

Xで「#spresense ※クリスマスイヴに #qiita で何かを起こす！」と予告しました  
何が起こるかは、イヴのお楽しみです🎄
