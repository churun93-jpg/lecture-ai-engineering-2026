# 第7回 解答

## 演習
# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
- STEP 4 の `cloudfront_distribution_id`：E30BKQ46KC9FVI
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T11:02:44.243000+00:00 2026/12/06/[$LATEST]c6c03780b1cb4de4890862654ddae232 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:02:45.109000+00:00 2026/12/06/[$LATEST]c6c03780b1cb4de4890862654ddae232 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have questions or need help with something specific, feel free to let me know. Whether it's about a particular topic, a problem you're facing, or just looking for some information, I'm here to help. 😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 59, "totalTokens": 61, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:02:45.125000+00:00 2026/12/06/[$LATEST]c6c03780b1cb4de4890862654ddae232 REPORT RequestId: b6264640-8bdd-4270-ae53-809e0d21651d    Duration: 2525.10 ms    Billed Duration: 2827 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 301.29 ms
2026-12-06T11:02:52.470000+00:00 2026/12/06/[$LATEST]c6c03780b1cb4de4890862654ddae232 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:02:53.140000+00:00 2026/12/06/[$LATEST]c6c03780b1cb4de4890862654ddae232 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどうされましたか？質問やお手伝いが必要であれば、何でも遠慮なくお知らせください。特定のトピックについて話したい、問題の解決策を探している、あるいは単に情報を探しているなど、何でも構いません。お手伝いできることを喜びに思っています。🤗"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 67, "outputTokens": 69, "totalTokens": 136, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:02:53.144000+00:00 2026/12/06/[$LATEST]c6c03780b1cb4de4890862654ddae232 REPORT RequestId: 7bb4e240-1743-43fa-9b3c-6169ca1b7b7d    Duration: 674.65 ms     Billed Duration: 675 ms Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：
・terraform plan を使うことで、デプロイ前に作成されるリソース数（36件）や、S3の一般公開ブロック・IAMの最小権限（Bedrock呼び出しのみ）・Cognitoの招待制設定などを事前に確認できる安心感を実感した。
・ログを見ると、1回目（コールドスタート：Init Duration: 301.29 ms、Duration: 2525.10 ms）に比べて2回目（ウォーム：Duration: 674.65 ms）は大幅に速くなっている点、また会話履歴が入力に含まれることで inputTokens が 2 → 67 へ増加している点を具体的に観測できた。
・未ログインで API を叩いた際は API Gateway（Cognito Authorizer）の段階で HTTP/2 401 が返され、Lambda 自体は起動されずログにも残らないことを確認できた。
## 宿題

