# SEA0004T C言語組込みプログラミングセミナー

Elecrow SEA0004T（ATmega328P）を題材に、Arduino IDEやArduinoライブラリに頼らず、C言語でマイコンを制御するための教材・サンプルプログラムです。

Elecrow公式の21レッスン（Arduino用サンプル）を、AVR-GCCを使ったC言語のプログラムに書き直しています。GPIO、タイマ、PWM、ADC、UART、I2C、各種センサーの制御から、Windows PCとのシリアル通信、Windows GUIアプリケーションとの連携まで、段階的に学びます。

## 教材の構成

- `lectures/`：授業ノート（PDF）
- `lesson_00/` ～ `lesson_21/`：マイコン側のサンプルプログラム
- `comm_1/`, `comm_2/`：PCとマイコンのシリアル通信サンプル
- `windows_gui/`：Windows GUIアプリケーションのサンプル
- `bsp/`：SEA0004T用ボードサポートライブラリ
- `pc_lib/`：PC側のUART通信ライブラリ
- `tools/`：書き込みツールなど

## 授業ノートとサンプルプログラム

各PDFリンクから授業ノートを開けます。サンプル欄のリンクから、対応するプログラムのフォルダーを参照してください。

### 準備：概要と開発環境導入

| 内容 | 授業ノート | サンプルプログラム |
|---|---|---|
| SEA0004Tキットの説明 | [PDF](lectures/概要と開発環境導入/SEA0004Tキットの説明.pdf) | — |
| Visual Studioの導入 | [PDF](lectures/概要と開発環境導入/Visual%20Studioの導入.pdf) | — |
| キットのマイコンATmega328Pの操作 | [PDF](lectures/概要と開発環境導入/キットのマイコンATmega328Pの操作.pdf) | — |
| マイコン開発環境のインストール（Lesson 00） | [PDF](lectures/概要と開発環境導入/マイコン開発環境のインストール.pdf) | [`lesson_00/`](lesson_00/) |

### 第1回：マイコンの基本操作

| Lesson | 内容 | 授業ノート | サンプルプログラム |
|---:|---|---|---|
| 01 | LEDを点滅させよう | [PDF](lectures/第１回　マイコンの基本操作/レッスン%2001%20LEDを点滅させよう.pdf) | [`lesson_01/`](lesson_01/) |
| 02 | スイッチでLEDを制御しよう | [PDF](lectures/第１回　マイコンの基本操作/レッスン%200２　スイッチでLEDを制御しよう.pdf) | [`lesson_02/`](lesson_02/) |
| 02_1 | スイッチでLEDを制御しよう（反転） | [PDF](lectures/第１回　マイコンの基本操作/レッスン%2002_1%20スイッチでLEDを制御しよう（２）.pdf) | [`lesson_02_1/`](lesson_02_1/) |
| 03 | ボリュームでLEDの明るさを変えよう | [PDF](lectures/第１回　マイコンの基本操作/レッスン%2003%20ボリュームでLEDの明るさを変えよう.pdf) | [`lesson_03/`](lesson_03/) |
| 04 | LCDに文字を表示する | [PDF](lectures/第１回　マイコンの基本操作/レッスン%2004%20LCD%20に文字を表示する.pdf) | [`lesson_04/`](lesson_04/) |

### 第2回：センサーとデータの取得

| Lesson | 内容 | 授業ノート | サンプルプログラム |
|---:|---|---|---|
| 05 | 土壌水分センサの値をLCDに表示する | [PDF](lectures/第２回　センサーとデータの取得/レッスン05%20土壌水分センサの値を%20LCD%20に表示する.pdf) | [`lesson_05/`](lesson_05/) |
| 06 | 暗くなったらLEDを点ける街灯 | [PDF](lectures/第２回　センサーとデータの取得/レッスン06%20暗くなったら%20LED%20を点ける街灯.pdf) | [`lesson_06/`](lesson_06/) |
| 07 | 超音波センサで距離を測って表示する | [PDF](lectures/第２回　センサーとデータの取得/レッスン07%20超音波センサで距離を測って表示する.pdf) | [`lesson_07/`](lesson_07/) |
| 08 | 障害物が近づいたらリレーとLEDを動かす | [PDF](lectures/第２回　センサーとデータの取得/レッスン08%20障害物が近づいたらリレーと%20LED%20を動かす.pdf) | [`lesson_08/`](lesson_08/) |
| 09 | 水やりのお知らせ | [PDF](lectures/第２回　センサーとデータの取得/レッスン09%20水やりのお知らせ.pdf) | [`lesson_09/`](lesson_09/) |

