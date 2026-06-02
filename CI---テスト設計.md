# CI / テスト設計

## ■ 概要

本ページでは、本プロジェクトにおける
E2Eテスト基盤設計・CI設計・テストアーキテクチャを管理します。

本プロジェクトは Playwright + TypeScript を基盤として、
UI / API / MSW / Flow / Fixture を統合した
保守性重視のE2Eテスト構成を採用しています。

本ページは単なるCI実行手順ではなく、
UI / API / MSW / Fixture を含むE2Eテスト全体アーキテクチャの設計証明ページとして機能します。

CIはテスト実行基盤であると同時に、
本プロジェクトにおけるレイヤー分離設計・責務分離・安定性設計の集約ポイントです。

---

## ■ 設計カテゴリ

### ■ UIテスト設計

- [[テスト設計方針（詳細設計）]]
- [[テスト戦略（状態ベース設計）]]
- [[テストケース設計]]

---

### ■ テストアーキテクチャ

```mermaid
flowchart TD

UI["UI E2E Tests（Playwright）"]
API["API Tests（Contract Validation）"]

Fixture["Fixture Layer（業務API抽象化）"]
Helper["API Helper Layer（HTTP実行統一）"]

Assert["Assertion Layer（検証）"]
Schema["Schema Layer（型・構造定義）"]

MSW["MSW Mock Layer（HTTP制御）"]
BE["Backend API（ReqRes / Mock / Local）"]

CI["CI（GitHub Actions）"]

UI --> CI
API --> CI

CI --> Fixture
CI --> Helper

Helper --> MSW
MSW --> BE

Helper --> Assert
Helper --> Schema
```

- [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
- [[Flow Layer設計]]
- [[Page Object設計]]
- [[Fixture / storageState設計]]
- [[フォルダ構成 / ディレクトリ設計]]

---

### ■ API / Mock設計

- [[API Testing（補助検証レイヤー）]]
- [[MSW（Mock Service Worker）構成設計]]

---

### ■ テスト実装戦略

- [[Data‐driven testing設計]]

---

## ■ テストアーキテクチャ

本プロジェクトのテスト構造はCI実行時に以下の順で統合的に動作します。

Spec → Flow → Fixture → API Helper → MSW → Backend

この構造により、UI・API・Mockが分離されつつも
CI環境上で一貫した実行フローを保証しています。

- Spec層（業務シナリオ）
- Flow層（業務フロー）
- Page Object層（UI操作）
- Fixture層（前処理共通化）
- Helper層（API補助処理）
- Assertion層（検証責務）
- Schema層（レスポンス構造管理）

---

## ■ UI / API責務分離

本プロジェクトではUIテストとAPIテストを完全分離しています。

### ■ UIテスト

- 画面状態検証
- 状態遷移検証
- ユーザー操作検証

---

### ■ APIテスト

- HTTP契約検証
- status code検証
- レスポンス構造検証

---

## ■ MSW設計

APIテストおよびUIテストの両方において、
MSWはHTTP通信制御レイヤーとして動作します。

本ページでは詳細設計には踏み込まず、
MSWはCI実行環境の安定性を支えるMock基盤として位置づけます。

詳細は [[MSW（Mock Service Worker）構成設計]] を参照してください。

### ■ handler構成

handler単位で責務分離しています。

例：

- loginHandlers.ts
- cartHandlers.ts
- checkoutHandlers.ts
- logoutHandlers.ts

MSWはCIの中核ではなく、API通信の再現性を担保するMockレイヤーとして機能する

---

## ■ CI設計

本プロジェクトでは GitHub Actions によるCI自動実行を構築しています。

CIは単なる自動実行基盤ではなく、
E2Eテスト全体構成（UI / API / MSW）の統合実行環境として設計されています。

### ■ CI実行内容

CIでは以下を統一環境として実行します。

- UI E2Eテスト（Playwright）
- API Contract Test
- MSW Mock環境での実行
- Pull Request時の自動実行

---

### ■ 安定性設計

CIではテストの安定性を保証するため以下を採用しています。

- retryによるフレーク対策
- trace取得によるデバッグ性向上
- worker制御による並列安定化
- MSWによる外部依存排除

これらは単なるCI最適化ではなく、
E2Eテストの再現性・決定性を保証するための設計です。

---

## ■ テスト設計方針

本プロジェクトでは
「操作」ではなく
「状態変化」
を検証対象としています。

例：

- Login成功 → Inventory遷移
- Cart追加 → Badge増加
- Checkout完了 → Complete表示

E2Eテストの再現性・決定性を保証するための設計です（CI環境でもローカルと同一挙動を維持）。

---

## ■ この設計の目的

本設計は以下を目的としています。

- 保守性向上
- 再利用性向上
- 責務分離
- UI変更耐性向上
- 実務レベル構成再現

本設計は単なるテスト自動化ではなく、
実務レベルのE2Eテストアーキテクチャを再現することを目的としています。

特にCI環境においてもローカルと同一の挙動を保証することで、
再現性・保守性・拡張性を担保しています。

---

## ■ 補足

本プロジェクトは SauceDemo を対象として構築されています。

対象サイト：
https://www.saucedemo.com/