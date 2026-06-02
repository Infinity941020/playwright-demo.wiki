## ■ API Testing（補助検証レイヤー）

## ■ 概要
UIとは別にHTTP契約を検証するレイヤー

---

## ■ 設計方針
- UIと完全分離
- HTTP契約検証
- MSW前提の安定構成

---

## ■アーキテクチャ図（補助レイヤー）

```mermaid
flowchart TD

UI["UI E2E Test"]
API["API Test"]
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
UIは操作検証
APIは契約検証