### 第3回：測定値による自動制御

| Lesson | 内容 | 授業ノート | サンプルプログラム |
|---:|---|---|---|
| 10 | ボリュームの値をLCDに表示し、LEDの明るさも変える | [PDF](lectures/第３回　測定値による自動制御/レッスン10%20ボリュームの値を%20LCD%20に表示し、LED%20の明るさも変える.pdf) | [`lesson_10/`](lesson_10/) |
| 11 | 温度と湿度を測って表示する | [PDF](lectures/第３回　測定値による自動制御/レッスン11%20温度と湿度を測って表示する.pdf) | [`lesson_11/`](lesson_11/) |
| 12 | サーボモータを0〜180度に往復させる | [PDF](lectures/第３回　測定値による自動制御/レッスン12%20サーボモータを%200〜180%20度に往復させる.pdf) | [`lesson_12/`](lesson_12/) |
| 13 | リモコンでLEDを操作する | [PDF](lectures/第３回　測定値による自動制御/レッスン13%20リモコンで%20LED%20を操作する.pdf) | [`lesson_13/`](lesson_13/) |
| 14 | 気温と湿度のお知らせ | [PDF](lectures/第３回　測定値による自動制御/レッスン14%20気温と湿度のお知らせ.pdf) | [`lesson_14/`](lesson_14/) |

### 第4回：割り込みと外部入力

| Lesson | 内容 | 授業ノート | サンプルプログラム |
|---:|---|---|---|
| 15 | リモコンでサーボの角度を決める | [PDF](lectures/第４回　割り込みと外部入力/レッスン15%20リモコンでサーボの角度を決める.pdf) | [`lesson_15/`](lesson_15/) |
| 16 | 自動ドア | [PDF](lectures/第４回　割り込みと外部入力/レッスン16%20自動ドア.pdf) | [`lesson_16/`](lesson_16/) |
| 17 | 人感センサでLEDを点ける | [PDF](lectures/第４回　割り込みと外部入力/レッスン17%20人感センサで%20LED%20を点ける.pdf) | [`lesson_17/`](lesson_17/) |
| 18 | 音を検知したらブザーを鳴らす | [PDF](lectures/第４回　割り込みと外部入力/レッスン18%20音を検知したらブザーを鳴らす.pdf) | [`lesson_18/`](lesson_18/) |
| 19 | 加速度センサの値をLCDに表示する | [PDF](lectures/第４回　割り込みと外部入力/レッスン19%20加速度センサの値を%20LCD%20に表示する.pdf) | [`lesson_19/`](lesson_19/) |

### 第5回：組込みシステムの総合演習

| Lesson | 内容 | 授業ノート | サンプルプログラム |
|---:|---|---|---|
| comm_1 | PCからボードのLEDを操作する | [PDF](lectures/第５回　組込みシステムの総合演習/レッスン%20comm_1%20PC%20からボードの%20LED%20を操作する.pdf) | [`comm_1/`](comm_1/) |
| comm_2 | PCからセンサの値を読む | [PDF](lectures/第５回　組込みシステムの総合演習/レッスン%20comm_2%20PC%20からセンサの値を読む.pdf) | [`comm_2/`](comm_2/) |
| 20 | 廊下の照明 | [PDF](lectures/第５回　組込みシステムの総合演習/レッスン20%20廊下の照明.pdf) | [`lesson_20/`](lesson_20/) |
| 21 | リモコンの電卓 | [PDF](lectures/第５回　組込みシステムの総合演習/レッスン21%20リモコンの電卓.pdf) | [`lesson_21/`](lesson_21/) |

