# API Testing（補助検証レイヤー）

## ■概要

本プロジェクトでは、UI E2Eテストとは別に  
API単体テストを「補助検証レイヤー」として導入しています。

目的はUIの代替ではなく、  
バックエンド契約の安定性を保証することです。

---

## ■設計方針

APIテストは以下の方針で設計しています：

- UIテストとは完全分離
- HTTP契約検証に限定
- 外部依存を持たない構成
- MSWによるモック前提設計

---

## ■役割

- リクエスト/レスポンスの検証
- HTTPステータスの妥当性確認
- データ構造の整合性チェック
- UIでは検出できない契約不整合の検出

---

## ■対象API

- Login API
- User API
- Cart API
- Checkout API
- Logout API

---

## ■テスト観点

- HTTP status code（200 / 400 / 401 / 404 / 500）
- response body構造
- error / successフォーマット
- 必須フィールド存在確認
- スキーマ整合性

---

## ■アーキテクチャ構成

- Spec層：テストケース定義
- API層：execute系API呼び出し
- Assertion層：レスポンス検証
- Schema層：レスポンス定義
- Helper層：前処理・共通処理

---

## ■設計思想

- UIと完全分離したAPI契約検証
- MSW前提の安定テスト構成
- CIでも同一結果を保証
- UIテストの補助として設計

```mermaid
flowchart TD

UI["UI E2Eテスト"]
API["APIテスト"]
MSW["MSW Mock Layer"]
BE["Backend API（契約対象）"]

UI -->|"ユーザー操作"| BE
API -->|"HTTP契約検証"| MSW --> BE
```

## ■UIテストとの関係

APIテストはUIテストの代替ではなく補助です。

- UI：ユーザー操作の再現
- API：バックエンド契約の検証

## ■補足

MSWを利用することで、  
外部APIに依存しない安定したテスト環境を構築しています。

これによりCIでも同一挙動を保証できます。