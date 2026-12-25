## 技術検証・本番相当アーキテクチャ構築（詳細）

現役SREのメンターから設計・運用レビューを受けながら、実務の本番環境を想定したAWSアーキテクチャの設計・Terraform化・CI/CD構築に取り組んでいます。

### Slack分析ツール

![Slack分析ツール AWS構成図](../image/cp-archtech.png)

- Organizationsマルチアカウント運用（stg/prd環境の分離）
- Identity Center SSOでスムーズなアカウント切り替え
- NAT インスタンスを自作
  - 個人検証におけるコスト削減のため、Privateサブネットからのアウトバウンド通信にはNAT GatewayではなくNATインスタンスを設置し、月7,000円→数百円に抑えています（実務・本番環境では可用性や運用負荷の観点からNAT Gatewayを選定する想定）。
- セキュリティグループの設計（1サービス1SG、インバウンドルールでSG IDを許可）
- 機密情報はSecrets Manager、非機密情報はS3で管理
- ECSによるフルマネージドオートスケーリング構成
  - Privateサブネットに配置し、パブリックIP割り当て（`assignPublicIp`）を無効化してセキュアにしています。
  - 負荷が高くなったらターゲット追跡スケーリングによってスケールアウト、スケールインするようにしています。
- 踏み台サーバー設置
  - ローカルからRDSの中身を見るために置いています。SSHではなくSession Managerを使うことで、22番ポートを開放せず、安全なポートフォーワーディングで繋げています。
- EventBridge Schedulerでバッチ処理
- DBマイグレーションに関しても専用のECSタスクを作って、DBに対してマイグレーションをかけています。それをGitHub Actionsからecspressoコマンドで実行するようにCDパイプラインも構築しました。
- SQSで非同期処理
  - ConsumerはAPIのECSタスク定義にサイドカーパターンで同居させています。
    - 採用理由：別ECSサービスを立てないことによるコスト最適化と、APIと一体でデプロイできる運用管理の簡素化のため。将来的にSQS負荷が増大しAPIと独立したスケールが必要になった場合は、別サービスへ分離する想定。
  - グレースフルシャットダウン
  - 失敗したキューを監視できるようにデッドレターキュー
- SESを用いたメール配信の組み込み
- CloudFront+Amplifyの多段構成
  - 前段に CloudFront を置くことでWAFやキャッシュに柔軟に対応している
  - CloudFrontはリバースプロキシとしても使用しています。`/static` では S3 のオリジンにリクエストされるように Behavior を設定しています。

### Terraform化

- 上記の構成をTerraform化
- stg環境は動作確認もかねて、手動でリソース構築
- terraform importでstg環境コード化
  - WAFはセキュリティ対応の用途が強いためスピードを優先しTerraform外とする
  - 後述するがECSサービス、タスク定義はecspressoで管理しTerraform外とする
- prd環境をterraform applyで作成

### CI/CD（GitHub Actions）

- strategy matrixで並列実行、キャッシュ活用で高速化
- ecspressoでECSサービス・タスク定義、TerraformでECSクラスター・オートスケーリングを管理
- OIDCでAWS認証
- Environmentsでシークレット切り替え（stg/prd）
- 失敗、成功時にSlack通知
