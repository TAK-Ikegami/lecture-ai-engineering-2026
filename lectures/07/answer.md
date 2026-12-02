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
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E3AT1UJ566QO48"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

2026-12-02T16:15:26.255000+00:00 2026/12/02/[$LATEST]fb2e8f5b6fd841c0b45c56f99dff74b2 Using model: us.amazon.nova-lite-v1:0
2026-12-02T16:15:30.988000+00:00 2026/12/02/[$LATEST]fb2e8f5b6fd841c0b45c56f99dff74b2 Bedrock response: {"output": {"message": {"content": [{"text": "リーマン予測（Riemann Hypothesis）は、数学における最も重要な未解決問題の1つで、素数の分布に関する重要な予測です。リーマン予測は、ゼータ関数（ζ関数）の零点に関連しており、その正確な解法は数論や複素解析学の深い理解に大きく貢献すると考えられています。\n\nリーマン予測を簡単に説明すると、次のようになります：\n\n1. **ゼータ関数と零点**: リーマンゼータ関数は、複素数sに対して以下のように定義されます：\n   \\[\n   \\zeta(s) = \\sum_{n=1}^{\\infty} \\frac{1}{n^s}\n   \\]\n   この関数は、複素数平面上で定義され、sの実部が1より大きい場合は収束します。ゼータ関数の零点とは、この関数が0になる複素数sの値のことです。\n\n2. **主要な零点**: リーマン予測は、ゼータ関数の非自明な零点（つまり、sが実数でない零点）に関するものです。これらの零点は、sの実部が1/2の線上にあります。リーマン予測は、これらの零点のすべてがsの実部が1/2であると予測しています。\n\n3. **正確な予測**: 正確なリーマン予測は以下の通りです：\n   * すべての非自明な零点sは、sの実部が1/2である必要があります。\n\nリーマン予測は、1859年にベルンハルト・リーマンによって初めて提唱されました。この予測は、素数の分布の理解に大きな影響を与えるとされ、多くの数学者がその解法に取り組んできましたが、まだ解決されていません。\n\nリーマン予測を解くための一般的なアプローチには、以下のようなものがあります：\n\n- **解析的数論のテクニックの応用**: リーマンゼータ関数の性質やその零点を研究するための様々な解析的テクニックを用いることです。\n- **関数解析学**: ゼータ関数や関連する関数の解"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 9, "outputTokens": 512, "totalTokens": 521, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T16:15:30.997000+00:00 2026/12/02/[$LATEST]fb2e8f5b6fd841c0b45c56f99dff74b2 REPORT RequestId: b169a091-ae53-4ac9-b4c5-d54b71a4491c       Duration: 6603.89 ms    Billed Duration: 6969 ms        Memory Size: 128 MB     Max Memory Used: 90 MB     Init Duration: 364.84 ms

- 気づき・疑問：GUIでAWSの環境を構築したことがあったが、terraformによる構築は新鮮だった。環境の保存や流用に有効と考える

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
  URL/認証：登録したメールと、仮パスワードでのみログインできた。
  質問と回答：質問への回答を確認しました。
  ログ
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
　動作：ログで確かめたこと
　　　時刻：2026-12-02T16:15:24.023Z
　　　使ったモデル：Using model: us.amazon.nova-lite-v1:0
　　　トークン数；    "usage": {
        "inputTokens": 9,
        "outputTokens": 512,
        "totalTokens": 521,
　　　実行時間：Duration: 6603.89 ms	Billed Duration: 6969 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 364.84 ms

　公開範囲：
　　　Cognitoに登録されたID(メールアドレス)からのアクセス可能。
　構成：
演習アプリの画面配信は、CloudFrontの aws_cloudfront_distribution.website が担当する。画面ファイルの保存先はS3の aws_s3_bucket.website であり、HTML、JavaScript、CSSなどは aws_s3_object.index_html、aws_s3_object.config_js、aws_s3_object.frontend[...] によって配置されている。
ユーザー認証とトークン発行は、Cognitoの aws_cognito_user_pool.chatbot と aws_cognito_user_pool_client.chatbot が担当する。登録を許可されたユーザーは aws_cognito_user.allowed[0] である。
APIの入口はAPI Gatewayの aws_api_gateway_rest_api.chatbot であり、aws_api_gateway_resource.chat によってチャット用のパスが作成され、aws_api_gateway_method.chat_post によってPOSTリクエストが定義されている。Cognitoのトークン検証は aws_api_gateway_authorizer.cognito が担当する。
API GatewayからLambdaへの接続は aws_api_gateway_integration.chat_post が担当し、チャット処理はLambdaの aws_lambda_function.chat が実行する。Lambdaには、aws_iam_role.chat_lambda によって実行ロールが割り当てられ、Bedrock呼び出し用の権限として aws_iam_role_policy.chat_lambda_bedrock が設定されている。
LambdaからAmazon Bedrockを呼び出して回答を生成する。ただし、BedrockはTerraformで作成するAWSリソースとして一覧に表示されておらず、LambdaのプログラムからAPIを呼び出して利用する。Lambdaの実行ログは、CloudWatch Logsの aws_cloudwatch_log_group.chat_lambda に保存される。
　　　
　月額計算：
月間利用者を100人、1人あたり1日10回、月20日利用すると仮定した。この場合の質問数は、
100×10×20=20,000回／月
である。STEP 5のログから、1回あたりの平均を入力2,000トークン、出力500トークンと仮定すると、月間の入力は40Mトークン、出力は10Mトークンとなる。
使用モデルは terraform output model_id で確認する。Amazon Nova Liteの入力単価を
0.06／100万トークン、出力単価を0.24／100万トークンとすると、Bedrockの推論費用は、40×0.06+10×0.24=$4.80／月となる。
- AI ツールを使った箇所と、自分で確かめた範囲：構成と月額計算はAIを使用。他は自分で確かめた。
- 気づき・疑問：AWSのGUIで全体像をグラフィカルに確認できれば、使いやすいが。。。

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

- 片付けの状況：後で行う（予定の時期：12/13）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
