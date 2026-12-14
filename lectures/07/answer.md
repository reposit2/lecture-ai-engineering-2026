# 第7回 解答

## 演習

### STEP 3：Terraformの変更計画

- **planの最後の行：**

```text
Plan: 36 to add, 0 to change, 0 to destroy.
```

- **planのうち、`aws_lambda_function.chat`のブロック：**

以下は`terraform show -no-color day7.tfplan`から取得した設定であり、AWSアカウントIDは匿名化した。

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

**確認結果：** 36リソースの新規作成、変更0件、削除0件の計画であった。LambdaのランタイムはPython 3.14、メモリは128 MB、タイムアウトは30秒、モデルはAmazon Nova Liteであった。

### STEP 4：デプロイ

- **`terraform apply`の最後の行：**

`terraform apply day7.tfplan`を実行したが、Codespacesの接続が切断され、`Apply complete!`の行を保存できなかった。一方、再接続後にTerraformのoutputを取得でき、`terraform plan -detailed-exitcode`の終了コードが`0`であること、および次の結果を確認した。

```text
No changes. Your infrastructure matches the configuration.
```

- **`cloudfront_distribution_id`：**

```text
E2JLQ9CO44MBSF
```

### STEP 5：動作確認

- **ログイン前のAPIの結果（`curl`の1行目）：**

```text
HTTP/2 401
```

- **LambdaのCloudWatch Logs（STEP 5の手順7で取得した実際の3行）：**

```text
2026-12-14T10:27:21.163000+00:00 2026/12/14/[$LATEST]06556f66ff9444ad942cbe08dd7a38dd Using model: us.amazon.nova-lite-v1:0
2026-12-14T10:27:22.149000+00:00 2026/12/14/[$LATEST]06556f66ff9444ad942cbe08dd7a38dd Bedrock response: {"output": {"message": {"content": [{"text": "Amazon Bedrock is a managed service provided by Amazon Web Services (AWS) that offers a foundation for building, sharing, and scaling generative AI applications. It simplifies the process of developing, experimenting with, and deploying generative models, which are capable of tasks such as text generation, image creation, and more. Amazon Bedrock aims to lower the barriers to entry for businesses and developers by providing pre-trained models, infrastructure, and tools that facilitate the creation of AI-driven applications without requiring deep expertise in machine learning."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 104, "totalTokens": 114, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T10:27:22.164000+00:00 2026/12/14/[$LATEST]06556f66ff9444ad942cbe08dd7a38dd REPORT RequestId: 647e1ecd-4001-499e-8df2-6219ca88669b    Duration: 2627.99 ms    Billed Duration: 2942 ms        Memory Size: 128 MB    Max Memory Used: 90 MB   Init Duration: 313.28 ms
```

上記ログから、**モデル`us.amazon.nova-lite-v1:0`、入力10トークン、出力104トークン、合計114トークン、Lambda実行時間2,627.99 ms**を確認した。

ChromeでCloudFrontのWebページを開き、Cognitoでログインした後、次の質問を送信した。

> What is Amazon Bedrock? Please explain briefly.

Amazon Bedrockの概要を説明する英文の回答が正常に表示され、CloudWatch Logsの回答本文と一致していた。

- **気づき・疑問：**

Terraformのplanでは、AWSへの適用前にリソースやIAM権限を確認できた。認証なしのAPI呼び出しはHTTP 401で拒否され、Cognito認証後のWeb画面では回答が表示された。ブラウザ版Codespacesでは接続切断や停止が繰り返されたが、Mac版VS Codeから既存のCodespaceに接続することで作業を継続できた。

## 宿題

- **どこまで進んだか：基礎**
- **やったこと：** AWS SSOでStudentロールにログインし、Terraformでチャットアプリをデプロイした。CloudFrontのWeb画面、Cognito認証、API Gatewayのアクセス制御、LambdaからのBedrock呼び出し、CloudWatch Logsを確認した。

### 基礎の記録

#### 1. 動作確認

ChromeブラウザからCloudFront経由でチャットアプリにアクセスし、Cognito認証後に「What is Amazon Bedrock? Please explain briefly.」と質問した。Amazon Bedrockの概要を説明する英文の回答が正常に表示された。

#### 2. 公開範囲・認証

WebページはCloudFront経由で配信され、配信元のS3バケットは一般公開されていない。**Webページへのアクセスと、チャットAPIの利用権限は別である。** チャットAPIのPOSTメソッドにはCognito認証が設定されており、認証なしのリクエストはHTTP 401で拒否された。チャットアプリの利用者はTerraformの`allowed_emails`に登録されたメールアドレスに制限される。

