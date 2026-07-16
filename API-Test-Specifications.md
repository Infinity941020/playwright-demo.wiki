# API Assertions設計
[[API Test Specifications]]

---

## ■概要

本ページでは、本プロジェクトにおけるAPI Assertion Layerの役割と責務について説明します。
API Assertion Layerは、APIレスポンスの検証を担当する専用レイヤーです。
API実行処理と検証処理を分離することで、テストコードの可読性と保守性を向上させています。

---

## ■目的

- APIレスポンス検証を集約する
- Spec層から検証処理を分離する
- API契約検証を共通化する
- 検証ロジックの再利用性を向上させる

---

## ■役割

API Assertion Layerは以下を担当します。

- Status Code検証
- Response Body検証
- Successレスポンス検証
- Errorレスポンス検証
- API契約検証

---

## ■構成

本プロジェクトでは以下Assertionsを実装しています。

- loginAssertions.ts
- cartAssertions.ts
- checkoutAssertions.ts
- logoutAssertions.ts
- userAssertions.ts
- commonAssertions.ts

```mermaid
flowchart TD
Spec["Spec層"]
Helper["apiHelper"]

subgraph Assertion["API Assertions"]
Login["loginAssertions"]
Cart["cartAssertions"]
Checkout["checkoutAssertions"]
Logout["logoutAssertions"]
User["userAssertions"]
Common["commonAssertions"]
end

Schema["Schema"]

Spec --> Helper
Helper --> Assertion
Assertion --> Schema
```

---

## ■loginAssertions

Login APIレスポンスを検証します。

### ■責務

- ログイン成功
- ログイン失敗
- Token存在確認
- Status Code確認

---

## ■cartAssertions

Cart APIレスポンスを検証します。

### ■責務

- 商品追加
- 商品削除
- Cart一覧
- レスポンス整合性

---

## ■checkoutAssertions

Checkout APIレスポンスを検証します。

### ■責務

- Checkout成功
- 必須項目エラー
- エラーレスポンス
- 購入完了レスポンス

---

## ■logoutAssertions

Logout APIレスポンスを検証します。

### ■責務

- ログアウト成功
- 未認証エラー
- 異常系レスポンス

---

## ■userAssertions

User APIレスポンスを検証します。

### ■責務

- ユーザー情報取得
- レスポンス項目確認
- 存在しないユーザー確認

---

## ■commonAssertions

API共通の検証処理を担当します。

### ■責務

- Status Code検証
- Success判定
- Error判定
- 共通レスポンス検証

---

## ■API Assertion Layerの特徴

- HTTP通信は実行しない
- APIレスポンスの検証のみを担当する
- API Helperから受け取ったレスポンスを検証する

---

## ■Spec層との関係

Spec層はAPI Helperで取得したレスポンスを
Assertion Layerへ渡して検証します。

```ts
import { validateCartCreated } from '../utils/apiAssertions/cartAssertions';
test('Cart追加が成功すること', async () => {
  const response = await executeAddCartApi(
    request,
    {
      productId: 1,
      quantity: 1
    }
  );
  validateCartCreated(response);
});
```

---

## ■関連ページ

- [[API Test Specifications]]
- [[API Schema設計（Contract / Type / Validation）]]
- [[Utility Layer（共通処理レイヤー）]]

---

## ■まとめ

本ページでは、API Assertion Layerの役割と責務について説明しました。
APIテスト全体の設計については「[[API Test Specifications]]」、レスポンス構造の設計については「[[API Schema設計（Contract / Type / Validation）]]」、Utility Layer全体の構成については「[[Utility Layer（共通処理レイヤー）]]」を参照してください。