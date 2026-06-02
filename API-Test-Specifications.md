# APIテスト仕様まとめ（E2Eテスト設計）

本WikiはECサイト（SauceDemo）におけるAPIテスト仕様をまとめたものです。

UIテストとは独立し、HTTPレベルでの契約テストを目的としています。

---

## ■ APIテスト対象

本プロジェクトでは以下APIを対象としています。

- [[Login‐API]]
- [[Cart‐API]]
- [[Checkout‐API]]
- [[Logout‐API]]

---

## ■ API共通設計

### ■ API設計 / テスト思想

- [[API Testing（補助検証レイヤー）]]

---

### ■ Mock / MSW設計

- [[MSW（Mock Service Worker）構成設計]]

---

## ■ APIテストの設計思想

- UIテストとは完全分離
- MSWによるモック化で外部依存排除
- HTTPレスポンス検証に特化
- ビジネスロジックは扱わない
- Fixture / apiHelper による責務分離設計

---

## ■ テストレイヤー構造

APIテストは以下のレイヤー構造で設計されています。

Test（Spec層）
↓
Fixture（業務APIインターフェース層）
↓
apiHelper（HTTP実行層）
↓
MSW / ReqRes（API実体層）

- Spec層：テストシナリオ（業務検証）
- Fixture層：Login / Cart / Checkout / Logout の業務API提供
- apiHelper層：HTTPリクエスト実行の統一レイヤー
- MSW / ReqRes：API実体（Mock / 外部API）

---

### ■ アーキテクチャ図（全体構造）

以下はAPIテスト全体の構造図です。

```mermaid
flowchart TD

%% =========================
%% Spec Layer
%% =========================
Spec["Spec層<br>（APIテストケース）"]

%% =========================
%% API Layer
%% =========================
APIHelper["API Layer<br>（apiHelper / execute関数）"]

%% =========================
%% Assertion Layer
%% =========================
Assert["Assertion Layer<br>（レスポンス検証）"]

%% =========================
%% Schema Layer
%% =========================
Schema["Schema Layer<br>（型・構造定義）"]

%% =========================
%% MSW Layer
%% =========================
MSW["MSW Mock Layer<br>（HTTPモック制御）"]

%% =========================
%% Backend
%% =========================
Backend["Backend API<br>（契約対象）"]

%% =========================
%% Flow
%% =========================
Spec --> APIHelper
APIHelper --> Assert
APIHelper --> Schema
APIHelper --> MSW
MSW --> Backend

%% =========================
%% Notes
%% =========================
Note1["UIは含まない（完全分離）"]
Spec -.-> Note1
```

---

## ■ 設計ルール

- APIとUIの責務を混同しない
- MSWで外部通信を完全制御
- テストは状態ではなくレスポンスを検証
- Spec層はロジックを持たない

---

## ■ 補足

本APIテストはMSWを活用した完全モック構成で実装されています。