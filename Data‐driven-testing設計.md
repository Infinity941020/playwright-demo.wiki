# ■Data‐driven testing設計

---

## ■概要

本プロジェクトでは、
繰り返しパターンの多いテストに対して
Data-driven testingを採用しています。

テストデータとテストロジックを分離することで、
保守性・拡張性・再利用性を向上させています。

---

## ■目的

- テストケース追加容易化
- 重複コード削減
- 入力データ管理分離
- 保守性向上
- テスト可読性向上

---

## ■対象

主にCheckout系テストで利用しています。

- checkout-success（正常購入パターン）
- checkout-failure（入力バリデーションパターン）
- checkout-cancel（途中離脱パターン）
- checkoutData.ts（入力データ管理）

下記コード例は checkout-failure に該当するデータケースの一部（正常購入・郵便番号未入力）を示しています。

---

## ■構成

本プロジェクトでは以下構成を採用しています。

- テストケース配列管理
- for ... of によるテスト生成
- データファイル分離
- 共通入力データ利用

```mermaid
flowchart TD
Data["checkoutData.ts"]
Cases["テストケース配列"]
Loop["for ... of"]
Spec["Spec（テスト実行）"]
Data --> Cases --> Loop --> Spec
```

---

## ■checkoutData.ts

購入者情報および
入力パターンを共通管理しています。

入力データを外部化することで、
Spec層から固定値を排除しています。

```ts
export const checkoutTestCases = [
  {
    name: '正常購入',
    input: {
      firstName: 'Taro',
      lastName: 'Yamada',
      postalCode: '123-4567'
    }
  },
  {
    name: '郵便番号未入力',
    input: {
      firstName: 'Taro',
      lastName: 'Yamada',
      postalCode: ''
    }
  }
];
```

---

## ■テスト生成方式

配列データを利用し、
for ... of により複数ケースを生成しています。

これにより、
ケース追加時の変更範囲を最小化しています。

```ts
for (const testCase of checkoutTestCases) {
  test(testCase.name, async ({ loggedPage }) => {
    await executeCheckout(
      loggedPage,
      testCase.input
    );
  });
}
```

---

## ■適用範囲の考え方

Data-driven testingは、入力パターンが多く、
かつケースが機械的に増減しやすいCheckout系（特にバリデーション・離脱パターン）を優先して適用しています。

Login異常系のように入力パターンが少なく、
1件ごとの検証意図が異なるケースについては、
配列化による可読性の低下を避けるため、個別テストとして実装しています。

---

## ■設計思想

- テストロジックとデータを分離
- Spec層からテスト入力データを排除
- 繰り返しコードを最小化
- ケース増加時の修正影響を局所化
- 業務パターン単位で管理

---

## ■まとめ

本ページでは、繰り返しパターンの多いテストに対するData-driven testingの設計について説明しました。

テストロジックとデータを分離し、checkoutData.tsを中心としたデータ駆動構造により、
ケース追加時の変更影響を局所化し、保守性と拡張性を向上させています。

---

## ■関連ページ

- [[テスト設計方針（詳細設計）]]
- [[テストケース設計]]
- [[Checkout仕様]]