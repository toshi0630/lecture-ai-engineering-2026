# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：36 to add, 0 to change, 0 to destroy.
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
- STEP 4 の `cloudfront_distribution_id`：E267T43UXQ0Z3R
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T22:53:50.580000+00:00 2026/12/05/[$LATEST]9a7e88b7fce64f72bfaf05386c74a9e3 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！「サムライブルー」とは、日本のサッカー男子代表チームの愛称です。この名前は、日本代表チームのユニフォームの色に由来しています。チームは通常、青いユニフォームを着用しており、この色は「ブルー」として知られています。\n\n「サムライ」という言葉は、日本の伝統的な戦士である武士を指す言葉で、勇気、誇り、そしてチームワークを象徴しています。したがって、「サムライブルー」という名前は、日本のサッカーチームが持つこれらの価値観を表しています。\n\n日本代表チームは、国際サッカー連盟（FIFA）ワールドカップやAFCアジアカップなど、国際大会で活躍しています。チームは、そのユニフォームの色と「サムライ」の精神にちなんで「サムライブルー」と呼ばれています。\n\nご不明点があれば、お気軽に聞いてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 202, "totalTokens": 213, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T22:53:50.593000+00:00 2026/12/05/[$LATEST]9a7e88b7fce64f72bfaf05386c74a9e3 REPORT RequestId: 72386cb1-f93d-49a3-a7e1-2fc64dae053e	Duration: 3376.93 ms	Billed Duration: 3662 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 284.46 ms
```

- 気づき・疑問：
コマンド通りに構築できたが、裏側でどのサービスがどう連携し認証・応答しているかまだ全体像が掴めない。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraform でデプロイしたチャットアプリ（simplechat）について、公開 URL での認証と応答、API Gateway の認証制御、Lambda ログのトークン数、および構成リソースと月額料金の試算を確認・記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  動作・公開範囲：「サムライブルーとは何ですか。」という質問に対し、日本のサッカー男子代表チームの愛称であることや青いユニフォーム・武士の精神に由来することについて正常に応答が返った。自分のみ。
  構成：ブラウザ → CloudFront（画面表示） → Cognito（ログイン） → API Gateway → Lambda → Bedrock（Nova Lite）の順番でつながっている。
  月額資産：1日50回（月1,500回）くらい質問する前提だと、Bedrock の AI 利用料が約 $0.23（約35円）で、他の Lambda などは無料枠におさまるのでほぼ 0円。会話が長くなるほど履歴も毎回送られて料金が増えやすい。
- AI ツールを使った箇所と、自分で確かめた範囲：ログインできない時のパスワード再設定や料金の計算は AI に聞き、画面でのチャット応答や未認証時の 401 エラー、ログ出力は自分でコマンドを打って確かめた。
- 気づき・疑問：コマンド通りに構築できたが、裏側でどのサービスがどう連携し認証・応答しているかまだ全体像が掴めない。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-**-us-east-1 を削除しました。
