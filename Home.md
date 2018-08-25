SFC蒲田チームのwikiです。
***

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

#### Tips
* [標準出力・標準エラーを全てログに出力](https://qiita.com/okisanjp/items/4bdf009176ecae312f84)

#### Wimax
* [WimaxでのグローバルIP取得方法](http://rikei-iot.hatenablog.com/entry/2017/09/10/globalIP)


