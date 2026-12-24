# Materials for "Machine Vision Inspection with Raspberry Pi and Python"

**English readers:** these are the exercise files for *Machine Vision Inspection with Raspberry Pi and Python: OpenCV, Camera Setup, OK/NG Decisions, Evidence Records, and Shop-Floor Operation* by Ryo Nishikido (the English edition of the Japanese book below).

**[Download the materials ZIP (about 66 KB)](https://github.com/sunnishi/raspberrypi-inspection-book-materials/releases/download/v2.2.0/raspberrypi_inspection_code.zip)**

- Version 2.2.0 (December 24, 2026) adds a camera-to-PLC program and a sample PLC ladder for the Japanese book; the files used by the English edition are unchanged since v2.1.0. The English exercise files remain available. No GitHub account is needed.
- On the release page, choose `raspberrypi_inspection_code.zip` under "Assets". "Source code (zip)" and "Source code (tar.gz)" do not contain the exercise code.
- Extract the ZIP to get a `code` folder, open `README_EN.md` inside it, and start with the quick start in the Preface or with Chapter 3.
- Tested on macOS with Python 3.12, OpenCV 4.14 and 5.1, and NumPy 2.5 using synthetic images. A real Raspberry Pi, cameras, PLCs, and continuous operation were not verified.
- Report errors or problems on [Issues](https://github.com/sunnishi/raspberrypi-inspection-book-materials/issues). Please include your OS (and Raspberry Pi model), Python version, the command you ran, and the full message. Do not post product images or confidential information.
- License: MIT (see LICENSE in the ZIP).

---

# ラズパイ画像検査の教材（日本語の2冊で共通）

西城戸 亮 著の次の2冊で使う実習用ファイルです。どちらの本でも、同じ教材ZIPを使います。

- 『製造業のためのラズパイ画像処理入門』全面改訂版（2026年12月）
- 『ラズパイとPythonでつくる 製造業の画像検査：OpenCV・カメラ接続からOK／NG判定、記録・運用まで』（2026年9月。現在は販売を終了し、内容は上の全面改訂版に統合しました）

### 追加教材　１画素の差で、判定は変わる？

[体験用のZIPをダウンロード（日本語）](https://github.com/sunnishi/raspberrypi-inspection-book-materials/raw/refs/heads/main/first-inspection.zip)

ZIPを展開し、`first-inspection.html` をブラウザーで開きます。Pythonやカメラの準備は不要です。最初は「19画素・90・中央」。面積を20画素に変え、次に位置を左端に移すと、合格・不良・保留を分ける条件がわかります。８通りの表示は教材 v2.1.0 の合成画像を使った実測結果です。

下に進むと、Windows・Mac・ラズパイ別の実行手順と、エラーが出たときの対処を確認できます。Pythonの実習には従来の `raspberrypi_inspection_code.zip` をお使いください。

## 書籍（Amazon）

この教材の本：

- [『製造業のためのラズパイ画像処理入門』](https://www.amazon.co.jp/dp/B0DK5QL4WJ)

著者の他の本（製造業の技術書）：

- [『現場で使える製造業の画像検査自動化 全面改訂版』](https://www.amazon.co.jp/dp/B0HJYJNHS6)：Python／OpenCVで、照明・判定・検証まで
- [『ラダー図で学ぶ PLCプログラミング入門』](https://www.amazon.co.jp/dp/B0HRRJFGCT)：ラダーの基本から搬送・位置決め・PID・通信まで
- [『Claude Codeでつくる 製造業の画像検査システム』](https://www.amazon.co.jp/dp/B0HKSG1LWF)：AIに書かせたコードを、テストと実測で確かめる
- [『Pythonで始める 製造DXの実践』](https://www.amazon.co.jp/dp/B0HL5RK5H9)：現場データの収集・見える化から、管理図・異常検知まで

## 教材ZIPをダウンロードする

**[教材ZIPをダウンロード（約66 KB）](https://github.com/sunnishi/raspberrypi-inspection-book-materials/releases/download/v2.2.0/raspberrypi_inspection_code.zip)**

- 最新の教材は v2.2.0（2026年12月24日）です。
- **v2.2.0で追加（付録D）**　PLCの要求で撮影し、検査・保存してから結果を返す plc_station.py と、PLC側のラダー図の見本 plc_ladder.txt、そのとおりに動く練習用のPLC fake_plc_ladder.py です。カメラもPLCも使わず、PC1台で試せます。v2.1.0のプログラムは変えていないので、付録Dを使わない方は入れ直さなくてもかまいません。実機のカメラ、ラズパイ、PLCでは確かめていません。
- **第17章の訂正（v2.1.0）**　v2.0.1までは指示が A2412-07 のとき、読取結果 LOTA2412-079 も途中まで一致して OK になりました。新版の ocr_lot.py は LOT を含む行全体を調べ、余分な桁や空欄を REVIEW、形式の合う別番号を NG に分けます。v2.1.0以降を別フォルダーに展開してください。
- まず code/practice.html を開くと、表面と幅、19画素と20画素、ロット照合の10問をオフラインで試せます。環境を整えたら code フォルダーで仮想環境の Python を使い、boundary_lab.py の16例で確かめます。
- macOS の Python 3.12、OpenCV 4.14 と 5.1 で合成画像と照合条件を確認しました。実機の性能を保証する試験ではありません。
- 第18章では、真っ白な画像など部品を確認できない入力を予測前に「要確認」とします。第16章では、要求番号が範囲外の場合や処理中に変わった場合に処理を止めます。模擬通信で確認しました。実機のPLCやカメラでの検証は行っていません。
- ファイル名：`raspberrypi_inspection_code.zip`
- [この版の配布ページ](https://github.com/sunnishi/raspberrypi-inspection-book-materials/releases/tag/v2.2.0)

ダウンロードにGitHubアカウントは不要です。配布ページの「Assets」から取得する場合は、`raspberrypi_inspection_code.zip`を選んでください。自動表示される「Source code (zip)」「Source code (tar.gz)」には、実習用のコードは入っていません。

ZIPを展開すると`code`フォルダーができます。お手元の本の「はじめに」のクイックスタートから始めてください。章番号は本によって違います。下の表と、`code`フォルダーの`README.md`を見てください。

## 収録内容

| 学ぶ内容 | 教材内の場所 | 『ラズパイ画像処理入門』全面改訂版 | 『ラズパイとPythonでつくる…』 |
| --- | --- | --- | --- |
| 一枚の画像の検査と記録 | `inspection.py`、`configs` | 第8・11〜14章 | 第5・8〜11章 |
| 合成画像10枚と三つの検査設定を作る | `generate_samples.py` | 第4・8章 | 第5章 |
| 27項目の一括確認 | `verify.py` | 第4・8章 | 第5章 |
| 白い点を数える比較（合成画像） | `speck_count.py` | 第12章 | 第10章 |
| ラズパイのカメラで一枚撮る（実機用） | `capture_once.py`、`station_once.py`、`usb_capture.py` | 第9章 | 第6章（`usb_capture.py`を除く） |
| 画像処理の基礎（画素・色・二値化・フィルター・輪郭・特徴点） | `make_practice.py`、`ch06`、`ch07` | 第6・7章 | ― |
| PLCとの受け渡し（MCプロトコル、練習用のPLC） | `mc_client.py`、`fake_plc.py`、`plc_link.py`、`plc_role_test.py` | 第16章 | ― |
| PLCの要求で撮影して返答するプログラムと、PLC側のラダー図の見本 | `plc_station.py`、`plc_ladder.txt`、`fake_plc_ladder.py` | 付録D | ― |
| ロット番号のOCR | `ocr_lot.py` | 第17章 | ― |
| 機械学習で良品と不良品を分ける | `ml_train.py`、`ml_judge.py` | 第18章 | ― |
| 処理時間を測る | `measure_time.py` | 第20章 | ― |
| 7インチのタッチ画面向けの検査画面（英語表示は`touch_screen_en.py`） | `touch_screen.py` | 第23章 | 第18章 |
| 記入用の帳票 | `templates` | 付録B | 付録B |

## 実行環境と検証範囲

v2.0.0は、macOSのPython 3.12で、OpenCV 5.1（NumPy 2.5）とOpenCV 4.10（NumPy 1.26）の両方、scikit-learn 1.9、Tesseract 5.5で動作を確認しました。v1系の検査部分は、macOS、Python 3.10、OpenCV 5.0.0、NumPy 2.2.6でも確認しています。PLCとの受け渡しは、同梱の練習用のPLC（`fake_plc.py`）で確認しました。ラズパイ実機、カメラ、実機のPLC、タッチ画面、連続運転は未検証です。カメラ用のコードは、公式のAPIに沿って用意したもので、実機での受入確認が必要です。

## 正誤表

今回の修正点は[配布履歴](https://github.com/sunnishi/raspberrypi-inspection-book-materials/releases)で確認できます。

## 質問・不具合の報告

本文の誤りや、教材が動かない場合は、[Issues](https://github.com/sunnishi/raspberrypi-inspection-book-materials/issues)から報告してください。OS（ラズパイの場合は機種とOSの版）、Pythonの版、実行したコマンド、表示されたメッセージを添えると状況を確認しやすくなります。製品の画像や社内の情報は書き込まないでください。

## 利用条件

収録コードと合成画像は、自分の検査に合わせて改変・利用できます（LICENSEを参照）。依存ライブラリやカメラなどの利用条件は、それぞれの提供元に従います。

## ダウンロードしたファイルを確認する

[SHA256SUMS.txt](SHA256SUMS.txt)の値と照合できます。
