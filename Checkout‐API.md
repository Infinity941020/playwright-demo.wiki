# Checkout API仕様（APIテスト設計）

## ■ 概要

本APIはECサイトにおける購入処理を対象としたAPIテストです。

Checkout実行時のリクエスト検証・レスポンス検証・
異常系レスポンス制御をHTTPレベルで確認します。

本APIはMSWによりMock化されています。

---

## ■ API仕様

### ■ エンドポイント

POST /api/checkout

---

### ■ 主な責務

- 購入処理実行
- 注文情報生成
- Checkout完了判定
- 入力値検証

---

## ■ リクエスト仕様

### ■ 必須項目

- cartId
- userId
- totalPrice

各項目は購入処理実行前にバリデーション対象となります。

---

## ■ レスポンス仕様

### ■ 正常系

- status：201
- success返却
- checkoutId返却
- cartId返却
- userId返却
- totalPrice返却

---

### ■ 異常系

- status：400
- error返却

---

## ■ テスト分類

### ■ 正常系

- Checkout成功

---

### ■ 異常系

- cartId未指定
- userId未指定
- totalPrice未指定
- 空リクエスト

---

## ■ API観点の検証ポイント

- HTTPステータスコード
- checkoutId返却
- レスポンス構造整合性
- errorレスポンス
- 必須項目バリデーション

---

## ■ 実装テストカバレッジ（5件）

本プロジェクトではCheckout APIに対して以下5テストを実装しています。

- Checkout成功
- cartId未指定
- userId未指定
- totalPrice未指定
- 空リクエスト

---

## ■ MSW設計

Checkout APIはMSWにより完全Mock化されています。

### ■ handler責務

- checkoutHandlers.ts
  - Checkout成功レスポンス
  - Validation error制御
  - レスポンス生成

---

### ■ server統合

- server.ts
  - handler統合管理

---

### ■ setup制御

- msw.setup.ts
  - lifecycle制御

MSWはCheckoutの注文生成ロジックとバリデーションを制御し、業務フロー再現性を担保しています。

---

## ■ 設計思想

### ■ APIテスト分離設計

本APIテストはUIテストとは完全分離されています。

- UI：画面遷移検証
- API：HTTP契約検証

---

### ■ Assertion設計

レスポンス検証は専用のassertion層で管理されています。

本プロジェクトでは以下の検証レイヤーを分離しています。

#### ■ assertion層
- expect系の検証ロジック
- HTTPステータス検証
- レスポンス構造チェック

#### ■ schema層
- レスポンス型定義
- バリデーション（Zod等）
- 構造契約保証

#### ■ fixture / apiHelper層
- API実行処理
- リクエスト制御

これにより「実行」と「検証」を完全分離しています。

---

### ■ Schema設計

レスポンス構造はschemaで管理しています。

- 型定義
- バリデーション
- 構造整合性維持

---

### ■ テスト設計方針

本テストでは「HTTP契約」を検証対象としています。

例：

- status code
- checkoutId返却
- error返却
- レスポンス構造

---

## ■ 仕様統一対応

本APIでは過去に
`id` と `checkoutId`
の仕様不一致が存在しました。

現在はMSWレスポンス仕様とAssertion実装を統一しています。

### ■ 修正内容

Before：

- expect(body.id)

After：

- expect(body.checkoutId)

---

### ■ 修正結果

- Assertion不一致解消
- MSW仕様統一
- API契約整合性確立

---

## ■ このAPIの価値

Checkout APIはECサイト購入処理の中核を担います。

- 購入確定処理
- 注文状態生成
- Checkout完了保証
- UI購入フロー前提保証

---

## ■ 補足

本APIはMSW Mock構成で動作しています。