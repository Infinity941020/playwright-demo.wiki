## ■ API Testing（補助検証レイヤー）

## ■ 概要
UIテストとは独立して、
HTTPレイヤーの契約およびレスポンス仕様を検証するためのテストレイヤーです。

UIの操作検証ではなく、
API単体としての入出力の正しさを保証します。

---

## ■設計思想

MSWはHTTP通信をインターセプトし、
テスト実行時の外部依存を排除するモックレイヤーとして動作します。

これにより以下を実現しています：

- UIテストとAPIテストの完全分離
- HTTP契約（request / response）の安定検証
- MSWによるリクエスト制御の一元化
- Backend依存を排除した安定したテスト実行

---

## ■アーキテクチャ図（補助レイヤー）

```mermaid
flowchart TD

UI["UI E2E Test（Browser）"]
API["API Test Layer"]

Client["HTTP Client（fetch / request）"]

MSW["MSW Mock Layer（Interceptor）"]
BE["Backend API（Contract Target）"]

UI --> Client
API --> Client

Client --> MSW
MSW --> BE
```

---

## ■ テスト観点
- status code
- response structure
- error / success format
- schema整合性

---

## ■ UIとの関係
UIテストはE2E観点でユーザー操作を再現し、
APIテストはHTTP契約の正しさを検証します。

両者はテスト対象が異なり、
UIはE2E視点、APIは契約保証視点として分離されています。