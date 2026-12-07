# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Releasing state lock. This may take a few moments...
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
- STEP 4 の `cloudfront_distribution_id`：EV81P2H3SV16K
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T06:01:45.791000+00:00 2026/12/07/[$LATEST]ab065a061bcf46ef8da579c629273728 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:01:48.947000+00:00 2026/12/07/[$LATEST]ab065a061bcf46ef8da579c629273728 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いが必要ですか？質問があれば、なんでもどうぞ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 22, "totalTokens": 25, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:01:48.951000+00:00 2026/12/07/[$LATEST]ab065a061bcf46ef8da579c629273728 REPORT RequestId: e116d20f-9f41-4f81-a47e-68081fa42a1a     Duration: 5006.65 ms    Billed Duration: 5351 ms        Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 343.57 ms
```

- 気づき・疑問：メモリなどのことも考えなくてはならず、それも予算に課されることに気づいた。サーバー側で処理をする場合もっと料金が課されそうだと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：デプロイをし、入力しログを見た。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：2026-12-07T06:01:45.791000+00:00 2026/12/07/
公開範囲：自分のみ

| 構成 | 「演習で作るアプリ」の表の役割が、どのリソースにあたるか |
|---|---|
| ブラウザ | AWSリソースではなく、利用者が画面を表示して入力するクライアント |
| CDN | `aws_cloudfront_distribution.website`。画面を配信する |
| ストレージ | `aws_s3_bucket.website`。HTML・JS・画像などを保存する |
| ストレージ内のファイル | `aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]` |
| 認証基盤 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`。Cognitoでログインとトークン発行を行う |
| APIの入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`。APIの受付とトークン検証を行う |
| アプリの処理 | `aws_lambda_function.chat`。入力に応じた処理を実行する |
| LLM API | Lambdaから呼び出すAmazon Bedrock。独立したTerraformリソースは一覧にない |
| ログ | `aws_cloudwatch_log_group.chat_lambda`。Lambdaのログを保存する |
時刻、使ったモデル、トークン数、実行時間

### 月額試算

利用者100人が1日10回、月20日利用すると仮定した。

100人 × 10回/日 × 20日 = 20,000回/月

Bedrockのログから、1回あたりのトークン数は入力3 tokens、出力22 tokensとした。Amazon Nova Liteの単価を入力$0.06／100万tokens、出力$0.24／100万tokensとして計算すると、Bedrockの推論費用は次のとおりである。

入力：
3 × 20,000 = 60,000 tokens

出力：
22 × 20,000 = 440,000 tokens

推論費用：
(60,000 ÷ 1,000,000) × 0.06
＋
(440,000 ÷ 1,000,000) × 0.24
= $0.1092/月

その他のサービスについて、CloudFrontの配信量を1回あたり1 MB、S3の画面ファイルを10 MB、1回の画面表示でS3 GETが3回、CloudWatch Logsを1回あたり1 KBと仮定した。

| サービス | 月額概算 |
|---|---:|
| Amazon Bedrock | $0.109 |
| AWS Lambda | $0.227 |
| API Gateway | $0.070 |
| CloudFront | $1.715 |
| S3 | $0.024 |
| CloudWatch Logs | $0.010 |
| 合計 | 約$2.16 |

以上より、無料利用枠を考慮しない場合の月額費用は、約$2.16と試算できる。

ただし、CloudFrontの転送量、APIレスポンスの大きさ、S3のアクセス回数、ログ量は仮定値である。また、無料利用枠、データ転送、リージョン、実際の会話履歴によって金額は変動する。

- AI ツールを使った箇所と、自分で確かめた範囲：情報収集、文章の整えなど　試算と単価は自分で確かめた。
- 気づき・疑問：会話が重なれば重なるほど料金も増えていくので、AIサービスは講義でも言っていたように金額の予測が難しいと感じた。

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
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
