# arduino-tca9536

I2C接続の4ビットI/Oエキスパンダ TCA9536 をArduinoから使うためのライブラリです。Leafonyでは [AC07 LoRa Mary](https://docs.leafony.com/leaf/communication/ac07/) のLoRaモジュールの制御ピン（リセットなど）を操作するために使います。

Arduino library for the TCA9536 4-bit I2C I/O expander. On Leafony it drives the control pins of the LoRa module on the [AC07 LoRa Mary](https://docs.leafony.com/en/leaf/communication/ac07/) leaf.

## インストール

**PlatformIO**：`platformio.ini` に追加します。

```ini
lib_deps =
  https://github.com/Leafony/arduino-tca9536
```

**Arduino IDE**：このリポジトリをZIPでダウンロードし、スケッチ → ライブラリをインクルード → .ZIP形式のライブラリをインストール... から追加します。

## 使い方

```cpp
#include <Wire.h>
#include <TCA9536.h>

TCA9536 io(TCA9536_Address_t::TCA9536_ADDRESS);

void setup() {
  Wire.begin();
  if (!io.begin()) {
    // TCA9536が見つからない
    while (1);
  }
  io.pinMode(0, OUTPUT);
  io.write(0, HIGH);
}

void loop() {}
```

## 主な関数

| 関数 | 内容 |
| --- | --- |
| `begin(TwoWire &wirePort = Wire)` | 通信を開始し、デバイスの応答を確認する |
| `isConnected()` | デバイスが応答するか確認する |
| `pinMode(pin, mode)` | ピン（0〜3）を `INPUT` / `OUTPUT` に設定する |
| `digitalWrite(pin, value)` / `write(pin, value)` | ピンを `HIGH` / `LOW` にする |
| `digitalRead(pin)` / `read(pin)` | ピンの状態を読む |
| `readReg()` | 入力レジスタ（4ビット）をまとめて読む |
| `invert(pin)` / `revert(pin)` | 読み取り時の論理反転を設定・解除する |
| `disablePullUp(flag)` | 内蔵プルアップを無効にする |
| `setDebugStream(Stream &)` | デバッグ出力先を設定する |

I2Cアドレスは `TCA9536_ADDRESS`（0x41）のほか、`TCA9536A_ADDRESS`（0x40）・`TCA9536B_ADDRESS`（0x43）・`TCA9536C_ADDRESS`（0x42）を選べます。

LoRa通信のサンプルは [STM32 LoRa メッセージ通信](https://docs.leafony.com/examples/advanced/stm32-mcu/stm32/stm32_lora_tx/) を参照してください。

## お問い合わせ

質問や不具合の報告は [Leafony Docsの質問フォーム](https://docs.leafony.com/questions/ask/) からお寄せください。
