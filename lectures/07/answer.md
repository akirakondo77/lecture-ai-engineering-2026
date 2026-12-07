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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：E1XM3FAX4GCOLE
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T08:34:30.160000+00:00 2026/12/07/[$LATEST]7ddfba09f01b443d96651ce931d30b5b Using model: us.amazon.nova-lite-v1:0
2026-12-07T08:34:31.101000+00:00 2026/12/07/[$LATEST]7ddfba09f01b443d96651ce931d30b5b Bedrock response: {"output": {"message": {"content": [{"text": "昔、日本に桃太郎という勇敢な男の子がいました。彼は魔除けの桃を握りしめ、悪魔を退治するために旅に出ました。最後には悪魔を倒し、仲間たちと幸せに暮らしました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 61, "totalTokens": 72, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T08:34:31.119000+00:00 2026/12/07/[$LATEST]7ddfba09f01b443d96651ce931d30b5b REPORT RequestId: cc9137bd-1fc7-4c99-8d90-ecad10f22317	Duration: 2781.15 ms	Billed Duration: 3133 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 351.20 ms
```

- 気づき・疑問：
  - plan で、Lambda に付く Bedrock の権限が `Resource = "*"`（どのモデルでも呼べる）になっていた。演習では教材どおりだが、本番では使うモデルの ARN に絞るべきだと考えた。
  - 自分のアカウントで Bedrock を呼べたため、ログに `Switching to the shared Bedrock role` は出なかった（共有の Bedrock は使っていない）。
  - 401 は API Gateway が Cognito のトークンを確かめて返しており、Lambda のログには何も残らないことを確認した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎・実装・発展1（完了）。発展2 は期限後に続ける
- やったこと：Codespaces ではなくローカル PC（Windows）に AWS CLI・Terraform 1.17.2 を入れて実施。基礎（初回デプロイ・動作確認・月額試算）、実装（モデルを nova-lite → nova-micro に変えて比較し、戻した）、発展1（接続先を Gemini API に変更）
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-07 08:34 UTC に、画面から「桃太郎の話を3行で教えて」を送信。ログの `Using model:` は `us.amazon.nova-lite-v1:0`。`usage` は入力 11・出力 61 トークン（合計 72）、`stopReason` は `end_turn`。Lambda の `Duration` は 2781 ms（コールドスタートで `Init Duration` 351 ms が加わる）、使用メモリは 128 MB 中 90 MB。
  - **公開範囲**：
    - 画面の URL：CloudFront 経由で誰でも開ける（画面ファイルは公開されている）。ただし、ログインしないと質問はできない。S3 バケットは一般公開を禁止しており、CloudFront（OAC）からだけ読める。
    - API：API Gateway が Cognito のトークンを確かめる。トークンのない呼び出しは `401 Unauthorized` になり、Lambda も Bedrock も呼ばれない。
    - サインアップ：画面からはできない（Create Account のタブがない）。ログインできるのは `allowed_emails` に書いた 1 アドレスだけ。
  - **構成**（`terraform state list` で確認）：

    | 役割 | 作られたリソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`（＋ public_access_block・policy・cors）、`aws_s3_object.index_html`・`config_js`・`frontend[...]`（JS・CSS） |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_resource.chat`、`method`・`integration`（POST と CORS 用の OPTIONS）、`deployment`、`stage.prod`、`gateway_response.cors` |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
    | 回答の生成（Bedrock の権限） | `aws_iam_role_policy.chat_lambda_bedrock` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |

  - **月額試算**（推論のみ、無料利用枠を引く前）：
    - 単価（AWS Price List API で確認、us-east-1、オンデマンド）：Nova Lite の入力 $0.00006／1K トークン、出力 $0.00024／1K トークン
    - 前提①（ログと同じ 1 往復の短い質問）：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。1 回あたり入力 11・出力 61 トークン
      - 1 回あたり：11 × 0.00006/1000 + 61 × 0.00024/1000 = $0.0000153
      - 月額：20,000 × $0.0000153 ≒ **$0.31／月**（1 ドル 150 円として約 46 円）
    - 前提②（会話を続け、それまでの会話も入力に入る場合）：1 回あたり平均で入力 500・出力 200 トークンと仮定
      - 月額：20,000 ×（500 × 0.00006 + 200 × 0.00024）/1000 ≒ **$1.56／月**
    - 出力の単価は入力の 4 倍なので、費用は主に出力トークン数で決まる。会話の履歴を全部送る作りだと、会話が長いほど入力が増える
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs も、利用量に応じて料金がかかる（この規模では推論と同程度か、それ以下と見込む。単価は未確認なので試算には含めていない）
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）を使った箇所：ローカル PC への AWS CLI・Terraform のインストール、SSO プロファイルの作成、state 用バケットの作成、`terraform init`・`plan`・`apply` の実行、ログの取得とアカウント ID・メールアドレスの伏せ字化、料金 API での単価の取得、実装の plan・apply・戻し・同じ質問での比較（aws lambda invoke）、発展1 の index.py・lambda.tf の書き換えと curl での最小リクエスト・シークレット作成・plan・apply、answer.md の下書き
  - 自分で確かめた範囲：SSO ログインの許可、plan の要約（件数・削除や置き換えの有無・権限）を読んで apply を承認、ブラウザでのログイン・パスワード変更・質問と回答の確認。実装で使うモデルを決めた（講義の「指定モデル以外は使わない」との関係を確認したうえで nova-micro を選択）。発展1 の plan の要約（権限がシークレット 1 件だけに絞られていること、キーが plan に入っていないこと）を読んで apply を承認。Gemini API キーは自分のターミナルで環境変数に設定し、AI には値を見せていない
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0` に変更した。理由は、より小さく安いモデルで、回答の質と応答時間がどれだけ変わるかを確かめるため。
  - 講義スライドには「指定したモデル以外は利用しない」とある一方、problem.md は実装の変更例として nova-micro を挙げているため、problem.md の例に従った。nova-micro は nova-lite より安く、呼び出しも数回に限った。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }
    }
Plan: 0 to add, 1 to change, 0 to destroy.
```

- 変更の前後の結果（同じ質問での違い）：同じ質問「桃太郎の話を3行で教えて」を、`aws lambda invoke` で各モデル 3 回ずつ送った（1 回目はコールドスタート）。入力はどちらも 11 トークン。

  | モデル | 出力トークン（3 回） | Duration（2・3 回目、ウォーム） | 1 回目（コールド） | 回答の中身 |
  |---|---|---|---|---|
  | nova-lite（変更前） | 81 / 55 / 74 | 786 ms / 1010 ms | 3025 ms | 3 文でまとまるが、「父母が旅に出た隙に」「天皇から三つの宝物」など、話の内容に誤りが混じる |
  | nova-micro（変更後） | 99 / 69 / 76 | 758 ms / 608 ms | 2908 ms | 「桃から犬・猿・キジが現れる」「霊長類の鬼」など、lite よりも誤りが多い。3 行の指定もあまり守られない |

  - 応答時間はほぼ同じで、micro がやや速い。全体の時間は Lambda の起動と通信の時間が大きいため、モデルの差は小さく見えた
  - 回答の正確さは、どちらも十分ではない（昔話の内容を誤る）。micro のほうが崩れ方が大きい
  - 単価（Price List API、us-east-1）：micro は入力 $0.000035・出力 $0.00014／1K トークンで、lite の約 6 割。安さと引き換えに質が下がるので、用途次第で選ぶ必要がある
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないため `git restore` では戻らない。`model_id` を手で `us.amazon.nova-lite-v1:0` に書き戻し、plan（`Plan: 0 to add, 1 to change, 0 to destroy.`、`MODEL_ID` が micro → lite）を確かめてから apply した（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。戻したあとのログの `Using model:` は `us.amazon.nova-lite-v1:0`。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（Google AI Studio の API キー、無料枠）、`gemini-3.5-flash-lite`（`terraform.tfvars` の `model_id` で `MODEL_ID` として渡す）
- API の仕様（認証・リクエストとレスポンスの形）：
  - 呼び出し先：`POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`
  - 認証：ヘッダー `x-goog-api-key`（Bedrock は Lambda の実行ロール＝IAM で認証していた）
  - リクエスト：`{"contents":[{"role":"user"|"model","parts":[{"text":...}]}],"generationConfig":{"maxOutputTokens":512,"temperature":0.7,"topP":0.9}}`。画面とやりとりする履歴の役割 `assistant` は、送るときだけ `model` に変換した
  - レスポンス：回答は `candidates[0].content.parts[0].text`、終わり方は `finishReason`、トークン数は `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`）
  - 実装：`index.py` に `invoke_gemini()` を追加し、標準ライブラリ `urllib.request` で呼び出した（追加のパッケージは不要）。HTTP エラーのときは、ステータスと本文の先頭をログに書いて 500 を返す。タイムアウトは API Gateway の上限（29 秒）より短い 25 秒
- API キーの渡し方：`aws secretsmanager create-secret --name simplechat/gemini-api-key` で Terraform を通さずに保存した（Terraform の変数で渡すと state に平文で残るため）。`lambda.tf` では `data "aws_secretsmanager_secret"` で ARN だけを読み、そのシークレットだけを対象にした `secretsmanager:GetSecretValue` の権限（`aws_iam_role_policy.chat_lambda_gemini_secret`）と、環境変数 `GEMINI_SECRET_ARN` を加えた。Lambda は初回だけキーを読み、グローバル変数で使い回す。キーの値が plan とリポジトリのファイルに含まれていないことを確認した
  - plan：`Plan: 1 to add, 1 to change, 0 to destroy.`（権限の追加と、`aws_lambda_function.chat` の `source_code_hash`・`MODEL_ID`・`GEMINI_SECRET_ARN` の更新）
- 観測した失敗と、その原因・修正の根拠：Lambda に組み込む前に `curl` で最小の 1 リクエストを通してから組み込んだため、組み込み後の 401・400・429 などの失敗は起きなかった。
- 動作の結果（Lambda のログなど）：同じ質問「桃太郎の話を3行で教えて」を 2 回送り、どちらも 200

  | 回 | `Using model:` | 入力／出力トークン | `finishReason` | Duration |
  |---|---|---|---|---|
  | 1（コールド） | gemini-3.5-flash-lite | 9 / 77 | STOP | 3189 ms（Init 335 ms） |
  | 2 | gemini-3.5-flash-lite | 9 / 46 | STOP | 647 ms |

  回答は「桃から生まれた桃太郎が、犬・猿・キジを仲間にして鬼ヶ島へ行き、鬼を退治して宝を持ち帰る」と、話の内容が正しかった（実装で比べた Nova Lite・Micro は内容の誤りが多かった）。応答時間は Nova と同程度。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：提出時点では未実施（発展2 は期限後に続けるため、その前に戻す）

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
