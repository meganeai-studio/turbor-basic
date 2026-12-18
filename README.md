# TurboR BASIC — レトロ BASIC 開発＆ゲーム環境

80〜90年代のホームコンピュータ（MSX turboR 世代）へのリスペクトを込めて、純 Go + Win32 API で実装した単体実行ファイル版のレトロ BASIC インタプリタ＆グラフィック環境です。

## 主な特徴

- **レトロ VDP グラフィック＆サウンド対応**
  - `SCREEN` / `COLOR` / `CLS` / `LOCATE` / `PRINT` / `LINE` / `CIRCLE` / `BEEP` / `STICK` / `STRIG` / `INKEY$` などの定番 BASIC 命令に対応。
- **すぐに遊べる内蔵サンプルプログラム（3本）**
  - **STAR FIGHTER**（宇宙シューティング）
  - **SNAKE R800**（スネークゲーム）
  - **R800 GRAPHIC DEMO**（高速描画デモ）
- **単体実行ファイル・完全オフライン**
  - 外部ランタイムやエミュレータ設定不要で、起動してすぐに BASIC プログラミングとサンプルゲームを体験できます。

## ダウンロード・使い方

1. [Releases](https://github.com/meganeai-studio/turbor-basic/releases) から `turbor-basic.zip` をダウンロードして解凍します。
2. 中の `turbor_basic.exe` を起動してご利用ください。

## 動作環境

- **対応 OS**: Windows 10 / 11（64bit）
