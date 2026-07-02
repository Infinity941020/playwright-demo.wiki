# Playwright E2E Test Wiki

本Wikiは、ECサイト（SauceDemo）を対象としたE2E自動テストプロジェクトの設計・仕様を整理したものです。

UI / API / MSW を分離したテストアーキテクチャに基づき、保守性と再利用性を重視した構成としています。

---

## ■ プロジェクト概要

本プロジェクトは以下の構成でE2Eテストを実装しています。

- Playwright + TypeScript によるE2E自動化
- UI / API テストの完全分離設計
- Page Object Model + Flow Layer 構成
- MSWによるAPI Mock化
- GitHub ActionsによるCI自動実行

---

## ■ テスト構成

### ■ UIテスト
- Login（認証）
- Cart（カート操作）
- Checkout（購入フロー）
- Logout（セッション終了）

### ■ APIテスト
- Login API
- Cart API
- Checkout API
- Logout API

### ■ その他
- Visual Regression Test

---

## ■ テスト規模

- UIテスト：90件（30シナリオ × 3ブラウザ）
- APIテスト：19件
- Visual Regression：6件
- 合計：115件

すべてCI上で安定実行されています。

---

## ■ 設計思想

本プロジェクトでは以下の設計原則を採用しています。

- UIとAPIの責務分離
- UI操作と業務フローの分離（Page Object + Flow）
- 状態ベーステスト設計
- Fixtureによる前処理共通化
- MSWによるAPI契約再現
- 保守性・再利用性の最大化

---

## ■ 全体構造

本プロジェクトは以下の4層構造で設計されています。

### ■ ① UI層
ユーザー操作および画面状態の検証

### ■ ② API層
HTTP契約およびレスポンス検証

### ■ ③ 設計思想層
テスト設計ルール・アーキテクチャ定義

- テスト設計方針（詳細設計）
- テストアーキテクチャ（Flow / Page Object / Fixture）
- MSW構成設計

### ■ ④ 実行基盤層
MSWによるAPIモック構成

- handler
- server
- setup

---

## ■ テスト対象ドメイン

- Login（認証）
- Cart（状態管理）
- Checkout（購入処理）
- Logout（セッション終了）

---

## ■ ナビゲーション

### ■ UI仕様
- Login仕様
- Cart仕様
- Checkout仕様
- Logout仕様

### ■ API仕様
- Login API仕様
- Cart API仕様
- Checkout API仕様
- Logout API仕様

### ■ 設計・基盤
- テスト設計方針（詳細設計）
- テストアーキテクチャ
- MSW構成設計

---

## ■ 本Wikiの目的

本Wikiは以下を目的として構築されています。

- E2Eテスト設計の可視化
- UI / API責務分離の明確化
- テストアーキテクチャの整理
- 保守性の高い構造設計
- ポートフォリオとしての設計意図の提示