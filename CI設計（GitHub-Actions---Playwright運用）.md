# CI設計（GitHub Actions Playwright運用）

## ■概要

本プロジェクトでは、
GitHub Actionsを利用して
PlaywrightテストのCI自動実行を行っています。

CI環境では、
安定性・再現性・継続品質保証を重視した
Playwright実行構成を採用しています。

---

## ■目的

- テスト自動実行
- 継続的品質保証
- PR時の不具合検出
- CI環境での安定実行
- ローカルとの差分最小化

---

## ■実行タイミング

以下タイミングで自動実行されます。

- mainブランチへのpush
- Pull Request作成時

---

## ■実行内容

CIでは以下を自動実行します。

- Node.jsセットアップ
- 依存関係インストール
- Playwrightブラウザセットアップ
- テスト種別ごとのPlaywright実行

実行対象：

- UI Tests
  - Chromium
  - Firefox
  - WebKit

- API Tests
  - Chromium

- Visual Tests
  - Chromium

```mermaid
flowchart TD

Push["Push / Pull Request"]

Actions["GitHub Actions"]

Setup["Environment Setup"]


UI["UI Tests<br/>Chromium / Firefox / WebKit"]

API["API Tests<br/>Chromium"]

Visual["Visual Tests<br/>Chromium"]


Report["Test Result"]


Push --> Actions

Actions --> Setup

Setup --> UI
Setup --> API
Setup --> Visual

UI --> Report
API --> Report
Visual --> Report

```

---

## ■CI実行最適化

CI実行環境の構築時間削減および
安定したテスト実行を目的として、
キャッシュ戦略を導入しています。

対象：

- npm依存パッケージキャッシュ
- Playwrightブラウザキャッシュ

npm依存パッケージについては、
GitHub ActionsのNode.jsセットアップ時に
npmキャッシュを利用しています。

また、Playwrightブラウザについては、
GitHub Actionsのキャッシュ機能を利用し、
ブラウザバイナリを再利用する構成としています。

初回CI実行時にキャッシュを生成し、
2回目以降の実行では既存キャッシュを利用することで、
依存関係およびブラウザ環境の再取得を削減しています。

これにより、
テスト実行前の環境構築時間を短縮し、
継続的なCI運用の安定性向上を実現しています。

---

## ■Slack通知連携

CI実行結果をSlackへ通知する仕組みを導入しています。

GitHub Actionsの実行完了後、
UI / API / Visual Testsの結果を集約し、
Slackへ1件の通知として送信します。

これにより、CI実行結果をリアルタイムに確認でき、
テスト失敗時の早期検知および原因調査開始までの時間短縮を実現しています。

---

## ■通知構成

通知処理はGitHub Actionsのnotify Jobで実装しています。

構成：

GitHub Actions

↓

Test Jobs
- UI Tests
- API Tests
- Visual Tests

↓

notify Job

↓

Slack Incoming Webhook

↓

Slack Channel
(#github-actions)

---

## ■Secret管理

Slack Webhook URLはGitHub Actions Secretとして管理しています。

GitHub Actions Secret名：

- SLACK_WEBHOOK_URL

WorkflowではSecret経由で参照し、
Webhook URL自体は直接記載しない構成としています。

これにより、認証情報をリポジトリ内に保持せず、
安全にSlack通知を実行できる構成としています。

---

## ■Playwright CI設定

CI環境では、
安定実行を目的として
Playwright設定を切り替えています。

### ■CI環境

- retries有効化
- worker数制御
- traceは失敗時のみ保持
- videoは失敗時のみ保持
- 失敗時解析を優先

### ■ローカル環境

- trace常時取得
- video常時取得
- デバッグ効率優先

```mermaid
flowchart LR

Local["Local Environment"]
CI["CI Environment"]

Local -->|"debug priority"| Trace["trace/video 常時取得"]

CI -->|"stability priority"| Retry["retry / worker制御"]
```

---

## ■retries設定

CI環境では、  
通常実行時は高速・安定性を優先し、  
失敗発生時の解析に必要な詳細情報を取得する構成にしています。

目的：

- 一時的な失敗の吸収
- flaky test発生時の安定化
- CI結果の信頼性向上
- 失敗時の原因解析情報取得

CI環境では、  
通常実行時は高速・安定性を優先し、  
再試行が発生した場合のみ詳細情報を取得する構成にしています。

---

### ■動作方針

#### CI環境

- 初回実行
  - 通常通りテスト実行
  - 不要なtrace/video取得は抑制

- 失敗時
  - retry実行
  - 失敗原因調査用のtrace/videoを保持

#### ローカル環境

- retryなし
- trace/video常時取得
- 開発時のデバッグ効率を優先

---

CIでは安定性と実行効率を優先し、  
ローカルでは調査・デバッグ効率を優先することで、  
環境ごとの役割に合わせたテスト実行設定を実現しています。

以下はPlaywright Configにおける設定例です。

```ts
const isCI = !!process.env.CI;

export default defineConfig({

  retries: isCI ? 2 : 0,

  workers: isCI ? 2 : undefined,

  use: {

    trace: isCI
      ? 'retain-on-failure'
      : 'on',

    video: isCI
      ? 'retain-on-failure'
      : 'on',

  }

});
```

---

## ■worker制御

CI環境では、  
テスト実行時の負荷分散と安定性確保を目的として、  
worker数を制御しています。

ローカル環境では、  
利用可能なCPUリソースを活用して高速実行するため、  
worker数はPlaywright標準設定に任せています。

一方、CI環境では実行環境のリソースが固定されているため、  
過剰な並列実行による不安定化を防止する目的で  
worker数を制限しています。

---

### ■設定方針

#### CI環境

- worker数を固定
- リソース競合を抑制
- テスト結果の安定性を優先

#### ローカル環境

- worker数は環境依存
- 実行速度を優先
- 開発時の効率を重視

---

worker制御により、  
CI環境では安定した再現性のあるテスト実行を実現し、  
ローカル環境では柔軟な高速実行を可能にしています。

---

## ■trace / video方針

traceおよびvideoは、
実行環境ごとに取得目的を分離しています。

CI環境では、
実行時間や成果物容量を考慮し、
失敗時の原因調査に必要な情報を中心に取得します。

ローカル環境では、
開発時のデバッグ効率を優先し、
テスト実行時の詳細情報を常時取得する設定としています。

---

### ■CI環境

- trace：失敗時のみ保持
- video：失敗時のみ保持
- 成功ケースでは不要な成果物生成を抑制
- retry発生時や失敗時の解析を優先

### ■ローカル環境

- trace：常時取得
- video：常時取得
- 開発時の調査・デバッグ効率を優先

---

CIでは実行安定性と成果物管理を重視し、
ローカルでは問題調査のしやすさを重視することで、
環境ごとに適切なテスト運用を実現しています。

---

## ■設計思想

- CIとローカルの責務分離
- CI安定性優先
- デバッグ解析性向上
- flaky test抑制
- 継続的品質保証

---

## ■関連ページ

### ■親ページ

- [[CI   テスト設計]]

### ■関連設計

- [[MSW（Mock Service Worker）構成設計]]

---

## ■補足

CI構成は、
Playwright標準構成をベースに、
UIテスト・APIテストを統合した
E2Eテスト基盤として設計しています。

また、
MSWを利用することで、
Mock対象APIについては外部依存を排除し、
再現性の高いテスト実行を実現しています。