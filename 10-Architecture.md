# FlexHAL アーキテクチャ設計

## 目次

1. [基本アーキテクチャ](#基本アーキテクチャ)
   - [4層構造](#4層構造)
   - [抽象化レイヤーの設計方針](#抽象化レイヤーの設計方針)

2. [名前空間階層構造](#名前空間階層構造)
   - [トップレベル名前空間](#トップレベル名前空間)
   - [hardware名前空間](#hardware名前空間)
   - [framework名前空間](#framework名前空間)
   - [rtos名前空間](#rtos名前空間)

3. [エイリアス設計](#エイリアス設計)
   - [長い階層へのエイリアス](#長い階層へのエイリアス)
   - [使用例](#使用例)

4. [将来の拡張性](#将来の拡張性)
   - [追加予定の階層](#追加予定の階層)
   - [拡張ポイント](#拡張ポイント)

## 基本アーキテクチャ

### 4層構造

FlexHALは以下の4つの主要レイヤーで構成されています：

1. **汎用部** - プラットフォームに依存しない共通機能
2. **プラットフォーム部** - 特定のハードウェアに依存する実装
3. **フレームワーク部** - Arduino等の特定フレームワークとの連携
4. **RTOS部** - FreeRTOS等のRTOSとの連携

### 抽象化レイヤーの設計方針

- 抽象化によるオーバーヘッドを避けるため、「抽象化されないネイティブ実装API」も用意
- 抽象化されないネイティブ実装関数を呼び出すための、抽象化されたラッパークラスも用意

## 名前空間階層構造

### トップレベル名前空間

```cpp
namespace flexhal {
  // 公開API分類
  namespace gpio { /* ... */ }
  namespace bus { /* ... */ }
  namespace util { /* ... */ }
  namespace hardware { /* ... */ }
  namespace framework { /* ... */ }
  namespace rtos { /* ... */ }
}
```

### hardware名前空間

```cpp
namespace flexhal::hardware {
  namespace arch {  // CPUアーキテクチャ階層
    namespace arm { /* ... */ }
    namespace riscv { /* ... */ }
    namespace xtensa { /* ... */ }
  }
  
  namespace chip {  // 具体的なチップ階層
    namespace espressif { /* ... */ }
    namespace stmicro { /* ... */ }
    namespace microchip { /* ... */ }
  }
  
  namespace board {  // ボード階層
    namespace arduino { /* ... */ }
    namespace m5stack { /* ... */ }
  }
}
```

### framework名前空間

```cpp
namespace flexhal::framework {
  namespace arduino { /* ... */ }
  namespace esp_idf { /* ... */ }
  namespace cmsis { /* ... */ }
}
```

### rtos名前空間

```cpp
namespace flexhal::rtos {
  namespace freertos { /* ... */ }
  namespace zephyr { /* ... */ }
}
```

## エイリアス設計

### 長い階層へのエイリアス

長い階層構造へのアクセスを簡略化するため、エイリアスを提供します：

```cpp
namespace flexhal {
  // ESP32S3へのエイリアス
  namespace esp32s3 = hardware::chip::espressif::esp32::esp32s3;
  
  // STM32F4へのエイリアス
  namespace stm32f4 = hardware::chip::stmicro::stm32::stm32f::stm32f4;
}
```

### 使用例

```cpp
// 完全修飾名を使用
flexhal::hardware::chip::espressif::esp32::esp32s3::gpio::configure(pin, mode);

// エイリアスを使用
flexhal::esp32s3::gpio::configure(pin, mode);
```

## 将来の拡張性

### 追加予定の階層

- **peripheral** - 外部接続デバイス（ディスプレイ、センサーなど）
- **interface** - 物理通信インターフェース（USB、Ethernetなど）
- **accelerator** - 専用ハードウェア機能（暗号化エンジンなど）

---

*最終更新: 2025-04-01*
