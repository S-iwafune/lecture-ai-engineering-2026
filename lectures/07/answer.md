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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E1FVML2HXO8NMG`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`、`x-amzn-errortype: UnauthorizedException`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T08:10:07.192000+00:00 2026/12/04/[$LATEST]f66f8ff030f14a68a752d44fdd922a88 Using model: us.amazon.nova-lite-v1:0
2026-12-04T08:10:08.086000+00:00 2026/12/04/[$LATEST]f66f8ff030f14a68a752d44fdd922a88 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！いかがお過ごしですか？何かお手伝いできることはありますか？質問や話したいことがあれば、どうぞお知らせください。楽しい会話をしましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3,"outputTokens": 41, "totalTokens": 44, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T08:10:08.093000+00:00 2026/12/04/[$LATEST]f66f8ff030f14a68a752d44fdd922a88 REPORT RequestId: 987dc0cc-e4e5-4625-8844-e3c3faaecdbc  Duration: 2806.56 ms    Billed Duration: 3170 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 363.20 ms
2026-12-04T08:10:17.678000+00:00 2026/12/04/[$LATEST]f66f8ff030f14a68a752d44fdd922a88 Using model: us.amazon.nova-lite-v1:0
2026-12-04T08:10:18.803000+00:00 2026/12/04/[$LATEST]f66f8ff030f14a68a752d44fdd922a88 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！ファッションはとても興味深い分野だと思います。ファッションは個人の表現や文化、トレンドを表す重要な要素です。デザイン、素材、色使いなど、ファッションにはさまざまな魅力があります。\n\nあなたが好きなファッションのジャンルやスタイルはありますか？例えば、カジュアル、フォーマル、ストリート、クラシック、ヴィンテージなどなど。それぞれのスタイルに独自の特徴と美しさがありますよね。\n\nまた、ファッション業界で注目しているブランドやデザイナーはいますか？最近のトレンドはどうなっていますか？ぜひ、あなたのファッションに対する思いや興味を聞かせてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 53, "outputTokens": 141, "totalTokens": 194, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T08:10:18.805000+00:00 2026/12/04/[$LATEST]f66f8ff030f14a68a752d44fdd922a88 REPORT RequestId: c02e868a-89ef-4c54-a6d4-030de0a8ede9  Duration: 1128.10 ms    Billed Duration: 1129 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-04T08:10:38.101000+00:00 2026/12/04/[$LATEST]f66f8ff030f14a68a752d44fdd922a88 Using model: us.amazon.nova-lite-v1:0
2026-12-04T08:10:40.724000+00:00 2026/12/04/[$LATEST]f66f8ff030f14a68a752d44fdd922a88 Bedrock response: {"output": {"message": {"content": [{"text": "そうだったんですね、残念です。L.L.Beanはアメリカのアウトドアブランドで、多くの人が愛用しているブランドです。日本市場からの撤退は、多くのファンにとってショックなニュースでしょう。\n\nL.L.Beanの製品は、品質の高さと機能性で知られています。特にシューズやアウター、バッグなどのアウトドア用品は人気があります。日本での撤退は、これらの製品を購入できなくなることを意味します。\n\nもし、L.L.Beanの製品を愛用している方がいるなら、在庫がなくなる前に購入しておくのも一つの選択肢かもしれません。また、オンラインストアやその他のアウトドアブランドを探して、似たような製品を見つけるのも良いかもしれません。\n\n他にも、L.L.Beanのようなブランドが日本市場から撤退する理由はいろいろあります。例えば、市場の変化、コストの問題、経営戦略の変更などです。どのような理由があっても、ブランドの撤退はファンにとっては残念なことです。\n\nL.L.Beanの撤退が、日本市場のファッションやアウトドア用品の選択肢にどのような影響を与えるのか、注目していきたいですね。もし、あなたがL.L.Beanのファンで、他のブランドを探しているなら、ぜひ一緒に探してみましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 209, "outputTokens": 285, "totalTokens": 494, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T08:10:40.732000+00:00 2026/12/04/[$LATEST]f66f8ff030f14a68a752d44fdd922a88 REPORT RequestId: a385da9a-5815-46d6-8ba7-9e48d52c84cb  Duration: 2631.66 ms    Billed Duration: 2632 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：
  - ログインせずに API を呼ぶと 401 が返り、Lambda のログには何も出なかった。応答ヘッダーの `x-amz-apigw-id` と `api_gateway.tf` の `authorization = "COGNITO_USER_POOLS"` から、Cognito のトークンを確かめて 401 を返しているのは API Gateway の Authorizer だと分かった。認証を Lambda の手前で行うので、認証されていない呼び出しでは Lambda が動かず、料金もログも発生しない。最初は CloudFront が返したと思ったが、`x-cache: Error from cloudfront` は、API Gateway（エッジ最適化）が裏で使う CloudFront が、後ろのエラーをそのまま届けたという意味だった
  - 質問は短いのに、`inputTokens` が 3 → 53 → 209 と増えた。画面が送る `conversationHistory` に、それまでの質問と回答がすべて入るためで、会話が長くなるほど 1 回あたりの入力トークン（＝料金）が増える。月額試算では、1 回あたりの入力トークン数をどう仮定するかを決める必要がある
  - 1 回目の呼び出しだけ `Init Duration: 363.20 ms` が付いた。Lambda が実行環境を新しく作り、`index.py` を読み込む時間（コールドスタート）で、2 回目以降は同じ実行環境（同じログストリーム）が使い回されるので付かない
  - メモリは 128 MB 中 90 MB を使っていた。入力トークンが増えても使用量は変わらなかった。Lambda は JSON を組み立てて Bedrock に送り、返事を受け取るだけで、LLM の計算は Bedrock 側で行うため、テキストのチャットなら足りている。画像などを Lambda の中で処理する場合は、足りなくなる可能性がある。Lambda はメモリを増やすと CPU も増えるので、速さとの関係を試してみたい

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：手元の Mac（Terraform・Node 22 を入れて）で初回デプロイを行い、画面からログインして質問し、ログイン前の API が 401 になることと Lambda のログを確かめた。そのうえで、動作・公開範囲・構成・月額試算を記録した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作（STEP 5 の Lambda のログから）：
    | 時刻（UTC） | モデル | 入力トークン | 出力トークン | 実行時間（Duration） |
    |---|---|---|---|---|
    | 2026-12-04 08:10:07 | `us.amazon.nova-lite-v1:0` | 3 | 41 | 2806.56 ms（`Init Duration: 363.20 ms` あり。コールドスタート） |
    | 2026-12-04 08:10:17 | `us.amazon.nova-lite-v1:0` | 53 | 141 | 1128.10 ms |
    | 2026-12-04 08:10:38 | `us.amazon.nova-lite-v1:0` | 209 | 285 | 2631.66 ms |

    3 回とも `stopReason` は `end_turn`（途中で切れずに回答が終わった）。メモリは 128 MB 中 90 MB を使った。会話が続くと、それまでの履歴も入力に含まれるので、入力トークンが増える
  - 公開範囲：
    | 入口 | 誰が使えるか | 根拠 |
    |---|---|---|
    | 画面の URL（CloudFront） | 誰でも開ける。ただし見えるのはログイン画面だけで、ログインしないと質問できない | 別の IP からも開けることを確かめた |
    | API（API Gateway の `/chat`） | ログインしたユーザーだけ（Cognito のトークンを `Authorization` ヘッダーに付けた呼び出しだけ）。トークンがないと API Gateway が 401 を返し、Lambda は呼ばれない | STEP 5 の `curl` が `HTTP/2 401`、Lambda のログに記録なし。`api_gateway.tf` の `authorization = "COGNITO_USER_POOLS"` |
    | サインアップ（Cognito） | 利用者自身はできない。管理者（Terraform を実行する自分）が `allowed_emails` に書いたアドレスだけ、ユーザーが作られる | 画面に Create Account がない。`cognito.tf` の `allow_admin_create_user_only = true` と `aws_cognito_user`（`allowed_emails` から作る） |

    ログインしないとできないこと：質問を送って回答を得ること（API の呼び出し）。ほかの人に使ってもらうときは、`allowed_emails` にアドレスを足して plan・apply する
  - 構成（`terraform state list` の 36 個のうち、主なリソースと、それを支えるもの）：
    | 役割 | 主なリソース | 支えるもの |
    |---|---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website` | `aws_cloudfront_origin_access_control.website`（CloudFront だけが S3 を読めるようにする） |
    | 画面ファイルの保存 | `aws_s3_bucket.website` | `aws_s3_object.*`（ビルドした index.html・JS・CSS・config.js）、`aws_s3_bucket_policy.website`・`aws_s3_bucket_public_access_block.website`（直接の公開を禁止） |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot` | `aws_cognito_user_pool_client.chatbot`（画面からの接続）、`aws_cognito_user.allowed[0]`（`allowed_emails` のユーザー） |
    | API の入口 | `aws_api_gateway_rest_api.chatbot` | `aws_api_gateway_resource.chat`・`method.chat_post`・`stage.prod`（`POST /chat` の URL）、`aws_api_gateway_authorizer.cognito`（トークンの確認） |
    | アプリの処理 | `aws_lambda_function.chat` | `aws_iam_role.chat_lambda`（実行ロール）、`aws_lambda_permission.api_gateway`（API Gateway から呼ぶ許可） |
    | 回答の生成（Bedrock） | `aws_iam_role_policy.chat_lambda_bedrock` | `aws_lambda_function.chat` の環境変数 `MODEL_ID`。Bedrock 自体は AWS のサービスなので Terraform では作らず、呼ぶ権限とモデルの指定だけを作る |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` | `aws_iam_role_policy_attachment.chat_lambda_basic`（Lambda がログを書く権限） |
  - 月額試算（推論＝Bedrock の分）：**約 1.68 ドル／月**
    - 前提
      - 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月
      - 1 回あたりのトークン数：入力 200・出力 300。3 往復ほど続く会話を想定し、3 回目の値（入力 209・出力 285）を丸めて多めに見積もった
      - 単価：Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）、米国東部（バージニア北部）の Standard Tier で、入力 USD 0.06・出力 USD 0.24（どちらも 100 万トークンあたり）
    - 計算：20,000 ×（200 × 0.06 ＋ 300 × 0.24）÷ 1,000,000 = 20,000 × 84 ÷ 1,000,000 = 1.68 ドル
    - 内訳は入力 0.24 ドル・出力 1.44 ドルで、出力が約 86% を占める。出力の単価が入力の 4 倍で、トークン数も多いため。料金を下げるには、回答の長さ（`maxTokens`）を抑えるのが効きそう
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は、この試算に含めていない（利用量に応じて別にかかる）
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）を使った箇所：Mac の環境の準備（Node のリンク、git の stash）、演習の plan・ログの貼り付けと「気づき・疑問」の文章、基礎の 4 項目（動作・公開範囲・構成・月額試算）の表と文章のまとめ
  - 自分で確かめた範囲：コマンド（SSO ログイン、plan・apply、画面からの質問、`curl`、ログの表示、`terraform state list`）を実行して結果を見たこと、公開範囲の判断、リソースと役割の対応づけ（主なリソース）、Bedrock の料金ページでの単価の調査、月額試算の前提の決定と計算
- 気づき・疑問：管理者が email を登録する認証を terraform で作ることでユーザーを管理できる仕組みによって、知らない人が質問を投げて、Bedrock の料金がかさむような事態を防ぐことができる。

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
  - Mac の bash 3.2 では、`delete-state-bucket.sh` がバケット名の入力のあと、`list-object-versions` の `--query` の解析エラー（`Bad value for --query Objects: ...`）で止まった。`$(...)` の中の `{Key: Key, VersionId: VersionId}` が、波括弧の展開として扱われたため。スクリプトと同じ処理（全バージョン 9 件・削除マーカー 4 件の削除、バケットの削除、`backend.hcl` の削除）を、`--query` を変数に入れてコマンドで実行した
  - AWS CLI で、S3・Lambda・CloudFront・Cognito・API Gateway・CloudWatch Logs・IAM ロールに `simplechat` のリソースが残っていないことを確かめた