・どこまで進んだか：基礎
・やったこと： 演習の STEP 1〜5 に沿って、AWS SSO で専用アカウントへログインし、state 用 S3 バケット作成・React フロントエンドのビルド・terraform.tfvars の設定・terraform init / fmt / validate / plan / apply による初回デプロイを実施した。公開 URL から招待メールの仮パスワードでログインしてパスワード変更後に2回チャットを送信し、未ログイン API の 401 確認・CloudWatch Logs 確認・terraform state list による構成確認および月額コスト試算を行ったうえで、terraform destroy と state バケット削除による片付けまで完了した。
基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
・動作：
1回目（UTC 2026-12-06T11:02:44Z）：使用モデル us.amazon.nova-lite-v1:0、入力 2 tokens・出力 59 tokens（計 61 tokens）、実行時間 2525.10 ms（Init Duration: 301.29 ms、Billed Duration: 2827 ms、最大メモリ 90 MB / 128 MB）。
2回目（UTC 2026-12-06T11:02:52Z）：使用モデル us.amazon.nova-lite-v1:0、入力 67 tokens・出力 69 tokens（計 136 tokens）、実行時間 674.65 ms（Billed Duration: 675 ms、最大メモリ 90 MB / 128 MB）。
いずれも正常に応答（stopReason: "end_turn"）が返り、2回目では1回目の会話履歴が含まれたことで入力トークンが増えた。
・公開範囲：
画面の URL（CloudFront）：HTTPS でログイン画面には誰でもアクセスできるが、画面ファイルを置く S3 バケット自体は aws_s3_bucket_public_access_block で全項目 true（直接アクセス禁止）になっており、OAC 経由で CloudFront からのみ読み取れる。
サインアップ・ログイン（Cognito）：allow_admin_create_user_only = true に設定されており、画面にサインアップ機能はない。terraform.tfvars の allowed_emails に登録されたユーザーのみがログイン可能。
API（API Gateway）：POST /prod/chat に COGNITO_USER_POOLS の Authorizer が設定されており、ログインしていない状態（トークンなし）では HTTP/2 401（UnauthorizedException）が返り、チャット送信・Lambda 実行・Bedrock 呼び出しはできない。
・構成（terraform state list で確認したリソースとの対応）：
画面の配信（CloudFront）：aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website
画面ファイルの保存（S3）：aws_s3_bucket.website、aws_s3_bucket_public_access_block.website、aws_s3_bucket_policy.website、aws_s3_bucket_cors_configuration.website、aws_s3_object.index_html、aws_s3_object.config_js、aws_s3_object.frontend["assets/index-CcxwEGk7.css"]、aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
利用者の認証（Cognito）：aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]
API の入口（API Gateway）：aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_integration.chat_post、aws_api_gateway_authorizer.cognito、aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod（および CORS 用 options・gateway_response 一式）
アプリの処理（Lambda・IAM）：aws_lambda_function.chat、aws_lambda_permission.api_gateway、aws_iam_role.chat_lambda、aws_iam_role_policy.chat_lambda_bedrock、aws_iam_role_policy_attachment.chat_lambda_basic
回答の生成（Amazon Bedrock）：aws_lambda_function.chat の環境変数 MODEL_ID（us.amazon.nova-lite-v1:0）および aws_iam_role_policy.chat_lambda_bedrock
ログ（CloudWatch Logs）：aws_cloudwatch_log_group.chat_lambda（保持期間 7 日）
（別管理）Terraform state 保存用 S3 バケット：simplechat-tfstate-<ACCOUNT_ID>-us-east-1
・月額試算（無料利用枠を引く前の推論費用）：
モデル：us.amazon.nova-lite-v1:0（Amazon Nova Lite・米国クロスリージョン推論・Standard 従量料金）
単価（Amazon Bedrock 料金ページ／講義資料確認値）：入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークン
仮定する月間質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回 / 月
① 今回の実測（2回目・会話履歴1往復込み）をそのまま当てはめた場合（入力 67 tokens / 回、出力 69 tokens / 回）：
月間入力：67 × 20,000 = 1,340,000 tokens（1.34M）→ 1.34 × $0.06 = $0.0804
月間出力：69 × 20,000 = 1,380,000 tokens（1.38M）→ 1.38 × $0.24 = $0.3312
推論の月額合計：約 $0.41 / 月（$0.4116）
② 会話が長くなり講義例と同規模になった場合（入力 2,000 tokens / 回、出力 500 tokens / 回 → 月間 入力 40M・出力 10M）：
推論の月額合計：40 × $0.06 + 10 × $0.24 = $2.40 + $2.40 = $4.80 / 月
※上記は推論 API のみの金額であり、実際にはこれに加えて Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用量に応じた料金が別途発生する（無料利用枠の条件は別途確認が必要）。
・AI ツールを使った箇所と、自分で確かめた範囲：
AI ツールを使った箇所：手順の整理、lectures/07/answer.md の記述構成の整理、および月額試算の計算検算の補助。
自分で確かめた範囲：AWS アクセスポータルへの初回ログイン、Codespaces の Rebuild、AWS SSO ログインとアカウント ID 確認、terraform.tfvars の設定、すべてのコマンドの実行（setup-state-bucket.sh、npm run build、terraform init/fmt/validate/plan/apply/destroy、delete-state-bucket.sh）、plan における 36 リソースと権限・公開設定の目視確認、ブラウザでのログイン・パスワード設定・チャット応答確認、curl による 401 確認、CloudWatch Logs と terraform state list の確認、および片付けの完了確認。
・気づき・疑問：
サーバーレス構成（CloudFront + S3 + Cognito + API Gateway + Lambda + Bedrock）を Terraform で一括管理すると、初回デプロイから安全な削除（destroy）まで再現性高く実行できることを体験できた。
会話履歴が増えるにつれて毎回の入力トークン数が累積するため、チャットアプリを実運用する際は会話履歴の保持件数や要約、出力トークン上限（maxTokens）、予算アラートやレート制限とセットでコスト管理を設計する必要があると実感した。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
EOF