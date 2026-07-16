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

正常系・未認証系・異常系の3観点を最小構成で押さえており、
UI版（Logout仕様）では扱っていない未認証系の検証も含まれています。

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

本APIテストはUIテストとは完全分離されています。

- UI：画面遷移検証
- API：HTTP契約検証

Logout APIは「認証状態の終了操作」としてFixture経由で扱っており、
apiHelperによるHTTP実行とSchema層によるレスポンス整合性管理を組み合わせています。

各層の詳細構成については [[API Test Specifications]] を参照してください。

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