# FlexHAL 開発者ガイド 👩‍💻

**重要なお知らせ**: FlexHALはlovyan03によるAIを活用した開発の実験を兼ねたプロジェクトです。現時点では、プルリクエストなどのコントリビュートは受け付けていません。

このガイドはプロジェクトの開発者向けの内部ドキュメントです。FlexHALの開発に必要な情報をまとめています。

## 開発環境のセットアップ 🛠️

### 必要なツール

- **Git**: バージョン管理システム
- **C++コンパイラ**: C++11以上をサポートするもの
- **各プラットフォームの開発環境**:
  - ESP32: ESP-IDF または Arduino ESP32
  - RP2040: Pico SDK または Arduino RP2040
  - SDL2: デスクトップ環境でのエミュレーション用

### リポジトリのクローン

```bash
git clone https://github.com/ainyan03/FlexHAL.git
cd FlexHAL
```

## プロジェクト構造 📁

```
FlexHAL/
├── src/                          # 公開API
│   ├── FlexHAL.h                 # C++チェック用ラッパー
│   ├── FlexHAL.hpp               # メインC++ヘッダー
│   ├── FlexHAL.cpp               # 実装エントリポイント
│   └── flexhal/                  # 公開APIフォルダ
├── impl/                         # 内部実装
│   ├── _include.inl              # 全体インクルード
│   ├── gpio/                     # GPIO実装
│   ├── time/                     # 時間実装
│   ├── logger/                   # ロガー実装
│   ├── platforms/                # プラットフォーム別実装
│   ├── frameworks/               # フレームワーク別実装
│   └── rtos/                     # RTOS別実装
├── examples/                     # サンプルコード
└── docs/                         # ドキュメント
    └── spec/                     # 仕様書
```

## 開発ワークフロー 🔄

FlexHALの開発は[開発フロー](Development-Flow)に従って進めます。簡単に説明すると：

1. Issueを確認または作成する
2. 作業用ブランチを作成する（例：`feature/issue-123`）
3. 実装を行う
4. テストを実行する
5. PRを作成する
6. レビューを受ける
7. マージする

## コーディングスタイル 💅

FlexHALプロジェクトでは以下のコーディングスタイルを採用しています。

- **インデント**: スペース2つ
- **コメント**: 日本語で記述
- **変数/関数名**: 英語で記述（キャメルケース）
- **クラス名**: 英語で記述（パスカルケース）
- **定数**: 英語で記述（大文字スネークケース）

例：
```cpp
// デジタル出力を設定する
void digitalWrite(uint8_t pin, PinLevel level) {
  // 実装
}

// ピンモードの定数
enum PinMode {
  INPUT,
  OUTPUT,
  INPUT_PULLUP
};
```

## 新機能の追加方法 🚀

新しい機能を追加する場合は、以下の手順で行います。

1. 該当する機能の要件定義書を作成する
2. インターフェースを設計する
3. 各プラットフォーム/フレームワーク向けの実装を作成する
4. ファクトリー関数に新しい実装を登録する
5. テストを作成する
6. ドキュメントを更新する

## テスト方法 🧪

FlexHALでは、各プラットフォームごとにテストを実行する方法を用意しています。

### ESP32でのテスト

```bash
# ESP-IDFを使用する場合
cd examples/esp32/gpio_test
idf.py build flash monitor

# Arduinoを使用する場合
cd examples/arduino/esp32/gpio_test
# Arduino IDEでビルド＆アップロード
```

### デスクトップでのテスト

```bash
cd examples/desktop/gpio_test
make
./gpio_test
```

## ドキュメントの更新 📚

新機能を追加した場合は、以下のドキュメントも更新します。

1. 該当する機能の仕様書（`docs/spec/`フォルダ内）
2. README.mdの機能リスト
3. サンプルコード（`examples/`フォルダ内）
4. このWikiの関連ページ

## 困ったときは 🆘

開発中に困ったことがあれば、以下の方法で質問や相談ができます。

1. GitHub Issuesで質問を投稿する
2. [FAQ](FAQ)ページを確認する
3. [設計判断ログ](Design-Decisions)を参照する

---

*最終更新: 2025-03-31*
