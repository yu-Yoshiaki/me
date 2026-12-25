# 業務経歴書

## 基本情報

| key | value |
| --- | --- |
| 名前 | 湯本 好明（Yoshiaki Yumoto） |
| 拠点 | 東京都 |
| 形態 | 個人事業主（エンジニア） |
| GitHub | [yu-Yoshiaki](https://github.com/yu-Yoshiaki) |
| Zenn | [findnext](https://zenn.dev/findnext) |
| X (Twitter) | [@yoshiosmile](https://x.com/yoshiosmile) |

## 概要

- Webアプリケーション開発（フロントエンド／バックエンド）と、クラウドインフラ構築・SRE・社内DX自動化を横断して対応できるエンジニアです。

- 2021年4月に住宅設備工事会社で社内クラウドシステムのフロントエンド開発からキャリアを開始し、2022年6月に個人事業主として開業しました。資産管理アプリ、人材管理システム、医療系スタートアップの社内DXおよびWeb開発を要件定義〜保守運用まで一貫して担当してきました。

- 直近では、SOX対応案件のインフラ領域にてAWSの設定変更・基盤構築、TerraformによるIaC化、CI/CD、SRE、ログ・アラート基盤構築、コスト削減などに取り組んでいます。

- スタートアップや現場密着型の環境で、利用部署へのヒアリングから要件定義・設計・実装・運用自動化まで一気通貫でやり切るフェーズで特にバリューを発揮できます。

## スキル

- 基本的に実業務で使用・対応している技術を中心に列挙しています。

### 言語

TypeScript | JavaScript | HTML | CSS | PHP（一部改修）

### フレームワーク・ライブラリ等

React | Next.js (App Router) | Vue.js 3 | Nuxt 3 | Node.js | Express | Prisma | Tailwind CSS | Element Plus | React Hook Form | SWR | Jest | Playwright | Puppeteer | WordPress

### RDB/NoSQL

MySQL | Cloud Firestore

### クラウド

#### AWS

EC2 | RDS | S3 | （※SOX対応案件で利用したサービスをここへ追記）

#### Firebase

Firebase (Authentication / Firestore / Storage)

### SaaS/PaaS・API連携

GitHub | Datadog | Slack API | Google Apps Script (Clasp) | Google Sheets API

### 生成AIツール

Codex | Cursor | Claude Code

### その他

Terraform | Docker | CI/CD | cron

## バリューを発揮しやすい業務

- AWS クラウドインフラの設計・構築・設定変更
- Terraform によるインフラのコード化（IaC）
- CI/CD パイプラインの整備とデプロイ自動化
- ログ・アラート基盤の構築（Datadog / Slack通知連携）
- SRE 運用改善およびクラウドコスト削減
- 要件定義〜保守運用まで一貫した社内DX・業務自動化システム構築
- Playwright / Puppeteer / cron を用いた定期業務・スクレイピング自動化
- Google Apps Script / Google Sheets API を用いたスプレッドシート業務のシステム化
- TypeScript / React / Next.js / Nuxt 3 による業務Webアプリ・管理画面開発
- Node.js / Express / Prisma によるバックエンドAPI設計・実装
- Next.js + WordPress のヘッドレスCMS統合設計・フォーム連携
- PageSpeed Insights 等を用いたWebサイトの表示速度・SEO改善

## 技術検証・本番相当アーキテクチャ構築

現役SREのメンターから設計・運用レビューを受けながら、実務の本番環境を想定したAWSアーキテクチャの設計・Terraform化・CI/CD構築に取り組んでいます。

![Slack分析ツール AWS構成図](image/cp-archtech.png)

- Organizationsマルチアカウント運用、ECSオートスケーリング、SQS非同期処理、CloudFront多段構成など
- Terraform によるIaC化、GitHub Actions + ecspresso によるCI/CD

構成の詳細・設計判断は [技術検証・本番相当アーキテクチャ構築（詳細）](study/README.md) を参照してください。

## 主な業務経歴

### SOX対応案件におけるインフラ構築・IaC化・SRE運用【AWS/Terraform/Datadog/CI-CD】(2025年〜現在 ※期間・詳細を追記)

【プロジェクト概要】SOX対応が求められる案件にてインフラ領域を担当。AWS本番基盤の設定変更・構築からTerraform化、CI/CD整備、SRE・監視運用までを対応。具体的には下記。

- AWSの設定変更・基盤構築およびTerraformによるIaC化
- CI/CDパイプラインの整備・運用改善
- DatadogやSlack通知を用いたログ・アラート基盤の構築
- クラウドコストの最適化・削減
- （※その他の公開可能な具体項目をここへ追記）

【発揮したバリュー】（※監査対応の完遂、運用負荷やコストの削減など、実際の成果をここへ追記）

### オンラインピル処方スタートアップにおける社内DX・業務自動化基盤の開発【Node.js/TypeScript/Playwright/GAS】(2023年10月〜2024年11月)

【プロジェクト概要】オンラインピル処方サービスを展開する医療系スタートアップ（システム部10名）に業務委託として参画。現場部署の業務効率化を目的に、各種自動化ツールとスプレッドシート関連システムの要件定義〜基本設計〜詳細設計〜実装〜テスト〜保守運用を一貫して担当。具体的には下記。

- Playwright / Puppeteer を用いた複数業務向けスクレイピングツールの設計・開発
- Playwright + Slack API を組み合わせた入力漏れ自動通知システムの開発
- 社内MacBookを常駐サーバーとした閉域環境向け軽量CI/CDの構築
  - ネットワーク制約上、外部から社内実行環境へ直接アクセスできない前提だったため、cron で `git pull` と TypeScript コンパイルを定期実行する仕組みを構築し、継続的な更新・運用を実現。
- 医師管理スプレッドシートの自動データ抽出・加工・統合プログラムおよび独自関数の開発（Google Apps Script / Clasp / Google Sheets API）

【発揮したバリュー】ツールを利用する現場部署と密に打ち合わせを行い、要件定義から運用まで一人で一貫して推進。スタートアップのスピード感に合わせて迅速に自動化基盤を立ち上げ、現場の業務効率化に貢献。

### 医療系スタートアップのWebサイト新規構築・継続運用・SEO改善【WordPress/HTML/CSS/JavaScript】(2023年10月〜2024年11月)

【プロジェクト概要】上記と並行し、同医療系スタートアップ（システム部10名）にてWebサイトの新規開発・改修・保守運用（ウォーターフォール）を担当。実装・単体テスト・保守運用を対応。

【担当業務】
- 新規サイト開発（一部PHP実装を含む）、ページ追加、バグ修正
- META SEO inspector や PageSpeed Insights を用いたパフォーマンス分析およびSEO改善（画像最適化、JavaScriptの遅延読み込みなど）

【発揮したバリュー】リリース期限がタイトな新規サイト開発において、スピード感と品質のバランスを意識して期日通りにリリースへ貢献。

### 日本人向け観光サイトのNext.js + WordPress統合設計・フロント開発【TypeScript/Next.js/WordPress/Docker】(2024年6月〜2024年9月)

【プロジェクト概要】IT系スタートアップ企業（チーム3名／全体8名）にて、WordPressをバックエンドとした日本人向け観光サイトのフロントエンド開発（詳細設計〜実装〜単体テスト）を担当。

【担当業務】
- Next.js（App Router）と WordPress の統合詳細設計
- WordPressのフォームプラグインと Next.js の接続設計・実装（主要3フォーム機能）
- WordPressの固定ページを Next.js 上で最適に表現するための調査・最適化および約15ページのフロントエンド実装

【発揮したバリュー】Next.js + WordPress の統合設計に初挑戦ながら、固定ページ表現や複数フォーム連携の課題を検証・設計し、3ヶ月間で約15ページ分の実装を完遂。

### 外国人実習生向け人材管理システムのフルスタック開発【TypeScript/Nuxt 3/Express/Prisma/AWS】(2023年3月〜2023年10月)

【プロジェクト概要】システム開発企業（6名体制）にて、外国人実習生の人材情報および関連ファイルを一元管理するWebシステムの新規開発に参画。フロントエンド・バックエンド双方で要件定義〜結合テストを担当。

【担当業務】
- Nuxt 3 / Vue.js 3 / Element Plus を用いた各画面のフロントエンド実装
- Node.js + Express + Prisma（MySQL）によるWeb APIの設計・実装、および Jest によるテスト作成
- AWS（EC2, RDS, S3）環境でのバックエンド開発・運用知見の適用

【発揮したバリュー】Vue 3 / Nuxt 3 および Express / Prisma / AWS での開発はいずれも初挑戦だったが、短期間でキャッチアップしてフロント・API双方の実装をやり切り、テスト運用フェーズまで推進。

### 資産管理Webアプリケーションの開発【TypeScript/Next.js/React/Firebase】(2022年9月〜2023年3月)

【プロジェクト概要】IT系スタートアップ企業（チーム3名／全体8名）にて、運用資産を一元管理するWebアプリケーションの開発に参画。データベースへのCRUD処理およびUI機能の実装・単体テストを担当。

【担当業務】
- 運用資産一覧ページの実装（Firestore + SWR Infinite によるデータフェッチ、ページング・フィルタリング、資産総額および増減UI）
- ユーザープロフィール作成・変更機能の実装（React Hook Form、Firebase Storage によるプロフィール画像管理）
- Firestore セキュリティルールの作成

### 工事進捗管理クラウドシステムの改修【TypeScript/Next.js/React/Firebase】(2021年4月〜2022年6月)

【プロジェクト概要】住宅設備工事企業（会社員・8名体制）にて、工事スケジュール・案件・進捗状況を一括管理するクラウドシステムの改修を担当。UI変更、CRUD処理、単体テストを対応。

【担当業務】
- React Hooks（`useState`, `useEffect`）を用いた進捗一覧ページのUI実装および新機能追加・動作テスト
- スマートフォンUIのレイアウト崩れ調整

【発揮したバリュー】自身初の開発プロジェクトとしてチーム開発の基礎を習得し、実務のUI改修・テストを通じてフロントエンド開発の土台を確立。
