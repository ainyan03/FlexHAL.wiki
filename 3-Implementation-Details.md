# FlexHAL 実装詳細

## 目次

1. [環境検出メカニズム](#環境検出メカニズム)
   - [__detect.hの役割](#__detect.hの役割)
   - [__include.hの役割](#__include.hの役割)
   - [実装例](#環境検出の実装例)

2. [優先度の高い要件](#優先度の高い要件)
   - [エラー処理](#エラー処理)
   - [ログ出力](#ログ出力)
   - [GPIO関連インターフェース](#GPIO関連インターフェース)
   - [Arduino実装](#Arduino実装)
   - [エミュレーション実装](#エミュレーション実装)

3. [データ入出力抽象化](#データ入出力抽象化)
   - [基底インターフェース](#基底インターフェース)
   - [連結可能なデータパイプライン](#連結可能なデータパイプライン)
   - [同期・非同期処理](#同期・非同期処理)

4. [通信バス実装](#通信バス実装)
   - [SPI実装](#SPI実装)
   - [I2C実装](#I2C実装)
   - [UART実装](#UART実装)
   - [実装の優先順位](#実装の優先順位)

5. [プラットフォーム固有実装](#プラットフォーム固有実装)
   - [ESP32シリーズ](#ESP32シリーズ)
   - [STM32シリーズ](#STM32シリーズ)
   - [Raspberry Piシリーズ](#Raspberry-Piシリーズ)
   - [SAMDシリーズ](#SAMDシリーズ)

6. [将来的な拡張要件](#将来的な拡張要件)
   - [Cラッパー](#Cラッパー)
   - [追加プラットフォーム](#追加プラットフォーム)

## 環境検出メカニズム

FlexHALは複数のプラットフォーム、フレームワーク、RTOSに対応するため、コンパイル時に自動的に環境を検出する仕組みを実装します。この検出は主に`__detect.h`と`__include.h`の2種類のヘッダファイルを使用して実現します。

### __detect.hの役割

`__detect.h`は各フォルダに配置され、以下の役割を持ちます：

- 親フォルダの`__detect.h`を最初にインクルードする
- 所属するフォルダ階層がビルド環境に必要かどうかを検出するマクロを定義する
- 検出結果は必ず0または1の値を持つマクロとして定義する
- ユーザーがコンパイラオプションで事前に定義している場合はそれを尊重する

検出には以下のような方法を使用します：
- ビルド環境固有のマクロ（`defined(ARDUINO)`、`defined(ESP32)`など）
- ヘッダファイルの存在確認（`__has_include(<freertos/FreeRTOS.h>)`など）

検出結果は`FLEXHAL_DETECT_*階層名*`という形式のマクロに格納されます。例えば：
- `FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF`
- `FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF_ESP32`
- `FLEXHAL_DETECT_FRAMEWORK_ARDUINO`

### __include.hの役割

`__include.h`は各フォルダに配置され、以下の役割を持ちます：

- 同じフォルダ内の`__detect.h`をインクルードする
- 検出結果に基づいて、必要なヘッダファイルのみをインクルードする
- 検出に成功した場合のみ、サブフォルダの`__include.h`をインクルードする

この仕組みにより、ビルド環境に関連するコードのみがコンパイルされ、不要なコードは除外されます。

### 環境検出の実装例

#### 例1: Espressifチップの検出（/FlexHAL/src/flexhal/hardware/chip/espressif/__detect.h）

```cpp
#include "../\_\_detect.h"

#ifndef FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF
 #if defined(ESP_PLATFORM)
  #define FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF 1
 #else
  #define FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF 0
 #endif
#endif
```

#### 例2: ESP32チップの検出（/FlexHAL/src/flexhal/hardware/chip/espressif/esp32/__detect.h）

```cpp
#if __has_include("../__detect.h")
 #include "../\_\_detect.h"
#endif

#ifndef FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF_ESP32
 #if FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF   // 検出結果
  #if __has_include(<sdkconfig.h>)
   #include <sdkconfig.h>
  #endif
  #if defined(ESP32) || defined(CONFIG_IDF_TARGET)
   #define FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF_ESP32 1
  #endif
 #endif
#endif

#ifndef FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF_ESP32
 #define FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF_ESP32 0
#endif
```

#### 例3: ESP32-S3チップの検出（/FlexHAL/src/flexhal/hardware/chip/espressif/esp32/esp32s3/__detect.h）

```cpp
#if __has_include("../__detect.h")
 #include "../\_\_detect.h"
#endif

#ifndef FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF_ESP32_ESP32S3
 #if FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF_ESP32   // 検出結果
  #if defined(CONFIG_IDF_TARGET_ESP32S3)
   #define FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF_ESP32_ESP32S3 1
  #endif
 #endif
#endif

#ifndef FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF_ESP32_ESP32S3
 #define FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF_ESP32_ESP32S3 0
#endif
```

#### 例4: インクルード制御（/FlexHAL/src/flexhal/hardware/chip/espressif/__include.h）

```cpp
#if __has_include("__detect.h")
 #include "__detect.h"
#endif

#if FLEXHAL_DETECT_HARDWARE_CHIP_ESPRESSIF   // 検出結果
 #include "espressif_common.h"    // Espressif共通のAPIヘッダ
 #include "esp8266/__include.h"   // ESP8266のインクルード
 #include "esp32/__include.h"     // ESP32のインクルード
#endif
```

## 優先度の高い要件

### エラー処理

FlexHALは組み込み環境での使用を考慮し、例外処理ではなくエラーコードを使用します：

```cpp
// エラーコードの例
namespace flexhal::error {
  enum class ErrorCode {
    Success = 0,
    InvalidParameter,
    NotInitialized,
    AlreadyInitialized,
    NotSupported,
    HardwareError,
    Timeout,
    // 他のエラーコード...
  };
  
  // エラー情報を保持するクラス
  class Error {
  public:
    Error(ErrorCode code = ErrorCode::Success, const char* message = nullptr);
    ErrorCode code() const;
    const char* message() const;
    bool isSuccess() const;
  };
}
```

### ログ出力

ログ出力用のクラスを提供します：

```cpp
namespace flexhal::util {
  class Logger {
  public:
    enum class Level {
      None,
      Error,
      Warning,
      Info,
      Debug,
      Verbose
    };
    
    static Logger& instance();
    void setLevel(Level level);
    void log(Level level, const char* format, ...);
    
    // ショートカット関数
    void error(const char* format, ...);
    void warning(const char* format, ...);
    void info(const char* format, ...);
    void debug(const char* format, ...);
    void verbose(const char* format, ...);
  };
}
```

### GPIO関連インターフェース

GPIOとピンのインターフェースを提供します：

```cpp
// GPIOインターフェース
class IGPIO {
public:
  virtual ~IGPIO() = default;
  virtual void pinMode(uint8_t pin, int mode) = 0;
  virtual void digitalWrite(uint8_t pin, int level) = 0;
  virtual int digitalRead(uint8_t pin) = 0;
  virtual int analogRead(uint8_t pin) = 0;
  virtual void analogWrite(uint8_t pin, int value) = 0;
  
  // ピンインターフェースを取得
  virtual std::unique_ptr<IPin> getPin(uint8_t pin) = 0;
};

// ピンインターフェース
class IPin {
public:
  virtual ~IPin() = default;
  virtual void setMode(int mode) = 0;
  virtual void write(int level) = 0;
  virtual int read() = 0;
  virtual int analogRead() = 0;
  virtual void analogWrite(int value) = 0;
};
```

## データ入出力抽象化

### 基底インターフェース

データの入出力を抽象化する基底インターフェースを提供します：

```cpp
// データ出力インターフェース
class IDataOutput {
public:
  virtual ~IDataOutput() = default;
  virtual Error write(const uint8_t* data, size_t size) = 0;
  virtual Error writeAsync(const uint8_t* data, size_t size, std::function<void(Error)> callback) = 0;
};

// データ入力インターフェース
class IDataInput {
public:
  virtual ~IDataInput() = default;
  virtual Error read(uint8_t* buffer, size_t size, size_t* bytesRead) = 0;
  virtual Error readAsync(uint8_t* buffer, size_t size, std::function<void(Error, size_t)> callback) = 0;
};

// データ入出力インターフェース
class IDataIO : public IDataInput, public IDataOutput {
public:
  virtual ~IDataIO() = default;
};
```

### 連結可能なデータパイプライン

データ入出力の基底インターフェースを連結できる機能を提供します：

```cpp
// データパイプラインクラス
class DataPipeline : public IDataIO {
public:
  // パイプラインにデータ変換器を追加
  void addTransformer(std::shared_ptr<IDataIO> transformer);
  
  // IDataOutputの実装
  Error write(const uint8_t* data, size_t size) override;
  Error writeAsync(const uint8_t* data, size_t size, std::function<void(Error)> callback) override;
  
  // IDataInputの実装
  Error read(uint8_t* buffer, size_t size, size_t* bytesRead) override;
  Error readAsync(uint8_t* buffer, size_t size, std::function<void(Error, size_t)> callback) override;
  
 private:
  std::vector<std::shared_ptr<IDataIO>> transformers_;
};
```

## プラットフォーム固有実装

### ESP32シリーズ

ESP32シリーズの実装例：

```cpp
namespace flexhal::hardware::chip::espressif::esp32 {
  // ESP32シリーズ共通のGPIO実装
  class ESP32GPIO : public IGPIO {
  public:
    ESP32GPIO();
    ~ESP32GPIO() override;
    
    void pinMode(uint8_t pin, int mode) override;
    void digitalWrite(uint8_t pin, int level) override;
    int digitalRead(uint8_t pin) override;
    int analogRead(uint8_t pin) override;
    void analogWrite(uint8_t pin, int value) override;
    
    std::unique_ptr<IPin> getPin(uint8_t pin) override;
  };
  
  // ESP32シリーズ固有のピン実装
  class ESP32Pin : public IPin {
  public:
    ESP32Pin(uint8_t pin);
    ~ESP32Pin() override;
    
    void setMode(int mode) override;
    void write(int level) override;
    int read() override;
    int analogRead() override;
    void analogWrite(int value) override;
    
  private:
    uint8_t pin_;
  };
}
```

## 将来的な拡張要件

### Cラッパー

将来的なC言語ラッパーの設計方針：

- C++インターフェースをラップするC言語APIを提供
- ハンドルベースのインターフェースでオブジェクト指向をシミュレート
- 初期リリースでは実装せず、将来的な拡張として位置づけ

---

*最終更新: 2025-04-01*