### 第6回：Windows GUI

| Lesson | 内容 | 授業ノート | サンプルプログラム |
|---|---|---|---|
| GUI 1 | 結果をウィンドウに表示する | [PDF](lectures/第６回%20Windows%20GUI/Lesson%201　結果をウィンドウに表示する.pdf) | [`windows_gui/lesson_gui_01/`](windows_gui/lesson_gui_01/) |
| GUI 2 | ウィンドウから文字列を入力する | [PDF](lectures/第６回%20Windows%20GUI/Lesson%202　ウィンドウから文字列を入力する.pdf) | [`windows_gui/lesson_gui_02/`](windows_gui/lesson_gui_02/) |
| GUI 3 | ボタンを使ったGUIプログラム | [PDF](lectures/第６回%20Windows%20GUI/Lesson%203　ボタンを使ったGUIプログラム.pdf) | [`windows_gui/lesson_gui_03/`](windows_gui/lesson_gui_03/) |
| GUI 4 | GUIプログラムとマイコンの連携 | [PDF](lectures/第６回%20Windows%20GUI/Lesson%204　GUIプログラムとマイコンの連携.pdf) | [`windows_gui/lesson_gui_04/`](windows_gui/lesson_gui_04/) |

## 開発環境の準備

### HEXファイルを作る

