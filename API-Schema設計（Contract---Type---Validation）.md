# API Schema設計（Contract / Type / Validation）
[[API Test Specifications]]

---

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

Cart / Checkout / Logout APIについては、レスポンス構造がシンプルかつ
Assertion層（cartAssertions.ts等）でのレスポンス整合性検証で十分カバーできるため、
現時点ではSchema定義の対象外としています。
Login / Userは外部API（ReqRes）との契約を伴うため、
型・構造の厳密な保証が特に重要と判断し、Schema定義の対象としています。

---

## ■SchemaとAssertionの違い

本プロジェクトでは、SchemaとAssertionを明確に分離しています。

### ■Schema

- レスポンス構造の定義
- 型・必須項目・形式チェック
- API契約（Contract）の保証
- レスポンスフォーマットの標準化

### ■Assertion

- レスポンス内容の検証
- status code検証
- success / error判定
- ビジネス要件に基づく検証

```mermaid
flowchart LR
Spec["Spec"]
ApiAssert["API Assertions"]
Schema["Schema"]
Spec --> ApiAssert
ApiAssert --> Schema
```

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

Schema LayerはapiHelperおよびapiAssertionsと組み合わせて利用されます。

本プロジェクトでは、
API実行をapiHelper、
レスポンス検証をapiAssertions、
契約定義をSchema Layerへ分離しています。

これにより、API仕様変更時の影響範囲を局所化し、
CI環境において安定したAPI契約テストを実現しています。

---

## ■関連ページ

- [[API Test Specifications]]
- [[API Assertions設計]]
- [[Utility Layer（共通処理レイヤー）]]
- [[MSW（Mock Service Worker）構成設計]]