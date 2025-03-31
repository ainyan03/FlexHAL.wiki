# FlexHAL 設計アプローチ 🧩

**重要なお知らせ**: FlexHALはlovyan03によるAIを活用した開発の実験を兼ねたプロジェクトです。現時点では、プルリクエストなどのコントリビュートは受け付けていません。

このページでは、FlexHALプロジェクトの設計アプローチについて詳しく説明します。

## インターフェースベースの設計 📝

FlexHALは、共通インターフェース（IGPIO, ISPI, II2Cなど）から派生した複数の実装型を提供します。これにより、ユーザーは用途に応じて最適な実装を選択できます。

### 共通インターフェース

各機能は抽象インターフェースクラスとして定義されます：

```cpp
// 基本的なGPIOインターフェース
class IGPIO {
public:
    virtual ~IGPIO() = default;
    
    // 基本的なGPIO操作
    virtual void pinMode(uint8_t pin, PinMode mode) = 0;
    virtual void digitalWrite(uint8_t pin, PinLevel level) = 0;
    virtual PinLevel digitalRead(uint8_t pin) = 0;
    
    // 上級者向け機能
    virtual bool configurePin(uint8_t pin, const PinConfig& config) = 0;
    virtual bool registerInterrupt(uint8_t pin, InterruptMode mode, InterruptCallback callback) = 0;
    // その他の機能...
};
```

### 複数の実装型

各インターフェースに対して複数の実装を提供します：

- **Arduinoベース実装**: Arduinoの関数を使った実装
- **ESP-IDFベース実装**: ESP-IDFのドライバを使った実装
- **レジスタ直接操作実装**: 高速なレジスタ直接操作による実装
- **ユーザー独自実装**: ユーザーが独自に作成できる実装

## ファクトリーパターンの活用 🏭

実装の選択にはファクトリーパターンを採用し、ユーザーが実装の詳細を知らなくても適切な実装を選択できるようにします。

```cpp
class GPIOFactory {
public:
    static IGPIO* create() {
        // 環境に応じて最適な実装を返す
        #ifdef ESP32
            return new ESP_IDFGPIO();
        #elif defined(ARDUINO)
            return new ArduinoGPIO();
        #elif defined(DESKTOP)
            return new SDLGPIO();
        #else
            return new DefaultGPIO();
        #endif
    }
    
    // 特定の実装を明示的に選択する場合
    static IGPIO* createESP_IDFGPIO() {
        return new ESP_IDFGPIO();
    }
    
    static IGPIO* createArduinoGPIO() {
        return new ArduinoGPIO();
    }
    
    // その他の実装...
};
```

## 使用例 💡

```cpp
// 自動選択（環境に最適な実装を使用）
IGPIO* gpio = GPIOFactory::create();

// 明示的に実装を選択
IGPIO* fastGpio = GPIOFactory::createRegisterGPIO();  // 高速な実装を使用

// 共通インターフェースで操作
gpio->pinMode(13, OUTPUT);
gpio->digitalWrite(13, HIGH);

// 上級者向け機能も同じインターフェースから
PinConfig config;
config.setDriveStrength(DriveStrength::STRONG);
config.setPullUp(PullUp::ENABLED);
gpio->configurePin(13, config);
```

## 全機能への一貫した適用 🔄

このインターフェースベースの設計パターンは、GPIO以外の全ての機能（SPI, I2C, UART, タイマーなど）にも一貫して適用されます。これにより、学習コストが低減され、コードの再利用性が高まります。

---

*最終更新: 2025-03-31*
