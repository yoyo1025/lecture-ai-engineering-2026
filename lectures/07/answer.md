# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行 `Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック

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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行 `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id` `E3VBCG49WRN521`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目） `HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）

```text
2026-12-21T05:48:04.824000+00:00 2026/12/21/[$LATEST]62320ae45d5d49539c75a5f1ec1eab35 Using model: us.amazon.nova-lite-v1:0
2026-12-21T05:48:05.755000+00:00 2026/12/21/[$LATEST]62320ae45d5d49539c75a5f1ec1eab35 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなことをお手伝いできるでしょうか？何か質問や話したいことがありましたら、遠慮なく教えてくださいね。元気に過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 40, "totalTokens": 42, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-21T05:48:05.766000+00:00 2026/12/21/[$LATEST]62320ae45d5d49539c75a5f1ec1eab35 REPORT RequestId: 7345a18f-d285-4151-829e-63b38c5113f7     Duration: 2723.56 ms    Billed Duration: 3070 ms        Memory Size: 128 MB     Max Memory Used: 91 MB   Init Duration: 346.34 ms
2026-12-21T05:48:15.205000+00:00 2026/12/21/[$LATEST]62320ae45d5d49539c75a5f1ec1eab35 Using model: us.amazon.nova-lite-v1:0
2026-12-21T05:48:17.458000+00:00 2026/12/21/[$LATEST]62320ae45d5d49539c75a5f1ec1eab35 Bedrock response: {"output": {"message": {"content": [{"text": "サイバーエージェント株式会社（CyberAgent, Inc.）は、日本のインターネット関連企業で、1995年に設立されました。以下は、サイバーエージェントに関するいくつかの重要なポイントです：\n\n### 会社概要\n- **設立**: 1995年\n- **創業者**: 藤田晋\n- **業種**: インターネットサービス、広告、プロダクト開発、デジタルマーケティング、金融テクノロジーなど\n- **本社**: 東京都千代田区\n\n### 主要サービスと事業\n1. **インターネットサービス**:\n   - **サイバーエージェント**: ポータルサイト「サイバーエージェントネットワーク」を運営。\n   - **サイバーエージェントグループ**: 様々なインターネットサービスを提供。\n\n2. **広告**:\n   - **サイバーエージェントアドネットワーク**: デジタル広告の企画・運用を行う。\n\n3. **プロダクト開発**:\n   - 様々な分野でアプリケーションやサービスを開発。例えば、ソーシャルゲームやフィンテックサービスなど。\n\n4. **デジタルマーケティング**:\n   - デジタルマーケティングソリューションを提供。\n\n5. **金融テクノロジー（フィンテック）**:\n   - 金融サービスや決済サービスの開発に注力。\n\n### 投資と提携\nサイバーエージェントは、さまざまな企業に出資や投資をしており、特にスタートアップ企業に対して積極的です。これにより、新しいテクノロジーやビジネスモデルを積極的に取り入れ、成長を加速させています。\n\n### 最近の動向\nサイバーエージェントは常に新しいビジネス分野に進出し、技術革新を追い求めています。例えば、最近では金融テクノロジーやブロックチェーン技術、AIなどにも力を入れています。\n\nサイバーエージェントは、インターネットの黎明期から日本で活躍する企業の一つで、今もなおイノベーションを続けています。興味があれば、公式ウェブサイトやニュースリリースも参考にしてみてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 55, "outputTokens": 461, "totalTokens": 516, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-21T05:48:17.465000+00:00 2026/12/21/[$LATEST]62320ae45d5d49539c75a5f1ec1eab35 REPORT RequestId: 6de8289a-a9d7-4f4e-896d-35313f16cdee     Duration: 2259.72 ms    Billed Duration: 2260 ms        Memory Size: 128 MB     Max Memory Used: 91 MB
```

- 気づき・疑問
  - 初回デプロイ後にログイン用メールアドレスを変更すると、plan に `Plan: 1 to add, 0 to change, 1 to destroy.` と表示された。置き換え対象は `aws_cognito_user.allowed[0]` の 1 件で、再適用の結果は `Apply complete! Resources: 1 added, 0 changed, 1 destroyed.` だった。
  - ログイン後は `us.amazon.nova-lite-v1:0` から 2 回とも回答が返った。CloudWatch Logs では、1 回目が入力 2・出力 40 トークン、実行時間 2723.56 ms、2 回目が入力 55・出力 461 トークン、実行時間 2259.72 ms だった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- **どこまで進んだか** 発展2の2-2まで完了した。
- **やったこと** 演習でチャットアプリを AWS の `us-east-1` にデプロイした。ブラウザーでログインして質問を送り、認証情報を付けない API リクエストの結果を確認した。演習のログから推論の月額を試算した。実装では出力トークンの上限を変更し、同じ質問への回答を比較してから元の設定に戻した。発展1では Gemini API に接続先を切り替え、デプロイ後の Lambda で回答と会話履歴を確認した。発展2の2-1ではバージョン2への配信を段階的に増やし、切り戻しと Terraform の差分検出を確認した。2-2では Codex の報告を3回確認し、短い出力上限で回答が途中終了した新版から切り戻した。

### 基礎の記録

#### 動作

ログイン後に送った2回の質問に、Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）から回答が返った。時刻は CloudWatch Logs の `Using model` の行を日本時間に換算し、トークン数は `usage`、実行時間は `REPORT` の `Duration` から取得した。

| 呼び出し時刻（JST） | 入力トークン | 出力トークン | 合計トークン | Lambda 実行時間 |
|---|---:|---:|---:|---:|
| 2026-12-21 14:48:04.824 | 2 | 40 | 42 | 2,723.56 ms |
| 2026-12-21 14:48:15.205 | 55 | 461 | 516 | 2,259.72 ms |

#### 公開範囲

- **画面** CloudFront の URL を知っていれば、ログイン前でもサインイン画面を開ける。画面ファイルを置く S3 バケットでは、パブリックアクセスをブロックしている。
- **チャット API** `POST /chat` には有効な Cognito のトークンが必要。認証情報を付けずに `curl` で呼ぶと `HTTP/2 401` が返った。API Gateway で認証するため、このリクエストは Lambda に渡らない。
- **サインアップ** 利用者自身による新規登録は無効で、`allowed_emails` に指定して Cognito に登録したユーザーがログインできる。

#### 構成

初回の plan・apply と Terraform の定義から、アプリの役割とリソースを対応づけた。

| 役割 | リソース・設定 |
|---|---|
| 画面配信 | CloudFront の `aws_cloudfront_distribution.website` が S3 の静的ファイルを配信する。 |
| 画面ファイルの保存 | S3 の `aws_s3_bucket.website` に `aws_s3_object.index_html`、`aws_s3_object.frontend`、`aws_s3_object.config_js` を保存する。 |
| ログイン | Cognito の `aws_cognito_user_pool.chatbot` と `aws_cognito_user_pool_client.chatbot` を使う。招待するユーザーは `aws_cognito_user.allowed` で登録する。 |
| API の入口 | `aws_api_gateway_rest_api.chatbot` の `POST /chat` を `aws_api_gateway_authorizer.cognito` で認証し、`aws_api_gateway_integration.chat_post` で Lambda に渡す。 |
| チャット処理 | `aws_lambda_function.chat`（`simplechat-chat`）が質問と会話履歴を受け取り、Bedrock を呼び出す。 |
| 回答の生成 | Bedrock の `us.amazon.nova-lite-v1:0` を Lambda の `MODEL_ID` で指定し、`aws_iam_role_policy.chat_lambda_bedrock` で呼び出し権限を付ける。 |
| ログ | `aws_cloudwatch_log_group.chat_lambda`（`/aws/lambda/simplechat-chat`）にモデル名、応答、実行時間などを記録する。 |
| Terraform の state | `setup-state-bucket.sh` で専用の S3 バケットを用意し、Terraform の S3 バックエンドに指定する。 |

#### 月額試算

教材の例に沿って、100人が1日10回、月20日使うと仮定した。月間の質問数は20,000回。実測2回の平均は、1回あたり入力28.5トークン、出力250.5トークンだった。

`us-east-1` から米国内のクロスリージョン推論プロファイルを呼び出す場合は、呼び出し元リージョンの単価が適用される。AWS の公開価格表で、バージニア北部の Nova Lite のオンデマンド単価は、100万トークンあたり入力0.06 USD、出力0.24 USDだった（2026年12月21日確認）。[Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/)、[AWS 公式価格表（us-east-1、CSV）](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrock/current/us-east-1/index.csv)、[クロスリージョン推論の料金](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html)

| 項目 | 月間トークン数 | 月額（USD） |
|---|---:|---:|
| 入力 | 20,000 × 28.5 = 570,000 | 570,000 ÷ 1,000,000 × 0.06 = 0.0342 |
| 出力 | 20,000 × 250.5 = 5,010,000 | 5,010,000 ÷ 1,000,000 × 0.24 = 1.2024 |
| **推論の合計** | **5,580,000** | **1.2366（約1.24 USD/月）** |

この表は、無料利用枠やクレジットを差し引く前の Bedrock 推論費用。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs などの料金は別途かかる。

AWS Free Tier のクレジットは対象の新規利用者向けで、無料プランはアカウント開設から6か月が経過するか、クレジットを使い切ると終了する。演習用アカウントでの適用可否や残高は未確認。 [AWS Free Tier](https://aws.amazon.com/free/)

- **AI ツールを使った箇所と、自分で確かめた範囲** 演習ではデプロイ、チャット画面での動作確認、`curl` での `401` の確認、CloudWatch Logs の取得を自分で行った。実装では Codex の提案を参考に設定を変更し、同じ質問を変更前後に自分で試した。Codex は基礎の費用試算、保存済み plan と切り戻し後の Lambda のコードハッシュの確認、レポートの作成に使用した。発展1のコード変更、デプロイ、Lambda の直接呼び出しによる検証も Codex が行った。発展2の2-1では、Codex が Terraform ファイルの編集とログ集計を担当し、plan、apply、呼び出しによる検証は自分で実行した。
- **気づき・疑問** 今回の試算では、推論費用の約97%を出力が占めた。観測は2回分で、実際の利用で回答が長くなったり、やりとりを重ねて入力に会話履歴が加わったりすると、1回あたりの費用は変わる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- **変更したところと理由** `simplechat/lambda/index.py` の `inferenceConfig.maxTokens` を `512` から `64` に変更した。出力トークンの上限を下げると、同じ質問に対してどこまで説明できるかを確かめるため。

- **plan の差分** 保存済みの `day7.tfplan` を `terraform show` で確認した。変更対象は `aws_lambda_function.chat` の1件で、`source_code_hash` が更新された。

  ```text
    # aws_lambda_function.chat will be updated in-place
    ~ resource "aws_lambda_function" "chat" {
          id                             = "simplechat-chat"
        ~ last_modified                  = "2026-12-21T05:39:16.439+0000" -> (known after apply)
        ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "sbe2zm5OF+0n3rMiMa5XnR/BqOIS+H7nJ//UraWq7eI="
          tags                           = {}
          # (30 unchanged attributes hidden)

          # (4 unchanged blocks hidden)
      }

  Plan: 0 to add, 1 to change, 0 to destroy.
  ```

- **変更の前後の結果** チャット画面で次の質問を送った。

  > Terraform の plan と apply の違いを、具体例を交えて400字程度で説明してください

  | 条件 | 入力トークン | 出力トークン | 終了理由 | Lambda 実行時間 |
  |---|---:|---:|---|---:|
  | 変更前（上限512） | 26 | 512 | `max_tokens` | 3,438.05 ms |
  | 変更後（上限64） | 26 | 64 | `max_tokens` | 2,929.05 ms |

  変更前は EC2 を1台作る設定例と `plan` の出力例が示され、`apply` の実行手順を説明する途中で終了した。変更後は両コマンドを紹介したところで終了し、具体例まで進まなかった。ログの `stopReason` は両方とも `max_tokens` で、それぞれ設定した上限に達していた。

- **戻し方と、戻した結果** `maxTokens` を `512` に戻した。保存済みの `day7-restore.tfplan` は `Plan: 0 to add, 1 to change, 0 to destroy.` で、Lambda の `source_code_hash` を変更前の値に戻す差分だった。AWS CLI で `simplechat-chat` の `CodeSha256` が切り戻し plan の適用先と一致し、`LastUpdateStatus` が `Successful` であることを確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- **接続先と、使ったモデル** Google の Gemini API の `generateContent` に切り替えた。モデル ID は教材に沿って `gemini-3.5-flash-lite` を使った。[Gemini 3.5 Flash-Lite](https://aistudio.google.com/docs/models/gemini-3.5-flash-lite)
- **API の仕様** `x-goog-api-key` ヘッダーで認証し、`contents` に `role` と `parts` で構成した会話を送る。画面とのやり取りで使う `assistant` を、Gemini に送るときに `model` に変換した。`candidates[0].content.parts` から回答のテキストを取得し、ログには `finishReason` と `usageMetadata` を記録した。[Gemini API の generateContent リファレンス](https://aistudio.google.com/api-reference/generate-content)
- **API キーの渡し方** キーは AWS Secrets Manager の `simplechat/gemini-api-key` に保存した。Terraform はシークレットの ARN を Lambda に渡す。Lambda の実行ロールに、そのシークレットを対象とする `secretsmanager:GetSecretValue` を付け、取得したキーは実行環境内で再利用する。[AWS Lambda と Secrets Manager](https://docs.aws.amazon.com/lambda/latest/dg/with-secrets-manager.html)
- **観測した失敗と、その原因・修正の根拠** シークレット作成時、AWS CLI に `--cli-input-json file:///dev/stdin` を渡す方法では入力が正しく読まれず、ダミー値で `Invalid JSON received` を再現した。所有者だけが読み取れる一時ファイルから `--secret-string file://...` でキーを渡す方法に変えると、作成できた。一時ファイルはコマンドの終了後に削除した。
- **plan と apply** 保存済みの `day7-gemini.tfplan` は `Plan: 1 to add, 1 to change, 0 to destroy.` だった。`aws_iam_role_policy.chat_lambda_gemini` を追加し、`aws_lambda_function.chat` のコードハッシュと環境変数を更新した。適用結果は `Apply complete! Resources: 1 added, 1 changed, 0 destroyed.` だった。
- **動作の結果** 「桃太郎の話を3行で教えて」を Gemini API に直接送ると HTTP 200 が返った。デプロイ後は Lambda を直接呼び、同じ質問と、会話履歴を添えた追加質問「今の話で桃太郎の仲間になった動物を3つだけ挙げてください」を試した。両方とも HTTP 200 で、追加質問には「犬、猿、キジの3つです。」と回答した。Lambda のログで `Using model: gemini-3.5-flash-lite` を確認した。

  | 呼び出し | 入力トークン | 出力トークン | 終了理由 | Lambda 実行時間 |
  |---|---:|---:|---|---:|
  | Gemini API に直接リクエスト | 9 | 37 | `STOP` | — |
  | Lambda 経由の最初の質問 | 9 | 67 | `STOP` | 3,032.65 ms |
  | Lambda 経由の追加質問 | 93 | 11 | `STOP` | 506.89 ms |

- **元に戻した結果** 発展2の準備として Codex が、Lambda と Terraform の定義を演習時の状態に戻し、`model_id` を `us.amazon.nova-lite-v1:0` に戻した。保存済みの `day7-bedrock-restore.tfplan` は `Plan: 0 to add, 1 to change, 1 to destroy.` だった。Lambda を更新し、Gemini 用に追加した IAM ポリシーを削除した。適用結果は `Apply complete! Resources: 0 added, 1 changed, 1 destroyed.` だった。Lambda を直接呼び出し、HTTP 200 と回答を確認した。ログには `Using model: us.amazon.nova-lite-v1:0` が出た。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- **開始時の確認** `simplechat/` 配下の Git の差分はなく、`terraform.tfvars` の `model_id` は `us.amazon.nova-lite-v1:0`。切り戻し後の `terraform plan` は `No changes. Your infrastructure matches the configuration.` だった。
- **2-1 判断の基準（Green の適用前）** 教材の例をもとに、エラーが0件で、Green の回答が質問に沿い、コールドスタートを除いた Lambda 実行時間の中央値が Blue の2倍以下なら切り替える。最初に30回呼び出し、Green が3件未満、または比較する通常実行のログがそろわない場合は30回追加する。それでも観測数が不足する場合は切り替えを保留する。
- **2-1 Green の変更** Nova Lite のバージョン `1` を Blue として固定し、新しいバージョンのモデルを `us.amazon.nova-micro-v1:0` に変更する。`live` の振り分けは Blue 90%、Green 10% に設定した。
- **2-1 各段階の plan の最後の行**
  - エイリアス化は `Plan: 3 to add, 3 to change, 2 to destroy.` だった。置き換え対象は API Gateway のデプロイと Lambda 呼び出し許可。適用後、`live` が Nova Lite のバージョン `1` を指していることを確認した。画面からの最初の質問では HTTP 500 が返った。API Gateway の接続先と Lambda の呼び出し権限を確認し、再試行すると画面に回答が返った。
  - カナリアは `Plan: 0 to add, 2 to change, 0 to destroy.`、適用結果は `Apply complete! Resources: 0 added, 2 changed, 0 destroyed.`。`aws_lambda_function.chat` の `MODEL_ID` を Nova Lite から Nova Micro に変え、`aws_lambda_alias.live` に新版への振り分けを追加した。新版はバージョン `2` だった。
  - 全体切り替えは `Plan: 0 to add, 1 to change, 0 to destroy.` だった。`live` の `function_version` を `1` から `2` に変更し、10%の振り分け設定を取り除いた。2026-12-21 07:28:40 UTC からの30回はすべてバージョン `2` だった。
  - 切り戻しは `Plan: 0 to add, 1 to change, 0 to destroy.` だった。`live` の `function_version` を `2` から `1` に戻し、適用結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` だった。
- **2-1 カナリアの結果** 2026-12-21 07:25:20 UTC から `live` に `Hello` を30回送った。`ExecutedVersion` で数えた件数は、CloudWatch Logs で確認した件数と一致した。

  | バージョン | モデル | 応答件数 | エラー件数 | Lambda 実行時間の中央値 |
  |---|---|---:|---:|---:|
  | `1`（Blue） | Nova Lite | 26 | 0 | 534.62 ms |
  | `2`（Green） | Nova Micro | 4 | 0 | 359.04 ms |

  Green の観測割合は4 ÷ 30で約13.3%だった。30件の `REPORT` に `Init Duration` の記録はなく、全件を集計に使った。Green の4件すべてが挨拶に沿った回答を返し、`stopReason` は `end_turn` だった。
- **2-1 切り替えの判断** Green が3件以上観測でき、エラーは0件で、実行時間の中央値は Blue の2倍以下だった。回答も質問に沿っていたため、Green に全体を切り替えた。
- **2-1 切り戻しにかかった時間** `time terraform apply day7-rollback.tfplan` の経過時間は **7.887秒**。Terraform の出力ではエイリアスの更新は1秒で完了した。適用後に `live` を呼び出し、`ExecutedVersion` が `1` であることを確認した。新しく公開したバージョンは `2` のまま残り、利用者への配信先は `live` が指す Nova Lite のバージョン `1` に戻った。
- **2-1 Terraform を通さずに変更したときの plan と、どちらにそろえたか** AWS CLI で `live` を一時的にバージョン `2` に向けたところ、保存済みの `day7-drift.tfplan` に `function_version = "2" -> "1"` と `Plan: 0 to add, 1 to change, 0 to destroy.` が出た。配信先の意図を Terraform の定義に残すため、今回は定義にそろえた。適用後に `aws lambda get-alias` でバージョン `1` を確認した。
- **2-2 使った AI と指示** Codex を使った。教材の指示例を次の条件に具体化した。

  ```text
  simplechat の Lambda を、エイリアス live の重み付けで段階的に切り替える。
  作業場所は simplechat/terraform。Blue は Nova Lite のバージョン 1。
  Green は同じモデルで maxTokens を 512 から 16 に下げ、配信は 10% とする。
  同じ質問「桃太郎の話を、始まり・鬼退治・結末を含めて3行で教えてください。」を送る。
  Green を3件以上観測し、エラーが0件で、回答が途中で切れず、指定の内容がそろった場合に切り替える。stopReason が max_tokens の回答があれば切り戻す。
  Green の件数が不足したら30回追加する。コールドスタートを除いて実行時間を比較する。
  Green の apply 前、カナリアの検証後、切り替えまたは切り戻しの apply 前に報告し、受講者の承認を待つ。
  apply には承認された保存済み plan を使う。-auto-approve、terraform destroy、terraform state、force-unlock、AWS の直接変更は使わない。
  報告にはアカウント ID、メールアドレス、トークンを書かない。
  ```
- **2-2 ① デプロイの報告と自分の判断** 演習用プロファイルの実行先が state バックエンドのアカウントと一致し、`live` が Blue の `1` に全件を配信していることを確認した。`day7-ai-canary.tfplan` は `Plan: 0 to add, 2 to change, 0 to destroy.`。Lambda のコードと `MODEL_ID` を更新し、Nova Lite にそろえた新版へ `live` から10%を流す。Blue と比較する変更は `maxTokens` の上限 `512` → `16`。この報告を読んで、保存済み plan の適用を承認した。適用結果は `Apply complete! Resources: 0 added, 2 changed, 0 destroyed.` だった。
- **2-2 ② カナリアの状況の報告と自分の判断** 最初の30回では Green は1件だったため、事前の方針どおり30回追加した。60回の集計では両バージョンとも Nova Lite を使用していた。

  | バージョン | 件数 | エラー | `stopReason` | Lambda 実行時間の中央値（コールドスタート除外） |
  |---|---:|---:|---|---:|
  | `1`（Blue） | 56 | 0 | `end_turn` 56件 | 863.26 ms |
  | `3`（Green） | 4 | 0 | `max_tokens` 4件 | 488.20 ms |

  Green は速く応答したが、4件すべてが出力上限に達した。回答の例は「桃太郎は、ある日老夫婦に拾われ、」で終わり、依頼した鬼退治や結末を含まなかった。Codex は回答の完結性の基準を満たさないと判断し、配信先を Blue のバージョン `1` に戻すことを提案した。結果を読み、切り戻し方針を承認した。
- **2-2 ③ 切り戻し plan の報告と自分の判断** `day7-ai-rollback.tfplan` は `Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_alias.live` で、バージョン `3` に割り当てていた10%の振り分けを削除し、バージョン `1` に全件を配信する計画だった。この変更を確認し、適用を承認した。適用結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。`live` がバージョン `1` を指し、追加の振り分けがないことを確認した。同じ質問を5回送ると、全件がバージョン `1` で実行され、HTTP 200 と `stopReason: end_turn` を確認した。
- **2-2 AI の誤り・ルールに反した動き、自分で行った2-1との違い** 観測した AI のルール違反は0件だった。Codex は3回とも報告して承認を待ち、適用前には承認された plan とファイルのハッシュを照合した。2-1では自分でコマンドを実行し、Nova Micro の回答内容と実行時間から配信を切り替えた。2-2では Codex が実行と集計を行い、自分は報告を読んで判断した。2-2の Green はエラー0件で応答も速かったが、本文と `stopReason` によって回答の途中終了を見つけ、切り戻す判断ができた。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- **片付けの状況** 後で行う（提出後、AWS の利用を終えた時点）。
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
