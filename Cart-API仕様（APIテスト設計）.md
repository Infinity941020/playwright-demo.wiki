# Cart API仕様（APIテスト設計）

[[API Test Specifications]]

---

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

## ■ MSW構成

本APIはMSWによりMock化されています。

- handler：cartHandlers.ts
- server：server.ts
- setup：msw.setup.ts

MSWの設計・ライフサイクル・共通構成については
「[[MSW（Mock Service Worker）構成設計]]」を参照してください。

---

## ■ 設計思想

### ■ APIテスト分離設計

本APIテストはUIテストとは完全分離されています。

- UI：画面状態検証
- API：HTTP契約検証

---

### ■ Helper / Fixture設計

Cart APIは以下の2層構造で実行されています。

#### ■ apiHelper

- HTTPリクエスト実行層
- endpoint統一（cart/add / cart/get / cart/delete）
- request処理の共通化
- MSW / ReqRes差異吸収

#### ■ Fixture

- Cart APIの業務インターフェース層
- add / get / delete の操作抽象化
- テストコードからHTTP詳細を完全排除
- 状態操作（業務単位）として提供

Cart APIは「状態管理API」であるため、
Fixture層で業務単位の操作として扱う設計になっています。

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

MSWの設計・ライフサイクル・共通構成については
「[[MSW（Mock Service Worker）構成設計]]」を参照してください。