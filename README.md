# SEA0004T_Seminar

`Copyright (c) Naohiko Shimizu <nshimizu@ip-arch.jp>, 2026 All rights researved.`

Visual Studio + Microchip AVR 8-bit Toolchain (avr-gcc) で、Elecrow SEA0004T (ATmega328P) を C 言語で開発するためのテンプレートです。
Elecrow 公式の 21 レッスン (Arduino 用サンプル) を、Arduino のライブラリを使わない C 言語に書き直してあります。

授業ノート (PDF) は [`lectures/`](lectures/) に、サンプルコードは `lesson_*` などのフォルダに入っています。
対応は、下の[レッスン一覧](#レッスン一覧)を見てください。

## 使い方 (HEX を作るところまで)

1. 下記リンクのMicrochip AVR 8-bit Toolchain(Windows) を `C:\avr8-gnu-toolchain-win32_x86_64` に展開する
   (別の場所に置いた場合は `CMakePresets.json` の `AVR_ROOT` を書き換える)
   https://www.microchip.com/en-us/tools-resources/develop/microchip-studio/gcc-compilers
2. Visual Studio で「フォルダーを開く」→ このフォルダーを選ぶ
3. 構成が `SEA0004T (ATmega328P)` になっていることを確認する
4. `lesson_00` をビルドする → `out\build\avr\lesson_00\lesson_00.hex` ができれば成功

## ボードへの書き込み

1. `tools\avrdude\` に `avrdude.exe` と `avrdude.conf` を置く(ReleaseのZIPには導入済み)
2. `CMakePresets.json` の `AVR_PORT` は、既定で `ch340` (デバイス名で探す) になっている。
   この指定で見つからないときは、デバイスマネージャーで確認した COM ポート (例: `COM5`) に書き換える
   (デバイス名での指定は、avrdude の mingw 版で動作を確認。`-P ?s` で一覧を表示できる版もある)
   (書き込みに失敗するときは `AVR_BAUD` を `57600` にして試す)
3. ターゲット `upload_lesson_N` (N はレッスン名) をビルドする

## printf の出力を見る (シリアルモニタ)

1. ターゲット `monitor` をビルドする → 別のコンソールウィンドウが開き、`printf` の出力が表示される
   (`AVR_PORT` と同じ指定でポートを探す。ボードを抜き差ししても、自動でつなぎ直す)
2. 閉じるときは、ウィンドウの `×` か `Ctrl+C`
3. `upload_lesson_N` を実行すると、開いているモニタは**自動で閉じられる** (COM ポートの解放)。
   書き込みのあと、もう一度 `monitor` をビルドすれば、続きを見られる

`monitor` で開いたもの以外 (Arduino IDE のシリアルモニタ、Tera Term など) が COM ポートを開いていると、
書き込みに失敗する。そのときは、それらを閉じる。

## PC とボードが通信するレッスン (comm_*)

`comm_*` フォルダには、ボード側 (`board/`) と PC 側 (`pc/`) のプログラムが入っている。
共通の約束 (命令の文字列) は `protocol.h` に書いてあり、どちらも同じファイルを読む。

1. **ボード側**: 構成を `SEA0004T (ATmega328P)` にして、`upload_comm_1_board` をビルドする (書き込み)
2. **PC 側**: 構成を **`PC (Windows, MSVC)`** に切り替えて、`comm_1_pc` を実行する
   (VS のツールバーで、スタートアップ項目に `comm_1_pc.exe` を選び、`Ctrl+F5`)
3. 実行中の PC プログラムが COM ポートを使っているので、**書き込みの前に、PC プログラムを終了する**

| フォルダ | 内容 |
|---|---|
| `comm_1` | PC から LED を操作する (`LED ON` / `LED OFF`) |
| `comm_2` | PC からセンサの値を読む (`GET POT` → `POT 355`) |

### PC 側の共用ライブラリ (`pc_lib/uart_helper.h`)

```c
UartStream uart;
open_uart_stream_sea0004t(&uart, 115200);   // SEA0004T を自動で探して開く (1=成功, 0=失敗)
uart_wait_line(&uart, "READY", 5000);       // ボードの起動を待つ
fprintf(uart.out, "LED ON\n");              // 送る (fflush は不要)
uart_fgets(line, sizeof line, &uart);       // 1 行受け取る (時間切れなら NULL)
close_uart_stream(&uart);
```

- 読み取り用 (`uart.in`) と書き込み用 (`uart.out`) は、別々の `FILE*`。
- ポートを開くと、ボードが再起動する。必ず `uart_wait_line(..., "READY", ...)` で起動を待ってから送る。
- 受信が 1 秒 (既定) 途切れると、`uart_fgets` は `NULL` を返す。`uart_set_read_timeout` で変えられる。
- USB シリアルの VID/PID は `uart_helper.h` の `SEA0004T_VID` / `SEA0004T_PID`。
  見つからないときは、デバイスマネージャーの「詳細」→「ハードウェア ID」で確かめる。
- ボード側は、`uart_init()` のあと、`printf` で送り、`fgets(buf, n, stdin)` で 1 行受け取れる。
  1 行は改行まで。バッファより長い行は、途中で区切って受け取る。

## 課題用のフォルダを作る (サンプルのコピー)

1. 元にしたいフォルダ (例: `lesson_05`) をコピーして貼り付け、名前を **`work_` で始まる半角英数字**に変える
   (例: `work_kadai1`)。VS のフォルダービューでも、エクスプローラーでもよい。
   貼り付けた直後の名前 (`lesson_05 - コピー` など) は、日本語と空白を含むので、**必ず付け替える**
2. VS が CMake を再構成する (出力ウィンドウに「CMake の生成が完了しました」と出る)
3. ターゲット `work_kadai1` と `upload_work_kadai1` が現れる。`main.c` を編集して、ビルドと書き込みをする

- `CMakeLists.txt` は、**コピーしたままで変更しなくてよい** (中身は `add_avr_lesson_auto()` の 1 行だけ)。
  ターゲット名はフォルダの名前になり、フォルダ内の `.c` ファイルはすべてビルドされる
- フォルダ名は、`lesson_` か `work_` で始めて、半角の英数字と `_` だけにする。
  それ以外の名前や、`CMakeLists.txt` がないフォルダは、警告が出て無視される

## レッスン一覧

「授業ノート」は [`lectures/`](lectures/) の PDF、「サンプル」はそのレッスンのコードのフォルダです。
「Elecrow」は、元にした Elecrow 公式レッスンの番号です。

### 準備: 概要と開発環境導入

| lesson | 内容 | Elecrow | 授業ノート | サンプル |
|---|---|---|---|---|
| - | SEA0004T キットの説明 | - | [PDF](<lectures/概要と開発環境導入/SEA0004Tキットの説明.pdf>) | - |
| - | キットのマイコン ATmega328P の操作 | - | [PDF](<lectures/概要と開発環境導入/キットのマイコンATmega328Pの操作.pdf>) | - |
| - | Visual Studio の導入 | - | [PDF](<lectures/概要と開発環境導入/Visual Studioの導入.pdf>) | - |
| 00 | マイコン開発環境のインストール | - | [PDF](<lectures/概要と開発環境導入/マイコン開発環境のインストール.pdf>) | [コード](lesson_00/) |

### 第 1 回: マイコンの基本操作

| lesson | 内容 | Elecrow | 授業ノート | サンプル |
|---|---|---|---|---|
| 01 | LED の点滅 | L_1 | [PDF](<lectures/第１回　マイコンの基本操作/レッスン 01 LEDを点滅させよう.pdf>) | [コード](lesson_01/) / [レジスタ版](lesson_01_reg/) |
| 02 | ボタンで LED | L_2 | [PDF](<lectures/第１回　マイコンの基本操作/レッスン 0２　スイッチでLEDを制御しよう.pdf>) | [コード](lesson_02/) / [レジスタ版](lesson_02_reg/) |
| 02_1 | ボタンで LED 反転 (チャタリング対策) | - | [PDF](<lectures/第１回　マイコンの基本操作/レッスン 02_1 スイッチでLEDを制御しよう（２）.pdf>) | [コード](lesson_02_1/) |
| 03 | 可変抵抗で LED の明るさ (PWM) | L_3 | [PDF](<lectures/第１回　マイコンの基本操作/レッスン 03 ボリュームでLEDの明るさを変えよう.pdf>) | [コード](lesson_03/) |
| 04 | LCD に文字を表示 | L_4 | [PDF](<lectures/第１回　マイコンの基本操作/レッスン 04 LCD に文字を表示する.pdf>) | [コード](lesson_04/) |

### 第 2 回: センサーとデータの取得

| lesson | 内容 | Elecrow | 授業ノート | サンプル |
|---|---|---|---|---|
| 05 | 土壌水分センサ | L_5 | [PDF](<lectures/第２回　センサーとデータの取得/レッスン05 土壌水分センサの値を LCD に表示する.pdf>) | [コード](lesson_05/) |
| 06 | 照度センサで街灯 | L_6 | [PDF](<lectures/第２回　センサーとデータの取得/レッスン06 暗くなったら LED を点ける街灯.pdf>) | [コード](lesson_06/) |
| 07 | 超音波センサで距離表示 | L_7 | [PDF](<lectures/第２回　センサーとデータの取得/レッスン07 超音波センサで距離を測って表示する.pdf>) | [コード](lesson_07/) |
| 08 | 障害物が近いとリレーと LED | L_8 | [PDF](<lectures/第２回　センサーとデータの取得/レッスン08 障害物が近づいたらリレーと LED を動かす.pdf>) | [コード](lesson_08/) |
| 09 | 水やりのお知らせ | L_9 | [PDF](<lectures/第２回　センサーとデータの取得/レッスン09 水やりのお知らせ.pdf>) | [コード](lesson_09/) |

### 第 3 回: 測定値による自動制御

| lesson | 内容 | Elecrow | 授業ノート | サンプル |
|---|---|---|---|---|
| 10 | 明るさ表示 | L_10 | [PDF](<lectures/第３回　測定値による自動制御/レッスン10 ボリュームの値を LCD に表示し、LED の明るさも変える.pdf>) | [コード](lesson_10/) |
| 11 | 温湿度の表示 | L_11 | [PDF](<lectures/第３回　測定値による自動制御/レッスン11 温度と湿度を測って表示する.pdf>) | [コード](lesson_11/) |
| 12 | サーボモータ | L_12 | [PDF](<lectures/第３回　測定値による自動制御/レッスン12 サーボモータを 0〜180 度に往復させる.pdf>) | [コード](lesson_12/) |
| 13 | リモコンで LED (タイマ割り込み) | L_13 | [PDF](<lectures/第３回　測定値による自動制御/レッスン13 リモコンで LED を操作する.pdf>) | [コード](lesson_13/) |
| 14 | 気温と湿度のお知らせ | L_14 | [PDF](<lectures/第３回　測定値による自動制御/レッスン14 気温と湿度のお知らせ.pdf>) | [コード](lesson_14/) |

### 第 4 回: 割り込みと外部入力

| lesson | 内容 | Elecrow | 授業ノート | サンプル |
|---|---|---|---|---|
| 15 | リモコンでサーボの角度 | L_15 | [PDF](<lectures/第４回　割り込みと外部入力/レッスン15 リモコンでサーボの角度を決める.pdf>) | [コード](lesson_15/) |
| 16 | 自動ドア | L_16 | [PDF](<lectures/第４回　割り込みと外部入力/レッスン16 自動ドア.pdf>) | [コード](lesson_16/) |
| 17 | 人感センサ | L_17 | [PDF](<lectures/第４回　割り込みと外部入力/レッスン17 人感センサで LED を点ける.pdf>) | [コード](lesson_17/) |
| 18 | 音センサでブザー | L_18 | [PDF](<lectures/第４回　割り込みと外部入力/レッスン18 音を検知したらブザーを鳴らす.pdf>) | [コード](lesson_18/) |
| 19 | 加速度センサ | L_19 | [PDF](<lectures/第４回　割り込みと外部入力/レッスン19 加速度センサの値を LCD に表示する.pdf>) | [コード](lesson_19/) |

### 第 5 回: 組込みシステムの総合演習

| lesson | 内容 | Elecrow | 授業ノート | サンプル |
|---|---|---|---|---|
| 20 | 廊下の照明 | L_20 | [PDF](<lectures/第５回　組込みシステムの総合演習/レッスン20 廊下の照明.pdf>) | [コード](lesson_20/) |
| 21 | リモコンの電卓 | L_21 | [PDF](<lectures/第５回　組込みシステムの総合演習/レッスン21 リモコンの電卓.pdf>) | [コード](lesson_21/) |
| comm_1 | PC から LED を操作 (PC ↔ ボード通信) | - | [PDF](<lectures/第５回　組込みシステムの総合演習/レッスン comm_1 PC からボードの LED を操作する.pdf>) | [コード](comm_1/) |
| comm_2 | PC からセンサの値を読む (PC ↔ ボード通信) | - | [PDF](<lectures/第５回　組込みシステムの総合演習/レッスン comm_2 PC からセンサの値を読む.pdf>) | [コード](comm_2/) |

### 第 6 回: Windows GUI

PC 側の Windows プログラム (`windows_gui/` の下) です。
`board/` を持つもの (`lesson_gui_04` 系) は、`comm_*` と同じく、ボード側を書き込んでから PC 側を実行します。

| lesson | 内容 | 授業ノート | サンプル |
|---|---|---|---|
| gui_01 | 結果をウィンドウに表示する | [PDF](<lectures/第６回 Windows GUI/Lesson 1　結果をウィンドウに表示する.pdf>) | [コード](windows_gui/lesson_gui_01/) / [01_1](windows_gui/lesson_gui_01_1/) |
| gui_02 | ウィンドウから文字列を入力する | [PDF](<lectures/第６回 Windows GUI/Lesson 2　ウィンドウから文字列を入力する.pdf>) | [コード](windows_gui/lesson_gui_02/) |
| gui_03 | ボタンを使った GUI プログラム | [PDF](<lectures/第６回 Windows GUI/Lesson 3　ボタンを使ったGUIプログラム.pdf>) | [コード](windows_gui/lesson_gui_03/) / [03_1](windows_gui/lesson_gui_03_1/) |
| gui_04 | GUI プログラムとマイコンの連携 (ボタンで LED を ON/OFF) | [PDF](<lectures/第６回 Windows GUI/Lesson 4　GUIプログラムとマイコンの連携.pdf>) | [コード](windows_gui/lesson_gui_04/) |
| gui_04_0 | メッセージ待ちで止まる | (gui_04 に同じ) | [コード](windows_gui/lesson_gui_04_0/) |
| gui_04_1 | 入力ボックスのメッセージを LCD に表示 | (gui_04 に同じ) | [コード](windows_gui/lesson_gui_04_1/) |
| gui_04_2 | センサーを選んで、ボードに問い合わせる | (gui_04 に同じ) | [コード](windows_gui/lesson_gui_04_2/) |
| gui_04_3 | センサーデータをグラフ化 (ボタンで ON/OFF) | (gui_04 に同じ) | [コード](windows_gui/lesson_gui_04_3/) |

## bsp (ボード用ライブラリ) の構成

| ファイル | 役割 | 使うハード |
|---|---|---|
| `sea0004t.h/.c` | ピン定義、LED・ボタン・リレー・人感センサ | GPIO |
| `sea_time` | `time_millis()` / `time_micros()` / `delay_ms()` | Timer0 |
| `sea_uart` | `printf` で送信、`fgets(..., stdin)` で受信 (115200bps) | UART |
| `sea_adc` | アナログ入力 | ADC |
| `sea_pwm` | LED の明るさ (D10) | Timer1 |
| `sea_servo` | サーボ (D9) | Timer1 |
| `sea_tone` | ブザー (D3) | Timer2 |
| `sea_i2c` | I2C マスタ | TWI |
| `sea_lcd` | 16x2 LCD (I2C 経由) | - |
| `sea_bh1750` / `sea_dht20` / `sea_lsm6ds3` | 照度・温湿度・加速度 | I2C |
| `sea_hcsr04` | 超音波距離センサ | GPIO + Timer0 |
| `sea_ir` | 赤外線リモコン (NEC 方式) | INT0 + Timer0 |

Timer1 は `sea_pwm` と `sea_servo` で共用するため、同じプログラムでは同時に使えません。

## 注意

- ピン割り当ては Elecrow 公式マニュアルとサンプルコードに基づいています。
- 小数は使わず、整数 (10 倍や 100 倍した値) で扱っています。

## License

Unless otherwise noted, the seminar materials (PDF documents, examples, and supplementary materials) are licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** license.

Copyright © 2026 Naohiko Shimizu <nshimizu@ip-arch.jp>.

You are free to share and adapt these materials, provided that:

- Appropriate credit is given to the original author.
- The materials are not used for commercial purposes.
- Adaptations are distributed under the same license.

License details: https://creativecommons.org/licenses/by-nc-sa/4.0/

Source: https://github.com/ip-arch/C-Seminar-for-SEA0004T
