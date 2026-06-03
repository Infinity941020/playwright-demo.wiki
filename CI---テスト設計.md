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

### ■ API / Mock設計

- [[API Testing（補助検証レイヤー）]]
- [[MSW（Mock Service Worker）構成設計]]

---

### ■ テスト実装戦略

- [[Data‐driven testing設計]]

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

本プロジェクトでは GitHub Actions を用いて
E2Eテストの統合実行を行っています。

CIは UI / API / Mock（MSW）を統合した
テスト実行基盤として設計されています。

---

### ■ CIの役割

CIは以下の責務を持ちます。

- UI E2Eテストの自動実行
- API Contractテストの実行
- MSWモック環境の統合管理
- テスト実行環境の統一化
- フレーク防止と安定性担保

---

### ■ CI実行内容

CIでは以下を統一的に実行します。

- Playwright UI E2Eテスト
- API Contract Test
- MSWを利用したモック環境実行
- Pull Requestトリガー実行

---

### ■ アーキテクチャ

```mermaid
flowchart TD

CI["GitHub Actions"]

subgraph UI["UI Layer"]
Spec["Spec"]
Flow["Flow"]
Page["Page Object"]
Browser["Browser（UI）"]

Spec --> Flow
Flow --> Page
Page --> Browser
end

subgraph API["API Layer"]
ApiSpec["API Spec"]
Helper["API Helper"]
Assert["Assertion"]
Schema["Schema"]

ApiSpec --> Helper
Helper --> Assert
Helper --> Schema
end

Fixture["Fixture Layer"]
MSW["MSW Mock Layer"]
Backend["Backend API"]

CI --> Fixture

Fixture --> Spec
CI --> ApiSpec

Helper --> MSW
MSW --> Backend
```
（UI / API / Fixture / MSW / Backend の全体図）

---

### ■ 関連設計

各レイヤーの詳細設計については以下ページを参照してください。

- [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
- [[Flow Layer設計]]
- [[Page Object設計]]
- [[Fixture / storageState設計]]
- [[フォルダ構成 / ディレクトリ設計]]
- [[API Schema設計（Contract   Type   Validation）]]

---

### ■ 安定性設計

CIではテストの安定性を担保するため以下を採用しています。

- retryによるフレーク対策
- trace取得によるデバッグ性向上
- worker制御による並列実行安定化
- MSWによる外部依存排除

---

### ■ 設計思想

CIはE2Eテスト全体を統合実行する基盤として機能します。

特に以下を重視しています。

- ローカルとCIの挙動統一
- UI / API / Mockの責務分離
- 再現性と決定性の確保
- 長期保守性の担保

---

### ■ 補足

本CI設計は SauceDemo を対象としたE2Eテスト基盤の一部として構築されています。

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