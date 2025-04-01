# FlexHAL 設計アプローチ 🧩

**重要なお知らせ**: FlexHALはlovyan03によるAIを活用した開発の実験を兼ねたプロジェクトです。現時点では、プルリクエストなどのコントリビュートは受け付けていません。

このページでは、FlexHALプロジェクトの設計アプローチについて詳しく説明します。

## インターフェースベースの設計 📝

FlexHALは、共通インターフェース（IGPIO, ISPI, II2Cなど）から派生した複数の実装型を提供します。これにより、ユーザーは用途に応じて最適な実装を選択できます。

### 共通インターフェース

各機能は抽象インターフェースクラスとして定義されます：

```cpp
namespace flexhal {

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

} // namespace flexhal
```

### 複数の実装型

各インターフェースに対して複数の実装を提供します：

- **環境依存のない汎用実装**: プラットフォームに依存しない共通実装
- **Arduinoベース実装**: Arduinoの関数を使った実装
- **ESP-IDFベース実装**: ESP-IDFのドライバを使った実装
- **レジスタ直接操作実装**: 高速なレジスタ直接操作による実装
- **ユーザー独自実装**: ユーザーが独自に作成できる実装

## ファクトリーパターンの活用 🏭

実装の選択にはファクトリーパターンを採用し、ユーザーが実装の詳細を知らなくても適切な実装を選択できるようにします。

```cpp
namespace flexhal {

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

} // namespace flexhal
```

## 使用例 💡

```cpp
// 自動選択（環境に最適な実装を使用）
flexhal::IGPIO* gpio = flexhal::GPIOFactory::create();

// 明示的に実装を選択
flexhal::IGPIO* fastGpio = flexhal::GPIOFactory::createRegisterGPIO();  // 高速な実装を使用

// 共通インターフェースで操作
gpio->pinMode(13, flexhal::PinMode::OUTPUT);
gpio->digitalWrite(13, flexhal::PinLevel::HIGH);

// 上級者向け機能も同じインターフェースから
flexhal::PinConfig config;
config.setDriveStrength(flexhal::DriveStrength::STRONG);
config.setPullUp(flexhal::PullUp::ENABLED);
gpio->configurePin(13, config);
```

## 非同期処理のサポート 🔄

FlexHALは非同期処理をサポートし、長時間かかる操作や割り込みベースの操作を効率的に扱えるようにします。

```cpp
namespace flexhal {

// 非同期操作の結果を表すクラス
template<typename T>
class Future {
public:
    // 結果が利用可能かどうかを確認
    bool isReady() const;
    
    // 結果が利用可能になるまで待機
    T get();
    
    // コールバックを設定
    void then(std::function<void(T)> callback);
};

// 非同期I/O操作の例
class AsyncI2C : public II2C {
public:
    // 同期メソッド
    bool write(uint8_t address, const uint8_t* data, size_t length) override;
    
    // 非同期メソッド
    Future<bool> writeAsync(uint8_t address, const uint8_t* data, size_t length);
};

} // namespace flexhal
```

## 全機能への一貫した適用 🔄

このインターフェースベースの設計パターンは、GPIO以外の全ての機能（SPI, I2C, UART, タイマーなど）にも一貫して適用されます。これにより、学習コストが低減され、コードの再利用性が高まります。

## C言語ラッパー（将来的な拡張） 🔄

将来的にC言語からも使用できるようにするため、C++のインターフェースをラップするC言語APIを提供する予定です。

```c
// C言語ラッパーの例（将来的な実装予定）
#ifdef __cplusplus
extern "C" {
#endif

// GPIOハンドル
typedef struct FlexHAL_GPIO_Handle* FlexHAL_GPIO;

// GPIO関数
FlexHAL_GPIO FlexHAL_GPIO_Create(void);
void FlexHAL_GPIO_Destroy(FlexHAL_GPIO gpio);
void FlexHAL_GPIO_PinMode(FlexHAL_GPIO gpio, uint8_t pin, int mode);
void FlexHAL_GPIO_DigitalWrite(FlexHAL_GPIO gpio, uint8_t pin, int level);
int FlexHAL_GPIO_DigitalRead(FlexHAL_GPIO gpio, uint8_t pin);

#ifdef __cplusplus
}
#endif
```

---

*最終更新: 2025-03-31*
