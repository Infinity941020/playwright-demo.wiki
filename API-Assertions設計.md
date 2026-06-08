# API Assertions設計

## ■ 概要

本ページでは、本プロジェクトにおけるAPI Assertion Layerの設計方針について定義します。

API Assertion Layerは、APIレスポンス検証を集約する責務分離レイヤーとして導入しています。

APIテストでは、レスポンス検証をSpec層へ直接記述せず、
Assertion Layerへ集約することで保守性と再利用性を向上させています。

---

## ■ 目的

* API検証責務の集約
* Spec層の簡潔化
* レスポンス検証の再利用化
* API契約検証の標準化
* 保守性向上

---

## ■ 役割

API Assertion Layerは以下責務を持ちます。

* status code検証
* response body検証
* successレスポンス検証
* errorレスポンス検証
* API契約検証補助

---

## ■ 構成

本プロジェクトでは以下Assertionsを実装しています。

* loginAssertions.ts
* cartAssertions.ts
* checkoutAssertions.ts
* logoutAssertions.ts
* userAssertions.ts
* commonAssertions.ts

```mermaid
flowchart LR

Spec["Spec層"]

Helper["apiHelper"]

Assertion["API Assertions"]

Schema["Schema"]

Spec --> Helper
Helper --> Assertion
Assertion --> Schema
```

---

## ■ loginAssertions

Login APIのレスポンス検証を担当します。

### ■ 責務

* ログイン成功検証
* ログイン失敗検証
* token存在確認
* status code確認

---

## ■ cartAssertions

Cart APIのレスポンス検証を担当します。

### ■ 責務

* 商品追加検証
* 商品削除検証
* Cart一覧検証
* レスポンス整合性確認

---

## ■ checkoutAssertions

Checkout APIのレスポンス検証を担当します。

### ■ 責務

* Checkout成功検証
* 必須項目検証
* エラーレスポンス検証
* 購入完了レスポンス確認

---

## ■ logoutAssertions

Logout APIのレスポンス検証を担当します。

### ■ 責務

* ログアウト成功検証
* 未認証エラー検証
* リクエスト異常系検証

---

## ■ userAssertions

User APIのレスポンス検証を担当します。

### ■ 責務

* ユーザー情報取得検証
* レスポンス項目検証
* 存在しないユーザー検証

---

## ■ commonAssertions

共通検証処理を管理します。

### ■ 責務

* status code検証
* success判定
* error判定
* 共通レスポンス検証

---

## ■ API Assertion Layerの特徴

* HTTP通信を実行しない
* API Helperを呼び出さない
* 検証責務のみを担当する
* Spec層から再利用可能
* API契約検証を標準化する

---

## ■ API Assertion Layer採用理由

レスポンス検証をSpec層へ直接記述すると、
同じ検証ロジックが複数箇所へ重複しやすくなります。

Assertion Layerへ集約することで、
検証処理を共通化し、
API仕様変更時の修正範囲を最小化できます。

また、APIテスト全体の可読性向上と
責務分離を実現できます。

---

## ■ Spec層との関係

Spec層はAPI Helperで取得したレスポンスを
Assertion Layerへ渡して検証します。

これにより、
テストケースから検証実装を分離しています。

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

## ■ 設計思想

* API実行と検証を分離する
* 検証責務を一元管理する
* API契約変更へ対応しやすくする
* Spec層を簡潔に保つ
* 再利用可能な検証レイヤーを構築する

---

## ■ 補足

本プロジェクトでは、
APIテストをHTTP契約検証レイヤーとして位置付けています。

そのため、
API実行処理はapiHelper、
レスポンス検証はAssertion Layerへ責務分離しています。