#### 3. AWS構成

| AWSサービス | 役割 |
|---|---|
| CloudFront | Webページの配信 |
| S3 | フロントエンドファイルとTerraform stateの保存 |
| Cognito | 利用者の認証 |
| API Gateway | チャットAPIの公開と認証 |
| Lambda | Python 3.14によるリクエスト処理 |
| Amazon Bedrock | Amazon Nova Liteによる回答生成 |
| CloudWatch Logs | Lambda実行ログの記録・確認 |

#### 4. 月額推論費用の試算

CloudWatch Logsで実測した**入力10トークン、出力104トークン／リクエスト**を用いた。月間利用量は**100リクエスト／日 × 30日 = 3,000リクエスト**と仮定した。

試算単価はAmazon Nova Liteのオンデマンドテキスト推論について、入力100万トークン当たり**0.06 USD**、出力100万トークン当たり**0.24 USD**とした（出典：[Amazon Bedrock公式料金表](https://aws.amazon.com/bedrock/pricing/)）。

| 項目 | 計算 | 結果 |
|---|---|---:|
| 月間入力 | 10 × 3,000 | 30,000トークン |
| 月間出力 | 104 × 3,000 | 312,000トークン |
| 入力料金 | 30,000 ÷ 1,000,000 × 0.06 | 0.00180 USD |
| 出力料金 | 312,000 ÷ 1,000,000 × 0.24 | 0.07488 USD |
| **合計** | 入力料金＋出力料金 | **0.07668 USD／月** |

したがって、この利用条件での**Bedrock推論料金は約0.077 USD／月**と試算された。これは短い質問・回答のトークン数が続くと仮定した概算であり、会話履歴や質問内容により実際の利用量は変動する。また、CloudFront、API Gateway、Lambda、S3などの料金は含まない。

- **AIツールを使用した箇所と、自分で確かめた範囲：**

ChatGPTを使用して、Codespaces接続問題の切り分け、AWS SSO・Terraformの操作手順の確認、ログの解釈、費用計算、提出文の整理を行った。一方、AWSへのログイン、Terraformのplan・apply、Cognitoへのログイン、ブラウザからの質問送信、HTTP 401の確認、CloudWatch Logsの取得は自分で実行・確認した。

- **気づき・疑問：**

TerraformのstateをS3に保存していたため、Codespacesの再起動後も同じAWSリソースを管理できた。また、Codespacesを停止してもAWSのリソースと料金は自動的には停止しないため、利用終了時に明示的な削除が必要であることが分かった。未認証のAPIリクエストがLambdaを呼び出す前にAPI Gatewayで拒否される点も、アクセス制御上重要だと理解した。

### 実装 の記録

<!-- 基礎のみで提出するため未実施。 -->

- 変更したところと理由：未実施
- planの差分（最後の行と、変わるリソース）：未実施
- 変更の前後の結果（同じ質問での違い）：未実施
- 戻し方と、戻した結果：未実施

### 発展1 の記録

<!-- 基礎のみで提出するため未実施。 -->

- 接続先と、使ったモデル：未実施
- APIの仕様（認証・リクエストとレスポンスの形）：未実施
- APIキーの渡し方：未実施
- 観測した失敗と、その原因・修正の根拠：未実施
- 動作の結果（Lambdaのログなど）：未実施
- 元に戻した結果：未実施

### 発展2 の記録

<!-- 基礎のみで提出するため未実施。 -->

- 2-1 判断の基準（Greenを出す前に決めたもの）：未実施
- 2-1 Greenの変更：未実施
- 2-1 各段階のplanの最後の行（エイリアス化・カナリア・切り替え・切り戻し）：未実施
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：未実施
- 2-1 切り替えたか、切り戻したか、その理由：未実施
- 2-1 切り戻しにかかった時間：未実施
- 2-1 Terraformを通さずに切り戻したときのplanと、どちらにそろえたか：未実施
- 2-2 使ったAIと、指示（貼り付け）：未実施
- 2-2 ① デプロイの報告と、自分の判断：未実施
- 2-2 ② カナリアの状況の報告と、自分の判断：未実施
- 2-2 ③ 切り替えの報告と、自分の判断：未実施
- 2-2 AIの誤り・ルールに反した動き、自分で行った2-1との違い：未実施

## 片付け

<!-- 削除が完了するまでは「済」にしない。実際の実行結果を確認後に書き換える。 -->

- 片付けの状況：**済（2026年12月14日）**
- `terraform destroy`の最後の行：
Destroy complete! Resources: 36 destroyed.
- state用のバケットの削除（`delete-state-bucket.sh`の最後の行）：
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
