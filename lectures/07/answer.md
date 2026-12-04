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
- STEP 4 の `cloudfront_distribution_id`：E2FNCE06D8QKHO
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
$ aws logs tail "/aws/lambd               aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-04T07:56:02.229000+00:00 2026/12/04/[$LATEST]81e9a8b7080d4220b77505ad542be6b3 Using model: us.amazon.nova-lite-v1:0
2026-12-04T07:56:06.159000+00:00 2026/12/04/[$LATEST]81e9a8b7080d4220b77505ad542be6b3 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！現在時刻は、私が回答を提供している時点では不明です。リアルタイムの時刻を知りたい場合は、お使いのデバイスの時計を確認するか、ウェブ検索を行うことをお勧めします。例えば、「今何時」と検索すると、現在の時刻が表示されます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 67, "totalTokens": 74, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T07:56:06.170000+00:00 2026/12/04/[$LATEST]81e9a8b7080d4220b77505ad542be6b3 REPORT RequestId: ada94c9c-a4f5-46d0-b217-f49c82f944a5        Duration: 5736.46 ms    Billed Duration: 6015 ms Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 277.88 ms
2026-12-04T07:56:42.671000+00:00 2026/12/04/[$LATEST]81e9a8b7080d4220b77505ad542be6b3 Using model: us.amazon.nova-lite-v1:0
2026-12-04T07:56:44.333000+00:00 2026/12/04/[$LATEST]81e9a8b7080d4220b77505ad542be6b3 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンアシスタントという人工知能チャットボットです。様々な質問に対して回答を提供したり、情報を提供したりするための支援を目的として設計されています。\n\n主な機能として以下が挙げられます：\n\n1. **情報提供**: 幅広いトピックに関する質問に回答します。例えば、科学、技術、文化、歴史、エンターテイメントなど多岐にわたります。\n\n2. **クリエイティブな支援**: 物語のアイデア、詩、エッセイ、その他のクリエイティブなプロジェクトの構想を助けます。\n\n3. **学習支援**: 勉強の質問や特定のトピックについての説明を提供します。\n\n4. **アドバイス**: 一般的なアドバイスや意見を提供しますが、専門的なアドバイス（医療、法律、金融など）については専門家に相談することをお勧めします。\n\n5. **言語支援**: 翻訳や文法チェックなど言語学習の支援も行います。\n\n私の目標は、できるだけ正確で有用な情報を提供し、ユーザーの質問やニーズに応えることです。ただし、常に学習と改善を続けているため、時には不正確な情報を提供することもあります。ご質問やフィードバックがあれば、いつでもお気軽にどうぞ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 86, "outputTokens": 291, "totalTokens": 377, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T07:56:44.351000+00:00 2026/12/04/[$LATEST]81e9a8b7080d4220b77505ad542be6b3 REPORT RequestId: 7b8b0622-f360-425d-91e4-43fc415cf94a        Duration: 1679.89 ms    Billed Duration: 1680 ms Memory Size: 128 MB      Max Memory Used: 92 MB
```

- 気づき・疑問：自分のAWSアカウントでBedrockを直接呼び出した際に利用制限が発生したが、アプリでは共有Bedrockに切り替わり、回答が返ることを確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：AWS上にチャットアプリをデプロイし、ログイン、回答生成、認証なしのAPIアクセス、Lambdaのログを確認した。さらに、回答の生成上限を変更して再デプロイし変更前後の回答を比較した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- 動作：チャットアプリにログインして質問を送り回答が返ることを確認した。認証情報を付けずにAPIを呼び出したところ、HTTP 401が返り要求が拒否された。
  - 公開範囲：画面のURLはインターネットからアクセスできるが、チャットAPIの利用には認証が必要である。ログインできる利用者として、自分のメールアドレスを設定した。
  - 構成：CloudFrontとS3で画面を配信し、Cognitoで利用者を認証する。API GatewayとLambdaで質問を処理し、Amazon BedrockのNova Liteで回答を生成する。CloudWatch LogsでLambdaのログを確認した。
  - 月額試算：1日100回、30日で月3,000回の質問を仮定した。最初に確認した2回のログの平均は、1回あたり入力46.5トークン、出力179トークンだった。Nova Liteの単価を入力100万トークンあたり0.06ドル、出力100万トークンあたり0.24ドルとすると、モデル利用料は月約0.137ドルとなる。REST APIへの呼び出しを1質問あたり1回と仮定したAPI Gatewayの呼び出し料金は月約0.011ドルとなる。

- AI ツールを使った箇所と、自分で確かめた範囲：操作手順、コマンドの意味、ログの読み方、月額費用の試算を確認した。AWSへのログイン、planの確認、デプロイ、アプリへのログインと質問、認証なしのAPIへのアクセス、Lambdaのログ、コードの変更と再デプロイは自分で確認・実行した。
- 気づき・疑問：自分のAWSアカウントでBedrockを直接呼び出した際に利用制限が発生したが、アプリでは講座運営の共有Bedrockに切り替わり、回答が返ることを確認できた。planを確認してからapplyすることで、変更予定を把握したうえで安全にデプロイできると分かった。


### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `maxTokens` を512から128に変更した。回答の生成上限を小さくすると、回答にどのような影響が出るか確認するため。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` と表示された。`aws_lambda_function.chat` の `source_code_hash` が変更されることを確認した。applyの結果は `0 added, 1 changed, 0 destroyed` だった。
- 変更の前後の結果（同じ質問での違い）：どちらも「Terraformのplanとapplyの違いを、初心者向けに教えてください」と質問した。変更前は512トークンで終了し、planとapplyの説明まで進んだ。変更後は128トークンで終了し、planの説明の途中で切れた。どちらもログの `stopReason` は `max_tokens` だった。入力トークン数は変更前398、変更後930と異なっており、会話履歴などを含め、厳密には同一条件での比較ではないと思われる。
- 戻し方と、戻した結果：`maxTokens` を512に戻し、planを確認してから再デプロイする方法を確認した。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：削除後にスクリプトを再実行し、「バケットが見つかりません。削除するものはありません」と表示された。
