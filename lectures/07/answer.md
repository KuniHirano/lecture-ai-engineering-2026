# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E7PD2QYAZUWD0
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T13:16:43.100000+00:00 2026/12/05/[$LATEST]7e17045af17d40e6aef3c2c0a32116a7 Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:16:45.690000+00:00 2026/12/05/[$LATEST]7e17045af17d40e6aef3c2c0a32116a7 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大規模な言語モデルを効率的に微調整するための技術です。従来の微調整方法では、モデル全体の重みを更新することで特定のタスクに適応させる必要がありましたが、これは計算資源と時間が非常にかかることがあります。LoRAは、モデルの重みの更新を低ランク行列の形で行うことにより、この問題を軽減します。\n\n具体的には、LoRAはモデルの重み行列を固定し、新たな低ランク行列を学習することで微調整を行います。これにより、以下の利点があります：\n\n1. **計算効率の向上**：低ランク行列の学習は、モデル全体の重みを更新するよりも計算量が少なくて済みます。\n2. **メモリの節約**：低ランク行列を保存することで、元のモデルの重みを変更する必要がなくなり、メモリ使用量を削減できます。\n3. **転移学習の容易性**：新しいタスクに適応させる際に、低ランク行列を再利用できるため、新しいデータセットを用いた学習時間を短縮できます。\n\nLoRAは、特に大規模言語モデルを効率的に転移学習させる際に有効で、研究や実用的なアプリケーションで広く採用されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 305, "totalTokens": 308, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:16:45.700000+00:00 2026/12/05/[$LATEST]7e17045af17d40e6aef3c2c0a32116a7 REPORT RequestId: f239f863-99a3-4b8c-ab97-4d2c886558de  Duration: 4312.04 ms     Billed Duration: 4628 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 315.65 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  - AWS SSO 認証と Terraform によるチャットアプリ（CloudFront + S3 + Cognito + API Gateway + Lambda + Bedrock）の構築・デプロイ（STEP 1〜4）
  - 公開 URL からのログイン・チャット動作確認、未認証 API アクセスの `401` 応答確認、CloudWatch Logs での実行ログ・トークン消費量の確認（STEP 5）
  - 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
   - 動作：2026-12-05T13:16:43 (UTC) に `us.amazon.nova-lite-v1:0` を呼び出し、入力 `3` トークン・出力 `305` トークン（合計 `308` トークン）で正常応答を確認。Lambda 実行時間は Duration `4312.04 ms`（Billed Duration `4628 ms`）、割り当てメモリ `128 MB` 中最大 `90 MB` を使用。
  - 公開範囲：CloudFront の画面 URL はインターネット公開されているがセルフサインアップは無効。`terraform.tfvars` の `allowed_emails` に事前登録した Cognito ユーザーのみログイン可能。API Gateway (`/chat`) は Cognito Authorizer で保護されており、未ログイン状態でのアクセスは `401 Unauthorized` で拒否される。
    - 構成（`terraform state list` の 36 リソースとの対応）：
    - 画面配信（静的ホスティング / CDN）：`aws_s3_bucket.website`（および `aws_s3_bucket_public_access_block.website`, `aws_s3_bucket_cors_configuration.website`, `aws_s3_bucket_policy.website`, `aws_s3_object.*`）、`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 認証・ユーザー管理：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API 受付・認可：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`（および `options` / `integration` / `gateway_response.cors`）、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、`aws_lambda_permission.api_gateway`
    - バックエンド推論処理：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - ログ保存：`aws_cloudwatch_log_group.chat_lambda`
    - 月額試算：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 ＝ 20,000 回/月、1 回あたり入力 `3` トークン・出力 `305` トークン（STEP 5 実測値）、モデル `us.amazon.nova-lite-v1:0`（入力 `$0.06` / 100万トークン、出力 `$0.24` / 100万トークン）。
    - Bedrock 推論月額：`20,000 × (3 × $0.00000006 + 305 × $0.00000024)` ＝ **`$1.4676`（約 `$1.47`）**（※会話履歴の蓄積で平均入力が 500 トークンに増えた場合は約 `$2.06`/月）。
    - その他サービス（無料利用枠適用前の概算）：Lambda 約 `$0.20`（11,848 GB-秒）、API Gateway 約 `$0.07`（2万リクエスト）、CloudFront・S3・CloudWatch Logs は `$0.10` 未満（大半が AWS 無料利用枠内に収まる規模）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - 手順の確認・ログ数値からのコスト計算式の整理に AI を使用し、Terraform 計画（`day7.tfplan`）・デプロイ結果・ブラウザログイン・`401` 応答・`terraform state list`・CloudWatch Logs の出力はすべて自分の環境で実行して目視確認した。
- 気づき・疑問：
  - API Gateway 側に Cognito Authorizer を設定しているため、未認証リクエストは Lambda を起動する前段で `401` として遮断され、不要な Lambda 実行コストや Bedrock 課金が発生しない設計になっていることを確認できた。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行： Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
