# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：
  `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：
  `E1BAK46U5WUM7R`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  `HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
  （回答本文を除き、必要な項目を記録）

```text
2026-12-07 04:56 UTC  Using model: us.amazon.nova-lite-v1:0
Bedrock response usage: inputTokens=2, outputTokens=34
REPORT Duration: 2637.80 ms, Billed Duration: 3036 ms, Memory Size: 128 MB, Max Memory Used: 90 MB, Init Duration: 397.25 ms
```

（以下の長い貼り付けは STEP 4 の apply 出力で、Lambda のログではありません）

```text
terraform apply day7.tfplan
terraform output
aws_cloudfront_origin_access_control.website: Creating...
aws_api_gateway_rest_api.chatbot: Creating...
aws_iam_role.chat_lambda: Creating...
aws_cloudwatch_log_group.chat_lambda: Creating...
aws_cognito_user_pool.chatbot: Creating...
aws_s3_bucket.website: Creating...
aws_cloudfront_origin_access_control.website: Creation complete after 1s [id=E22K3E3EHVL7BT]
aws_cloudwatch_log_group.chat_lambda: Creation complete after 2s [id=/aws/lambda/simplechat-chat]
aws_iam_role.chat_lambda: Creation complete after 2s [id=simplechat-chat-lambda-role]
aws_iam_role_policy_attachment.chat_lambda_basic: Creating...
aws_iam_role_policy.chat_lambda_bedrock: Creating...
aws_api_gateway_rest_api.chatbot: Creation complete after 2s [id=luhsf57zja]
aws_api_gateway_resource.chat: Creating...
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]: Creating...
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]: Creating...
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]: Creation complete after 1s [id=aggr-luhsf57zja-DEFAULT_5XX]
aws_api_gateway_resource.chat: Creation complete after 1s [id=lho4di]
aws_api_gateway_method.options["chat"]: Creating...
aws_api_gateway_method.options["root"]: Creating...
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]: Creation complete after 1s [id=aggr-luhsf57zja-DEFAULT_4XX]
aws_cognito_user_pool.chatbot: Creation complete after 3s [id=us-east-1_jGB6kByNf]
aws_api_gateway_authorizer.cognito: Creating...
aws_cognito_user.allowed[0]: Creating...
aws_cognito_user_pool_client.chatbot: Creating...
aws_iam_role_policy_attachment.chat_lambda_basic: Creation complete after 1s [id=simplechat-chat-lambda-role/arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole]
aws_api_gateway_method.options["root"]: Creation complete after 0s [id=agm-luhsf57zja-x5ynvczsx9-OPTIONS]
aws_api_gateway_method.options["chat"]: Creation complete after 0s [id=agm-luhsf57zja-lho4di-OPTIONS]
aws_api_gateway_method_response.options["chat"]: Creating...
aws_api_gateway_integration.options["chat"]: Creating...
aws_api_gateway_method_response.options["root"]: Creating...
aws_api_gateway_integration.options["root"]: Creating...
aws_iam_role_policy.chat_lambda_bedrock: Creation complete after 1s [id=simplechat-chat-lambda-role:bedrock-invoke]
aws_lambda_function.chat: Creating...
aws_cognito_user_pool_client.chatbot: Creation complete after 0s [id=59n2h2ulmi54etbqb5t9lspd03]
aws_api_gateway_method_response.options["chat"]: Creation complete after 0s [id=agmr-luhsf57zja-lho4di-OPTIONS-204]
aws_api_gateway_authorizer.cognito: Creation complete after 0s [id=7wnzmy]
aws_api_gateway_method.chat_post: Creating...
aws_api_gateway_integration.options["root"]: Creation complete after 1s [id=agi-luhsf57zja-x5ynvczsx9-OPTIONS]
aws_api_gateway_integration.options["chat"]: Creation complete after 1s [id=agi-luhsf57zja-lho4di-OPTIONS]
aws_api_gateway_method_response.options["root"]: Creation complete after 1s [id=agmr-luhsf57zja-x5ynvczsx9-OPTIONS-204]
aws_api_gateway_integration_response.options["chat"]: Creating...
aws_api_gateway_integration_response.options["root"]: Creating...
aws_api_gateway_method.chat_post: Creation complete after 1s [id=agm-luhsf57zja-lho4di-POST]
aws_api_gateway_integration_response.options["chat"]: Creation complete after 0s [id=agir-luhsf57zja-lho4di-OPTIONS-204]
aws_api_gateway_integration_response.options["root"]: Creation complete after 0s [id=agir-luhsf57zja-x5ynvczsx9-OPTIONS-204]
aws_cognito_user.allowed[0]: Creation complete after 1s [id=<USER_POOL_ID>/<EMAIL>]
aws_s3_bucket.website: Creation complete after 6s [id=simplechat-web-21e340070fbcf7a92e9c0548ba]
aws_s3_bucket_public_access_block.website: Creating...
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]: Creating...
aws_s3_bucket_cors_configuration.website: Creating...
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]: Creating...
aws_s3_object.index_html: Creating...
aws_cloudfront_distribution.website: Creating...
aws_s3_bucket_public_access_block.website: Creation complete after 1s [id=simplechat-web-21e340070fbcf7a92e9c0548ba]
aws_s3_object.index_html: Creation complete after 1s [id=simplechat-web-21e340070fbcf7a92e9c0548ba/index.html]
aws_s3_bucket_cors_configuration.website: Creation complete after 1s [id=simplechat-web-21e340070fbcf7a92e9c0548ba]
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]: Creation complete after 2s [id=simplechat-web-21e340070fbcf7a92e9c0548ba/assets/index-CcxwEGk7.css]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]: Creation complete after 2s [id=simplechat-web-21e340070fbcf7a92e9c0548ba/assets/index-Y9S7VBKr.js]
aws_lambda_function.chat: Still creating... [00m10s elapsed]
aws_cloudfront_distribution.website: Still creating... [00m10s elapsed]
aws_lambda_function.chat: Creation complete after 17s [id=simplechat-chat]
aws_lambda_permission.api_gateway: Creating...
aws_api_gateway_integration.chat_post: Creating...
aws_api_gateway_integration.chat_post: Creation complete after 1s [id=agi-luhsf57zja-lho4di-POST]
aws_api_gateway_deployment.chatbot: Creating...
aws_lambda_permission.api_gateway: Creation complete after 1s [id=AllowAPIGatewayInvoke]
aws_api_gateway_deployment.chatbot: Creation complete after 1s [id=gv7mjh]
aws_api_gateway_stage.prod: Creating...
aws_api_gateway_stage.prod: Creation complete after 1s [id=ags-luhsf57zja-prod]
aws_s3_object.config_js: Creating...
aws_s3_object.config_js: Creation complete after 1s [id=simplechat-web-21e340070fbcf7a92e9c0548ba/config.js]
aws_cloudfront_distribution.website: Still creating... [00m20s elapsed]
aws_cloudfront_distribution.website: Still creating... [00m30s elapsed]
aws_cloudfront_distribution.website: Still creating... [00m40s elapsed]
aws_cloudfront_distribution.website: Still creating... [00m50s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m00s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m10s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m20s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m30s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m40s elapsed]
aws_cloudfront_distribution.website: Still creating... [01m50s elapsed]
aws_cloudfront_distribution.website: Still creating... [02m00s elapsed]
aws_cloudfront_distribution.website: Still creating... [02m10s elapsed]
aws_cloudfront_distribution.website: Still creating... [02m20s elapsed]
aws_cloudfront_distribution.website: Still creating... [02m30s elapsed]
aws_cloudfront_distribution.website: Still creating... [02m40s elapsed]
aws_cloudfront_distribution.website: Creation complete after 2m49s [id=E1BAK46U5WUM7R]
data.aws_iam_policy_document.website_bucket: Reading...
data.aws_iam_policy_document.website_bucket: Read complete after 0s [id=1304270738]
aws_s3_bucket_policy.website: Creating...
aws_s3_bucket_policy.website: Creation complete after 1s [id=simplechat-web-21e340070fbcf7a92e9c0548ba]
Releasing state lock. This may take a few moments...

Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

Outputs:

api_gateway_url = "<API_GATEWAY_URL>"
aws_account_id = "<ACCOUNT_ID>"
aws_region = "us-east-1"
chat_api_endpoint = "<CHAT_API_ENDPOINT>"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E1BAK46U5WUM7R"
cloudfront_url = "<CLOUDFRONT_URL>"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "59n2h2ulmi54etbqb5t9lspd03"
user_pool_id = "us-east-1_jGB6kByNf"
website_bucket_name = "<WEBSITE_BUCKET>"
api_gateway_url = "<API_GATEWAY_URL>"
aws_account_id = "<ACCOUNT_ID>"
aws_region = "us-east-1"
chat_api_endpoint = "<CHAT_API_ENDPOINT>"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E1BAK46U5WUM7R"
cloudfront_url = "<CLOUDFRONT_URL>"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "59n2h2ulmi54etbqb5t9lspd03"
user_pool_id = "us-east-1_jGB6kByNf"
website_bucket_name = "<WEBSITE_BUCKET>"

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：STEP 5 まで実施。ログイン後の質問・回答を確認し、ログイン前の API が `HTTP/2 401` を返すことも確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-07 04:56 UTC に `us.amazon.nova-lite-v1:0` で実行。入力 2 トークン、出力 34 トークン、Lambda の `Duration` は 2637.80 ms（約 2.64 秒）、`Max Memory Used` は 90 MB。
  - 公開範囲：画面は CloudFront で配信されるが、利用には Cognito のログインが必要。ログインできるのは `allowed_emails` に登録した利用者のみ。未ログインで API を呼び出すと `HTTP/2 401` が返ることを確認した。画面 URL は記載しない。
  - 構成：画面配信＝`aws_cloudfront_distribution.website`、画面保存＝`aws_s3_bucket.website`、認証＝`aws_cognito_user_pool.chatbot` と `aws_cognito_user.allowed`、API 入口＝`aws_api_gateway_rest_api.chatbot`、処理＝`aws_lambda_function.chat`、回答生成＝Amazon Bedrock（Nova Lite。IAM 権限は `aws_iam_role_policy.chat_lambda_bedrock`）、ログ＝`aws_cloudwatch_log_group.chat_lambda`。state は別の S3 バケットに保存。
  - 月額試算：月 20,000 回（problem.md の例：利用者 100 人 × 1 日 10 回 × 20 日）、1 回あたり入力 2・出力 34 トークンが続くと仮定。us-east-1 の Nova Lite オンデマンド単価（入力 $0.06／100 万トークン、出力 $0.24／100 万トークン）で、入力 $0.0024 + 出力 $0.1632 = **推論月額 $0.1656（約 $0.17）**。1 回の短い質問の実測値を使った概算であり、会話履歴が増えると入力トークン数・料金も増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の費用は含まない。単価は [Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/) を参照。
- AI ツールを使った箇所と、自分で確かめた範囲：AI を使って授業用 AWS SSO にログインし、CloudWatch Logs の必要な数値を抽出、料金ページの単価を確認した。Terraform state と AWS アカウントが一致することも確認。本人は STEP 5 でログイン後の質問・回答を確認した。
- 気づき・疑問：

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
