# ■ CI / テスト設計
[[Home]]

---

## ■ 概要

本プロジェクトでは、E2Eテスト基盤設計・CI設計・テストアーキテクチャを管理します。

本プロジェクトは Playwright + TypeScript を基盤として、
UI / API / MSW / Flow / Fixture を統合した
保守性重視のE2Eテスト構成を採用しています。

本ページはCI実行手順ではなく、
UI / API / MSW / Fixture を含むE2Eテスト全体アーキテクチャの設計証明ページとして機能します。

CIはテスト実行基盤であると同時に、
レイヤー分離設計・責務分離・安定性設計の集約ポイントです。

---

## ■ 設計カテゴリ

UIテストの設計方針・アーキテクチャ・ケース分類については、
[[UI Test Specifications]] の■共通設計を参照してください。

### ■ API / Mock設計

- [[API Testing（補助検証レイヤー）]]
- [[MSW（Mock Service Worker）構成設計]]

### ■ テスト実装戦略

- [[Data‐driven testing設計]]

### ■ テスト基盤 / 共通レイヤー

- [[CI設計（GitHub Actions   Playwright運用）]]
- [[Utility Layer（共通処理レイヤー）]]
- [[フォルダ構成   ディレクトリ設計]]

---

## ■ UI / API責務分離

本プロジェクトではUIテストとAPIテストを完全分離しています。

### ■ UIテスト

- 画面状態検証
- 状態遷移検証
- ユーザー操作検証

### ■ APIテスト

- HTTP契約検証
- status code検証
- レスポンス構造検証

---

## ■ MSW設計

MSWはHTTP通信制御レイヤーとして動作するMock基盤です。

詳細は [[MSW（Mock Service Worker）構成設計]] を参照してください。

---

## ■ CIの役割と実行内容

本プロジェクトでは GitHub Actions を用いてE2Eテストの統合実行を行っています。
CIはUI / API / Mock（MSW）を統合したテスト実行基盤として、以下を担っています。

- UI E2Eテストの自動実行
- API Contractテストの実行
- MSWモック環境の統合管理
- テスト実行環境の統一化
- フレーク防止と安定性担保

実行内容：

- Playwright UI E2Eテスト
- API Contract Test
- MSWモック環境実行
- Pull Requestトリガー実行

CI環境の詳細設定(retries/worker/trace等)については
[[CI設計（GitHub Actions   Playwright運用）]] を参照してください。

---

## ■ アーキテクチャ

```mermaid
flowchart TD

CI["CI / GitHub Actions"]

%% =========================
%% UI Layer
%% =========================
subgraph UI["UI Layer (E2E)"]
Spec["Spec"]
Flow["Flow"]
Page["Page Object"]
Browser["Browser"]
end

%% =========================
%% API Layer
%% =========================
subgraph API["API Layer (Contract Test)"]
ApiSpec["API Spec"]
Helper["API Helper"]
Assert["Assertion"]
Schema["Schema"]
end

%% =========================
%% Fixture Layer
%% =========================
Fixture["Fixture Layer (auth / state)"]

%% =========================
%% Mock Layer
%% =========================
MSW["MSW Mock Layer"]

%% =========================
%% Backend
%% =========================
Backend["Backend API"]

%% =========================
%% CI Flow
%% =========================
CI --> Spec
CI --> ApiSpec
CI --> Fixture

%% =========================
%% UI Flow
%% =========================
Spec --> Flow
Flow --> Page
Page --> Browser

%% =========================
%% API Flow
%% =========================
ApiSpec --> Helper
Helper --> Assert
Helper --> Schema

%% =========================
%% Network Control
%% =========================
Browser --> MSW
Helper --> MSW
MSW --> Backend
```

---

## ■ 設計思想

CIはE2Eテスト全体を統合実行する品質保証レイヤーです。

- ローカルとCIの挙動統一
- UI / API / Mockの責務分離
- 再現性と決定性の確保
- 長期保守性の担保
- retry / trace / worker制御によるフレーク対策と安定性確保

---

## ■ 補足

本CI設計は SauceDemo を対象としたE2Eテスト基盤の一部です。