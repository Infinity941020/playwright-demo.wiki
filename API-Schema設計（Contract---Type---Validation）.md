# API Schema設計（Contract / Type / Validation）

## ■概要

本プロジェクトでは、APIレスポンスの構造保証および契約テストのために
Schema Layerを導入しています。

Schema Layerは、APIレスポンスの型・構造を定義し、
実際のレスポンスが仕様通りであることを検証する役割を持ちます。

これにより、API変更時の影響検知を早期化し、
フロントエンドおよびテストコードの安定性を向上させています。

---

## ■目的

- APIレスポンス構造の保証
- API契約（Contract）の明示化
- レスポンス変更の早期検知
- Assertionとの責務分離
- 型安全性の向上

---

## ■役割

Schema Layerは以下の責務を持ちます。

- APIレスポンスの構造定義
- 必須フィールドの検証基準提供
- 型定義による安全性確保
- API仕様のドキュメント化

---

## ■構成

本プロジェクトでは以下のSchemaを定義しています。

- loginSchema.ts
- userSchema.ts
- cartSchema.ts
- checkoutSchema.ts（必要に応じて）

---

## ■SchemaとAssertionの違い

本プロジェクトでは、SchemaとAssertionを明確に分離しています。

### ■Schema

- レスポンスの構造検証
- 型・必須項目・形式チェック
- API契約の保証

### ■Assertion

- ビジネスロジックの検証
- 値の妥当性確認
- 状態遷移の検証

---

## ■設計思想

Schema Layerは「API契約の防波堤」として機能します。

APIの仕様変更やレスポンス変更が発生した場合、
まずSchema検証で検知できる構造とすることで、
上位レイヤー（Assertion / Flow / Spec）への影響を最小化しています。

また、Schemaを独立させることで
API仕様とテスト実装の依存関係を明確に分離しています。

---

## ■補足

Schema LayerはAPI HelperやAssertion Layerと組み合わせて利用され、
CI環境においてAPI契約テストの基盤として機能します。