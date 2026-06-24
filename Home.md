# Playwright E2E Test Wiki

本Wikiは、ECサイト（SauceDemo）を対象とした  
E2E自動テストプロジェクトの設計・仕様整理です。

---

## ■ プロジェクト概要

- Playwright + TypeScript によるE2E自動化
- UI / API テスト分離設計
- Page Object Model + Flow Layer設計
- MSWによるAPI Mock構成
- GitHub Actions によるCI自動実行
- UIテスト30シナリオ（3ブラウザ実行：90件）
- APIテスト19件
- Visual Regressionテスト6件
- 合計115テストが安定稼働

---

## ■ テスト対象

- Login（認証）
- Cart（カート操作）
- Checkout（購入フロー）
- Logout（セッション終了）

---

## ■ 設計思想

- UI / API責務分離設計
- UI操作と業務フローの分離（POM + Flow）
- 状態ベーステスト設計
- Fixtureによる前処理共通化
- 保守性・再利用性重視

---

## ■ 各仕様ページ

### UI仕様

- [[UI Test Specifications]]

### API仕様

- [[API Test Specifications]]

### テスト基盤

- [[CI / テスト設計]]

---

## ■ 本Wikiの目的

本Wikiは以下を目的として構築しています。

- E2Eテスト仕様整理
- UI / API責務分離管理
- テストアーキテクチャ整理
- 保守性を考慮した設計共有
- ポートフォリオとしての設計可視化