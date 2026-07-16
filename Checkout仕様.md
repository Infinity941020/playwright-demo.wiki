# Checkout仕様（E2Eテスト設計）
[[UI Test Specifications]]

---

## ■ 概要

Checkout機能はECサイトにおける購入フローを再現したE2Eテスト対象です。
以下の3ステップ構成を持ちます。

- Step1：購入情報入力（First Name / Last Name / Postal Code）
- Step2：注文内容確認
- Step3：購入完了

本テストでは、この購入フローに対して正常系・異常系・キャンセル系の観点から検証を行っています。

対象サイト：
https://www.saucedemo.com/

---

## ■ 機能仕様

### ■ 購入フロー

Checkoutは以下の画面遷移で構成されます。

Inventory（商品一覧）
↓
Cart（カート）
↓
Checkout Step1（購入情報入力）
↓
Checkout Step2（注文内容確認）
↓
Complete（購入完了）

---

### ■ 状態遷移仕様

ユーザー操作に応じて、Checkoutは以下の状態へ遷移します。

- 商品選択 → Cart追加
- 購入情報入力 → Step2へ遷移
- Finish（購入確定） → Completeへ遷移
- Cancel → 前画面へ復帰

---

### ■ キャンセル系の遷移

キャンセル系5パターンの遷移先を図で示します。

```mermaid
flowchart TD

Inventory["Inventory（商品一覧）"]
Cart["Cart（カート）"]
Step1["Checkout Step1（入力）"]
Step2["Checkout Step2（確認）"]

Inventory -->|Continue Shopping| Inventory
Cart -->|Continue Shoppingで戻る| Inventory
Cart -->|Checkoutへ進む| Step1
Step1 -->|Cancel（入力途中）| Cart
Step1 -->|Cancel（入力完了後）| Cart
Step1 -->|Continue| Step2
Step2 -->|Cancel| Cart
```

---

## ■ テスト分類

### 正常系（購入フロー）

- 単一商品を追加して購入を完了する
- 複数商品を追加して購入を完了する
- カート経由で商品を追加して購入を完了する
- カート確認後に購入を完了する
- 商品削除後に再度商品を追加して購入を完了する
- 一度削除した商品を再追加して購入を完了する

---

### 異常系（入力バリデーション）

- First Name未入力
- Last Name未入力
- Postal Code未入力
- 全項目未入力

---

### キャンセル系（途中離脱）

- Continue Shoppingで商品一覧へ戻る
- Checkout Step1でCancelを選択してカートへ戻る
- 入力途中でCancelを選択してカートへ戻る
- 入力完了後にCancelを選択してカートへ戻る
- Checkout Step2でCancelを選択してカートへ戻る

---

## ■ 検証ポイント

- 購入フローが正しい順序で進行すること
- 入力バリデーションが適切に動作すること
- キャンセル時に正しい画面へ戻ること
- 購入完了画面が正常に表示されること
- 各ステップの状態遷移が正しく行われること

---

## ■ 実装テストカバレッジ（15件）

本プロジェクトではCheckout機能に対して以下15件のテストを実装しています。

- 正常系：6件
- 異常系：4件
- キャンセル系：5件

---

## ■ 関連ページ

設計方針およびアーキテクチャについては、以下を参照してください。

- [[テスト設計方針（詳細設計）]]
- [[テストアーキテクチャ（Flow   Page Object   Fixture）]]
- [[Flow Layer設計]]
- [[Page Object設計]]
- [[Fixture   storageState設計]]

---

## ■ この機能の価値

Checkout機能は、ECサイトにおける購入処理全体の正常性を保証する中核機能です。

- 購入フロー全体の動作を検証する
- 入力バリデーションの妥当性を確認する
- 途中離脱時の画面遷移と状態保持を検証する
- 商品選択から購入完了までの一連のE2Eシナリオを保証する

---

## ■ 補足

本テストはSauceDemoの標準Checkout仕様に準拠しています。