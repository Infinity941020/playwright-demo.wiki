# Login API仕様（APIテスト設計）

[[API Test Specifications]]

---

## ■ 概要

本APIはECサイトにおける認証処理を対象としたAPIテストです。

ユーザー認証に対して正常系・異常系レスポンスの検証を行います。

本テストではReqRes APIを利用し、HTTPレスポンス契約の確認を目的としています。

---

## ■ API仕様

### ■ エンドポイント

POST /api/login

---

### ■ 主な責務

- ユーザー認証
- ログイン可否判定
- 認証失敗時エラー返却

---

## ■ レスポンス仕様

### ■ 正常系

- status：200
- token返却

---

### ■ 異常系

- status：400
- error返却

---

## ■ テスト分類

### ■ 正常系

- 正しい認証情報でログイン成功すること

---

### ■ 異常系

- 不正認証でログイン失敗すること

---

## ■ API観点の検証ポイント

- HTTPステータスコード
- token返却有無
- errorレスポンス内容
- レスポンス構造整合性

---

## ■ 実装テストカバレッジ（2件）

本プロジェクトではLogin APIに対して以下2テストを実装しています。

- ログイン成功
- ログイン失敗（不正認証）

---

## ■ MSW構成

本APIはMSWによりMock化されています。

- handler：loginHandlers.ts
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

責務を分離することで保守性を向上しています。

---

### ■ Helper / Fixture設計

API実行処理は以下の2層構造で管理されています。

#### ■ apiHelper

- HTTPリクエスト実行層
- endpoint統一
- request.post / get / delete のラップ処理
- ビジネスロジックは持たない

#### ■ Fixture

- Login / Cart / Checkout / Logout の業務APIインターフェース
- テストコードからHTTP詳細を完全排除
- API利用を統一インターフェース化

今後もFixtureを中心としたAPI実行構造を採用します。

---

### ■ Schema設計

レスポンス構造はschemaで管理しています。

- レスポンス型定義
- バリデーション管理
- レスポンス契約管理
- レスポンス整合性維持

※schemaはutils層で統一管理されています（apiHelper / Fixtureとは分離）

---

### ■ テスト設計方針

本テストでは「HTTP契約」を検証対象としています。

例：

- status code
- token返却
- error返却
- レスポンス構造

---

## ■ このAPIの価値

Login APIは認証基盤を担う重要APIです。

- 認証入口
- セッション開始起点
- UIログイン処理の前提保証
- 認証異常系検証

---

## ■ 補足

本APIはReqRes API仕様をベースに、MSWを利用してHTTP契約を再現しています。

MSWの設計・ライフサイクル・共通構成については
「[[MSW（Mock Service Worker）構成設計]]」を参照してください。