# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：
  "E2GHVVP5YIH46U"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  HTTP/2 401

- STEP 5 の Lambda のログ（取得できた主要部分）：

```text
usage: {"inputTokens": 4, "outputTokens": 511, "totalTokens": 515}
2026-12-07T07:47:08.777000+00:00
REPORT RequestId: d2804164-35d6-4f34-9a23-a25abfe499ec
Duration: 5562.84 ms
Billed Duration: 5964 ms
Memory Size: 128 MB
Max Memory Used: 90 MB
Init Duration: 400.71 ms
```

- 気づき・疑問：
  Terraformを用いることで、複数のAWSサービスを組み合わせたシステムを一括して構築できることを実感した。また、applyの前にplanを確認することの重要性を理解した。Bedrockの呼び出し権限がResource = "*"となっていたが、本番運用では最小権限の原則に基づく制限も必要と考えた。

## 宿題

- どこまで進んだか：基礎

- やったこと：
  AWS SSOによる認証、Terraformによるインフラ構築、フロントエンドのビルド、デプロイ、ログイン認証、生成AIの応答確認、未認証APIアクセスの拒否確認、CloudWatchによるログ確認を行った。

- 基礎の記録：

  ### 動作

  - 実行日時：2026年12月7日16時47分頃（日本時間）
  - 質問：What is Terraform?
  - 使用モデル：us.amazon.nova-lite-v1:0（設定値）
  - 入力トークン数：4
  - 出力トークン数：511
  - 合計トークン数：515
  - Lambda処理時間：5562.84 ms
  - 課金対象時間：5964 ms
  - 最大メモリ使用量：90 MB
  - 正常な回答が得られた。

  ### 公開範囲

  - CloudFront経由でログイン画面が表示された。
  - 認証後にチャット機能を利用できた。
  - 未認証状態でAPIを直接呼び出すとHTTP/2 401が返された。
  - 利用者はallowed_emailsで指定する構成であり、自由なユーザー登録を許可しない設計となっている。

  ### 構成

  - S3：フロントエンドの保存、Terraform stateの保存
  - CloudFront：Webアプリケーションの配信
  - Cognito：ユーザー認証
  - API Gateway：APIの受付、認証
  - Lambda：バックエンド処理
  - Bedrock：生成AIモデルの実行
  - CloudWatch：ログの収集、動作監視
  - IAM：各サービスのアクセス権限の管理

  terraform state listを実行し、構築済みリソースの一覧を取得した。

  ### 月額試算

  想定条件：
  - ユーザー数：100人
  - 1人当たりの質問数：10回/日
  - 月間稼働日数：20日
  - 月間質問数：20,000回

  実測値に基づく月間トークン数：
  - 入力：4 × 20,000 = 80,000
  - 出力：511 × 20,000 = 10,220,000

  Amazon Nova Liteの参考単価：
  - 入力：0.06 USD/100万トークン
  - 出力：0.24 USD/100万トークン

  計算：
  - 入力費用：0.08 × 0.06 = 0.0048 USD
  - 出力費用：10.22 × 0.24 = 2.4528 USD
  - 合計：2.4576 USD/月（約2.46 USD/月）

  参考：https://aws.amazon.com/bedrock/pricing/

  無料枠適用前のBedrock推論費用の概算である。最新の適用単価は未確認。Lambda、API Gateway、CloudFront、S3、Cognito、CloudWatch等の利用料金は別途考慮する必要がある。また、会話履歴が長くなると入力トークン数が増加するため、実際の費用は変動する。

- AI ツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを利用して、操作手順の確認、コマンドの意味の理解、実行結果の分析、月額費用の試算及び解答の整理を行った。各コマンドの実行、AWSアカウントID及びStudent権限の確認、planの確認、デプロイ、ログイン、生成AIの応答、未認証アクセスの拒否、ログの取得は自分で実施した。

- 気づき・疑問：
  クラウド上で生成AIアプリケーションを構築する際には、単にモデルを呼び出せるだけでなく、認証、アクセス制御、ログ監視、コスト管理、リソースの削除まで考慮する必要があることを学んだ。

### 実装 の記録

未実施

### 発展1 の記録

未実施

### 発展2 の記録

未実施

## 片付け

- 片付けの状況：済（2026年12月7日）
- `terraform destroy` の最後の行：
  Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：
  削除完了（アカウントIDは省略）
- S3、CloudFront、Lambda、API Gateway、
  Cognito、CloudWatch Logsについて、
  リソースが残っていないことを確認した。
  
