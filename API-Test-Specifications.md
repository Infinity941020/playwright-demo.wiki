
# APIテスト仕様まとめ（E2Eテスト設計）

本WikiはECサイト（SauceDemo）におけるAPIテスト仕様をまとめたものです。

UIテストとは独立し、HTTPレベルでの契約テストを目的としています。

---

## ■ APIテスト対象

本プロジェクトでは以下4つのAPIを対象としています。

- Login API（認証）
- Cart API（カート操作）
- Checkout API（購入処理）
- Logout API（セッション終了）

---

## ■ APIテストの設計思想

- UIテストとは完全分離
- MSWによるモック化で外部依存排除
- HTTPレスポンス検証に特化
- ビジネスロジックは扱わない

---

## ■ テストレイヤー構造

APIテストは以下構造で設計されています。

- Spec層：テストシナリオ
- Helper層：補助処理
- MSW層：モック制御
- Schema層：レスポンス検証

---

## ■ API一覧

### ■ 認証系

- [Login API](./Login‐API)

### ■ 業務系

- [Cart API](./Cart‐API)
- [Checkout API](./Checkout‐API)

### ■ セッション系

- [Logout API](./Logout‐API)

---

## ■ 設計ルール

- APIとUIの責務を混同しない
- MSWで外部通信を完全制御
- テストは状態ではなくレスポンスを検証
- Spec層はロジックを持たない

---

## ■ 補足

本APIテストはMSWを活用した完全モック構成で実装されています。