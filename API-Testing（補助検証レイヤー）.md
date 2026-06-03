## ■ API Testing（補助検証レイヤー）

## ■ 概要
UIテストとは独立して、
HTTPレイヤーの契約およびレスポンス仕様を検証するためのテストレイヤーです。

UIの操作検証ではなく、
API単体としての入出力の正しさを保証します。

---

## ■ 設計方針
- UIテストとは完全分離
- HTTP契約（request / response）検証
- MSWによるリクエスト制御を利用
- Backend依存を排除した安定実行

---

## ■アーキテクチャ図（補助レイヤー）

```mermaid
flowchart TD

UI["UI E2E Test（Browser）"]
API["API Test Layer"]

MSW["MSW Mock Layer"]
BE["Backend API（Contract Target）"]

UI --> BE
API --> MSW --> BE
```

---

## ■ テスト観点
- status code
- response structure
- error / success format
- schema整合性

---

## ■ UIとの関係
UIは「操作と状態遷移」を検証し、
APIは「HTTP契約とレスポンス仕様」を検証します。

両者はテスト対象が異なり、
UIはE2E視点、APIは契約保証視点として分離されています。