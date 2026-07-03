# Logout API仕様（APIテスト設計）

[[API Test Specifications]]

---

## ■ 概要

本APIはECサイトにおけるログアウト処理を対象としたAPIテストです。

認証状態終了・未認証制御・異常リクエスト制御について、
HTTPレベルでレスポンス検証を行います。

本APIはMSWによりMock化されています。

---

## ■ API仕様

### ■ エンドポイント

POST /api/logout

---

### ■ 主な責務

- セッション終了
- 認証状態解除
- 未認証制御
- 不正リクエスト制御

---

## ■ レスポンス仕様

### ■ 正常系

- status：200
- success返却

---

### ■ 未認証系

- status：401
- unauthorized error返却

---

### ■ 異常系

- status：400
- error返却

---

## ■ テスト分類

### ■ 正常系

- ログアウト成功

---

### ■ 未認証系

- 未認証ログアウト

---

### ■ 異常系

- 不正リクエスト

---

## ■ API観点の検証ポイント

- HTTPステータスコード
- successレスポンス
- unauthorizedレスポンス
- errorレスポンス
- 認証状態制御

---

## ■ 実装テストカバレッジ（3件）

本プロジェクトではLogout APIに対して以下3テストを実装しています。

- ログアウト成功
- 未認証ログアウト
- 不正リクエスト

---

## ■ MSW構成

本APIはMSWによりMock化されています。

- handler：logoutHandlers.ts
- server：server.ts
- setup：msw.setup.ts

MSWの設計・ライフサイクル・共通構成については
「[[MSW（Mock Service Worker）構成設計]]」を参照してください。

---

## ■ 設計思想

### ■ APIテスト分離設計

本APIテストはUIテストとは完全分離されています。

- UI：画面遷移検証
- API：HTTP契約検証

---

### ■ Helper / Fixture設計

Logout APIは以下の2層構造で管理されています。

#### ■ apiHelper

- HTTPリクエスト実行層
- POST /api/logout の実行制御
- Authorization header付与対応
- 低レイヤ通信処理の統一

#### ■ Fixture

- Logoutの業務インターフェース層
- ログアウト処理の抽象化
- 認証状態を意識したAPI操作
- テストコードからHTTP詳細を排除

Logout APIは「認証状態の終了操作」としてFixture経由で扱います。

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
- success返却
- unauthorized返却
- error返却

---

## ■ このAPIの価値

Logout APIはセッション終了処理を担う重要APIです。

- セッション終了保証
- 認証状態解除
- セキュリティ観点確認
- UIログアウト処理前提保証

---

## ■ 補足

本APIはMSW Mock構成で動作しています。

MSWの設計・ライフサイクル・共通構成については
「[[MSW（Mock Service Worker）構成設計]]」を参照してください。