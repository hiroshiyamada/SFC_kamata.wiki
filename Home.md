SFC蒲田チームのwikiです。
***

## ポートマッピング表
<img width="790" alt="2018-11-27 9 48 26" src="https://user-images.githubusercontent.com/1706103/49051101-a88a0a80-f229-11e8-9178-87c4d608ecba.png">

## 学習画像作成の流れ
* (歪み補正)
0. images_transform.pyで撮影した画像を歪み補正する <br>
入力は /images/配下のRasPIで撮影した画像<br>
出力は /images/transformed/配下の歪み補正された画像

* (BBoxLabelTools)
1. BBoxLabelツールでタグ付け<br>
入力は /Images/配下の画像<br>
出力は /Labels/配下のラベル
2. increase_picture.pyで画像を増やす<br>
003とかで検索して4箇所のパスを変更する<br>
入力は /Images/配下の画像と、/Labels/配下のラベルの2種類<br>
出力は /Images/increase/配下の画像と、/training_images/配下のラベルの2種類

3. convert.pyでYOLO用に画像変換<br>
入力は /training_images/配下のラベル<br>
出力は /Images/increase/配下のラベル<br>
変更箇所は5箇所。<br>
mypath <br> 
outpath <br>
cls_id (0から始まるクラスid) <br>
w <br>
h <br>

4. cat_yamada.sh　でラベルを結合<br>
入力は /Images/increase/配下のラベル<br>
出力は /out/配下の結合されたラベル<br>

`/home/sfc_kamata/work/SFC_kamata/darknet_update/cfg/tulip_many` に移動

* (darknet_update)
5. pathList.shで学習画像のパスリストを作成<br>
入力は /img/配下の jpg画像<br>
出力は 学習画像のパスが記載されたtulip_many_images.txt<br>
ソースコードのrm_listに学習から除外したい画像を記載する。<br>

## 学習結果管理ルール
* /backup/配下にフォルダを作成し、yolo-obj_class4_final.weightsを格納する。
* weight_memo.txtにどの学習画像を利用したweightsなのか記載する。

## プログラム実行方法
#### EV3のIP設定
EV3のIPは毎回変わるので、その日の初めに設定する。
cloud9のターミナルから下記を実行<br>
(下記はipが49.135.2.216の場合の例)。<br><br>
`export ip_ev3=49.135.2.216`

#### EV3への接続
cloud9のターミナルから下記を実行。<br>
パスワードはmaker。<br><br>
`ssh robot@${ip_ev3}`

#### EV3へ送信
ターミナルから下記のシェルスクリプトを実行<br>
(例としてsound.pyを送信)<br><br>
`./send.sh sound.py &`

#### EV3へ送信してPythonプログラム実行
ターミナルから下記のシェルスクリプトを実行<br>
(例としてsound.pyを送信して実行)<br><br>
`./send_and_run_python.sh sound.py &`

#### Pythonを実行してログと標準出力を保存する
(例として sound.pyを実行)<br><br>
`python sound.py 2>&1 | tee log.txt`

#### Darknet学習に必要な設定ファイル(YOLOV3)
.data:クラス数、学習画像フォルダ、識別クラスのパス(絶対パス)<br>
.cfg:ネットワークのアーキテクチャ<br>
.names:識別クラス(順番をアノテーションのidと合わせる必要あり。idは上から0,1...となる)<br>
学習画像フォルダ：画像(.jpg)とアノテーションデータ(.txt)(対応する画像とアノテーションは、同じ名前にする必要あり)<br>

##  参考にしたURL
#### ドキュメント
* [Python-EV3公式ドキュメント](https://ev3dev-lang.readthedocs.io/projects/python-ev3dev/en/stable/index.html)

#### サンプルプログラム
* [楽譜認識で参考にするプログラム](https://github.com/cal-pratt/SheetVision)
* [Python-EV3の色々なサンプル](https://sites.google.com/site/ev3python/)
* [信州大学のEV3関連の情報まとめページ](http://yakushi.shinshu-u.ac.jp/robotics/?EV3)
* [EV3とWebカメラを接続したサンプルプログラム](https://qiita.com/murotani/items/9a1b121a4500faf9e0db)
* [EV3のスピーカーをしゃべらせているサンプルプログラム](https://qiita.com/murotani/items/08818559b3fe3cf66e46)
* [テンプレートマッチングのサンプル](https://www.tech-tech.xyz/archives/3065942.html)

#### 楽譜認識
* [カメラで楽譜の種類と位置を特定して演奏する動画](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwjwzcXZuIndAhWIFYgKHfaHDBEQwqsBMAB6BAgEEAQ&url=https%3A%2F%2Fvimeo.com%2F26712247&usg=AOvVaw160CaXUdU3Atwcjima5Wip)
* [上の動画の論文](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=14&ved=2ahUKEwjpsurrtondAhVJE4gKHdOhD8MQFjANegQIAxAC&url=https%3A%2F%2Fipsj.ixsq.nii.ac.jp%2Fej%2Findex.php%3Faction%3Dpages_view_main%26active_action%3Drepository_action_common_download%26item_id%3D73698%26item_no%3D1%26attribute_id%3D1%26file_no%3D1%26page_id%3D13%26block_id%3D8&usg=AOvVaw0tmScQ3X_E-L24Dr4ejPhb)

#### Tips
* [標準出力・標準エラーを全てログに出力](https://qiita.com/okisanjp/items/4bdf009176ecae312f84)

#### Wimax
* [WimaxでのグローバルIP取得方法](http://rikei-iot.hatenablog.com/entry/2017/09/10/globalIP)

#### yolo
* [yolo論文要点(v1)](https://dev.classmethod.jp/machine-learning/research_paper_yolo/)
* [yolo v3概要](http://pynote.hatenablog.com/entry/keras-yolov3-model-implementation#YOLOv3-%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF)
* [オニギリとサンドウィッチ画像をyokoV3で学習させる方法](http://demura.net/misc/14458.html)
* [機械学習のデータセット画像枚数を増やす方法](https://qiita.com/bohemian916/items/9630661cd5292240f8c7)
* [BBox-label-toolの使い方](https://qiita.com/lnkusu/items/0073cb428bb1950d1e0c)
* [BBox-label-toolの使い方その2](https://qiita.com/chimamedia/items/85259c5587171ad407a0)
* [yoloのpythonラッパー](https://github.com/madhawav/YOLO3-4-Py)

#### ラズパイ
* http://tnoho.com/web/webrtc/689