1. [Microchip AVR 8-bit Toolchain](https://www.microchip.com/en-us/tools-resources/develop/microchip-studio/gcc-compilers)（Windows版）をダウンロードし、`C:\avr8-gnu-toolchain-win32_x86_64` に展開します。別の場所に展開した場合は、`CMakePresets.json` の `AVR_ROOT` を変更してください。
2. Visual Studioで「フォルダーを開く」を選び、このリポジトリのフォルダーを開きます。
3. 構成が `SEA0004T (ATmega328P)` になっていることを確認します。
4. `lesson_00` をビルドします。`out\build\avr\lesson_00\lesson_00.hex` が生成されれば成功です。

### ボードへの書き込み

1. `tools\avrdude\` に `avrdude.exe` と `avrdude.conf` を配置します（Release ZIPには導入済みです）。
2. `CMakePresets.json` の `AVR_PORT` は、既定で `ch340`（デバイス名による検索）です。見つからない場合は、デバイスマネージャーで確認したCOMポート（例：`COM5`）に変更してください。
3. `upload_lesson_N`（Nはレッスン名）ターゲットをビルドします。
4. 書き込みに失敗する場合は、`AVR_BAUD` を `57600` にして試してください。

### printfの出力を見る（シリアルモニタ）

1. `monitor` ターゲットをビルドすると、別のコンソールウィンドウが開き、`printf` の出力が表示されます。
2. 終了するときは、ウィンドウの「×」または `Ctrl+C` を使います。
3. `upload_lesson_N` を実行すると、COMポートを解放するため、開いているモニタは自動的に閉じられます。書き込み後、再び `monitor` をビルドしてください。

`monitor` 以外のプログラム（Arduino IDEのシリアルモニタ、Tera Termなど）がCOMポートを使用していると、書き込みに失敗します。その場合は、該当するプログラムを終了してください。

## PCとボードのシリアル通信（comm_*）

`comm_1/` と `comm_2/` には、ボード側（`board/`）とPC側（`pc/`）のプログラムがあります。通信で使うコマンド文字列などの共通仕様は `protocol.h` に定義されており、両方のプログラムから参照します。

1. **ボード側**：構成を `SEA0004T (ATmega328P)` にして、`upload_comm_1_board` などの書き込みターゲットをビルドします。
2. **PC側**：構成を `PC (Windows, MSVC)` に切り替え、`comm_1_pc` などを実行します。Visual Studioのスタートアップ項目に対象の `.exe` を選び、`Ctrl+F5` で実行します。
3. PC側プログラムがCOMポートを使用している間は、マイコンへの書き込みができません。書き込み前にPC側プログラムを終了してください。

| フォルダー | 内容 |
|---|---|
| `comm_1/` | PCからLEDを操作する（`LED ON` / `LED OFF`） |
| `comm_2/` | PCからセンサの値を読む（`GET POT` → `POT 355`） |

### PC側UARTライブラリ（`pc_lib/uart_helper.h`）

```c
UartStream uart;
open_uart_stream_sea0004t(&uart, 115200);   // SEA0004Tを自動で探して開く（1=成功、0=失敗）
uart_wait_line(&uart, "READY", 5000);       // ボードの起動を待つ
fprintf(uart.out, "LED ON\n");              // 送信（fflushは不要）
uart_fgets(line, sizeof line, &uart);       // 1行受信（タイムアウト時はNULL）
close_uart_stream(&uart);
```

- 読み取り用（`uart.in`）と書き込み用（`uart.out`）は、別々の `FILE*` です。
- ポートを開くとボードが再起動します。`uart_wait_line(..., "READY", ...)` で起動を待ってから送信してください。
- 受信が既定の1秒間途切れると、`uart_fgets` は `NULL` を返します。タイムアウトは `uart_set_read_timeout` で変更できます。
- USBシリアルのVID/PIDは `uart_helper.h` の `SEA0004T_VID` / `SEA0004T_PID` で指定します。見つからない場合は、デバイスマネージャーの「詳細」→「ハードウェアID」を確認してください。
- ボード側では、`uart_init()` の後、`printf` で送信し、`fgets(buf, n, stdin)` で1行受信できます。1行は改行までです。バッファより長い行は途中で区切って受信します。

## 課題用フォルダーの作成（サンプルのコピー）

1. 元にするフォルダー（例：`lesson_05/`）をコピーし、名前を `work_` で始まる半角英数字とアンダースコアの名前に変更します（例：`work_kadai1`）。Visual Studioのフォルダービューでも、エクスプローラーでも構いません。
2. Visual StudioがCMakeを再構成し、出力ウィンドウに「CMakeの生成が完了しました」と表示されることを確認します。
3. `work_kadai1` と `upload_work_kadai1` のターゲットが追加されます。`main.c` を編集して、ビルドと書き込みを行います。

- コピーした `CMakeLists.txt` は、通常は変更不要です（`add_avr_lesson_auto()` の呼び出しだけで構成されます）。
- ターゲット名はフォルダー名になります。フォルダー内の `.c` ファイルがビルド対象です。
- フォルダー名は `lesson_` または `work_` で始め、半角英数字と `_` だけを使ってください。条件に合わない名前や `CMakeLists.txt` がないフォルダーは、警告が出て無視されます。

## bsp（ボード用ライブラリ）

| ファイル／モジュール | 役割 | 使用するハードウェア |
|---|---|---|
| `sea0004t.h/.c` | ピン定義、LED・ボタン・リレー・人感センサ | GPIO |
| `sea_time` | `time_millis()` / `time_micros()` / `delay_ms()` | Timer0 |
| `sea_uart` | `printf` で送信、`fgets(..., stdin)` で受信（115200 bps） | UART |
| `sea_adc` | アナログ入力 | ADC |
| `sea_pwm` | LEDの明るさ（D10） | Timer1 |
| `sea_servo` | サーボ（D9） | Timer1 |
| `sea_tone` | ブザー（D3） | Timer2 |
| `sea_i2c` | I2Cマスタ | TWI |
| `sea_lcd` | 16×2 LCD（I2C経由） | — |
| `sea_bh1750` / `sea_dht20` / `sea_lsm6ds3` | 照度・温湿度・加速度センサ | I2C |
| `sea_hcsr04` | 超音波距離センサ | GPIO + Timer0 |
| `sea_ir` | 赤外線リモコン（NEC方式） | INT0 + Timer0 |

Timer1は `sea_pwm` と `sea_servo` で共用するため、同じプログラム内で同時に使用できません。

## 注意

- ピン割り当てはElecrow公式マニュアルとサンプルコードに基づいています。
- 小数は使わず、整数（10倍や100倍した値）で扱っています。

## ライセンス

ライセンスの詳細は [`LICENSE`](LICENSE) を参照してください。
