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

## ■ 全体構造（4領域）

本プロジェクトは以下の4領域で構成されています。

### ■ ① UI領域
ユーザー操作および画面状態の検証

- [[UI Test Specifications]]

---

### ■ ② API領域
HTTP契約およびレスポンス検証

- [[API Test Specifications]]

---

### ■ ③ 設計基盤領域
テスト設計ルール・アーキテクチャ定義を集約した領域

（以下の各設計ページ群で構成）
- [[テスト設計方針（詳細設計）]]
- [[テスト戦略（状態ベース設計）]]
- [[テストケース設計]]
- [[テストアーキテクチャ（Flow / Page Object / Fixture）]]
- [[Flow Layer設計]]
- [[Page Object設計]]
- [[Fixture / storageState設計]]
- [[UI Assertions設計]]
- [[API Assertions設計]]
- [[API Schema設計（Contract / Type / Validation）]]
- [[API Test Specifications]]
- [[Data-driven testing設計]]
- [[Utility Layer（共通処理レイヤー）]]
- [[Visual Regression Testing]]
- [[フォルダ構成 / ディレクトリ設計]]

---

### ■ ④ 実行基盤領域
テスト実行・モック・CI統合レイヤー

- [[CI   テスト設計]]

---

## ■ テスト対象ドメイン

- Login（認証）
- Cart（状態管理）
- Checkout（購入処理）
- Logout（セッション終了）

---

## ■ ナビゲーション（仕様ページ）

### ■ UI仕様
- Login仕様
- Cart仕様
- Checkout仕様
- Logout仕様

### ■ API仕様
- Login API仕様（APIテスト設計）
- Cart API仕様（APIテスト設計）
- Checkout API仕様（APIテスト設計）
- Logout API仕様（APIテスト設計）

---

## ■ 本Wikiの目的

本Wikiは以下を目的として構築されています。

- E2Eテスト設計の可視化
- UI / API責務分離の明確化
- テストアーキテクチャの整理
- 保守性の高い構造設計
- ポートフォリオとしての設計意図の提示