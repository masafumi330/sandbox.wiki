[Go Project Layout参考](https://github.com/golang-standards/project-layout)

# 要件 (TODOアプリ)
## ユースケース
- タスクを新規作成する
  - ルール・制約：　同じ内容＆同じ日付は許さない

## ドメインオブジェクト
- Task
  - id
  - content (内容) 
  - data


# 技術スタック
- Go
- Echo
- MySQL
- Docker
- Docker Compose

# 何をする？
- Goのディレクトリ切り
- ディレクトリ構成
    - backend
        - internal
            - domain
            - usecase
            - repository
            - handler/http
            - メルカリ参考 https://github.com/mercari/modserver/tree/7e96dec6b2b08cd7d7598399c1bdf0868e1ed6e4/internal
        - Dockerfile
    - db
        - Dockerfile
    - docker-compose.yml
- 

# 何をやりたいか？
- ドメインサービスの実装をやってみたい。どういうシーンで使うのか？
- 統合テスト(usecase)のテスト環境作りをやってみたい。qaブランチにpushしたら、自動でGithubActionsが走って、自動テストが回るみたいな。
- テーブルのER図の読み方を覚えたい。鳥の足みたいなやつ。
- インフラ。AWSのデプロイもやってみたい。
- さっさとdeployする(さっさとdeployする)

# インフラ構成
AWSでNext.jsフロントエンド、Goバックエンド、MySQLデータベースのTODOアプリケーションを迅速にデプロイするには、以下のAWSサービスを利用するのが効果的です。
### 
フロントエンド（Next.js）
- **AWS Amplify**: 簡単にNext.jsアプリをホスティングできる。CI/CDの設定も容易。
- **Amazon S3 + CloudFront**: 静的サイトのホスティングとグローバル配信に使用。
### バックエンド（Go）
- **AWS Elastic Beanstalk**: Goアプリケーションを簡単にデプロイできるPaaS。自動スケーリングと負荷分散を提供。
- **Amazon ECS (Elastic Container Service) or EKS (Elastic Kubernetes Service)**: コンテナ化されたアプリケーションをデプロイ。ECSはFargateを使用してサーバーレスオプションも提供。
### データベース（MySQL）
- **Amazon RDS (Relational Database Service)**: マネージドMySQLデータベース。バックアップ、自動パッチ適用、スケーリングが簡単。
- 
### その他
- **AWS CloudFormation**: インフラストラクチャのコード管理。インフラ全体をテンプレート化してデプロイ。
- **AWS IAM**: セキュリティ管理。アクセス制御とユーザー管理。
- **Amazon VPC**: 仮想ネットワーク設定。セキュリティグループやネットワークACLでアプリケーションのネットワークを保護。
### 構成の流れ
1. **フロントエンド**   
  - Next.jsアプリをAmplifyまたはS3 + CloudFrontにデプロイ。
2. **バックエンド**  
  - GoアプリケーションをElastic BeanstalkやECS/EKSにデプロイ。
3. **データベース** 
  - RDSでMySQLインスタンスをセットアップし、アプリケーションと接続。
この方法で、迅速かつ効率的にデプロイできます。