# Cart API仕様（APIテスト設計）

## ■ 概要

本APIはECサイトにおけるカート操作機能を対象としたAPIテストです。

商品追加・削除・一覧取得に対して、
HTTPレベルでのレスポンス検証を行います。

本APIはMSWによりMock化されています。

---

## ■ API仕様

### ■ エンドポイント

- POST /api/cart
- GET /api/cart
- DELETE /api/cart/:id

---

### ■ 主な責務

- カート追加
- カート一覧取得
- カート削除
- 商品状態管理

---

## ■ レスポンス仕様

### ■ 商品追加成功

- status：201
- productId返却
- quantity返却

---

### ■ 一覧取得成功

- status：200
- items返却

---

### ■ 削除成功

- status：200
- success返却

---

### ■ 異常系

- status：400
- error返却

---

## ■ テスト分類

### ■ 正常系

- Cart追加成功
- quantityデフォルト補完
- Cart一覧取得
- Cart削除成功

---

### ■ 異常系

- productId未指定
- 空リクエスト

---

### ■ MSW確認系

- MSW intercept確認

---

## ■ API観点の検証ポイント

- HTTPステータスコード
- items構造整合性
- quantity補完
- errorレスポンス
- MSW intercept動作

---

## ■ 実装テストカバレッジ（8件）

本プロジェクトではCart APIに対して以下8テストを実装しています。

### ■ 正常系

- Cart追加成功
- quantity未指定時のデフォルト補完
- Cart一覧取得
- Cart削除成功

### ■ 異常系

- productId未指定
- 空リクエスト

### ■ MSW確認系

- MSW動作確認（Cart追加）
- MSW intercept確認

---

## ■ MSW設計

Cart APIはMSWにより完全Mock化されています。

### ■ handler責務

- cartHandlers.ts
  - Cart追加
  - 一覧取得
  - 削除処理

---

### ■ server統合

- server.ts
  - handler統合管理

---

### ■ setup制御

- msw.setup.ts
  - lifecycle制御

---

## ■ 設計思想

### ■ APIテスト分離設計

本APIテストはUIテストとは完全分離されています。

- UI：画面状態検証
- API：HTTP契約検証

---

### ■ Helper設計

request処理はhelperへ分離しています。

目的：

- API処理共通化
- テスト簡略化
- 再利用性向上

---

### ■ Schema設計

レスポンス構造はschemaで管理しています。

- 型定義
- バリデーション
- レスポンス整合性維持

---

### ■ テスト設計方針

本テストでは「HTTP契約」を検証対象としています。

例：

- status code
- items構造
- quantity補完
- error返却

---

## ■ このAPIの価値

Cart APIはECサイト状態管理の中核を担います。

- 商品状態保持
- Checkout前提状態
- UIカート表示の前提保証
- 状態整合性管理

---

## ■ 補足

本APIはMSW Mock構成で動作しています。