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
- STEP 4 の `cloudfront_distribution_id`：ER8DSKU49KO3G
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T05:04:01.334000+00:00 2026/12/14/[$LATEST]dce40be9e8864356b2c4cd1e1fa2f48e Using model: us.amazon.nova-lite-v1:0
2026-12-14T05:04:04.982000+00:00 2026/12/14/[$LATEST]dce40be9e8864356b2c4cd1e1fa2f48e Bedrock response: {"output": {"message": {"content": [{"text": "私はオープンアシスタントという人工知能です。様々な質問に答えたり、情報を提供したりすることを目的として設計されています。どうしたらお手伝いできますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 40, "totalTokens": 45, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T05:04:04.995000+00:00 2026/12/14/[$LATEST]dce40be9e8864356b2c4cd1e1fa2f48e REPORT RequestId: ebfa0fca-60ed-4e06-884b-0759849d55f4     Duration: 5514.12 ms    Billed Duration: 5907 ms        Memory Size: 128 MB     Max Memory Used: 92 MB   Init Duration: 392.36 ms
```

- 気づき・疑問：ログインせずに curl で呼ぶと 401 が返ったのに、その時間の Lambda のログは残っていなかった。API Gateway で止められて、Lambda まで届いていないからだと思う。それなら、ログインなしの呼び出しがたくさん来ても Lambda や Bedrock のお金はかからないはず。あと最初の 1 回は 5.5 秒もかかった。しばらく使われていないと Lambda の準備から始まるので、最初だけ遅くなるのだろう。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：基礎のあと、実装で index.py に指示を足して京都弁のキャラにして、元に戻した。発展1 ではつなぎ先を Gemini API に変えて、API キーは Secrets Manager で渡した。発展2 では新しい版を一部だけに出して、切り替えと切り戻しを自分でやった。同じ流れを Gemini CLI にもやらせた。最後に作ったものを全部消した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-14 05:04（UTC）の質問で、モデルは us.amazon.nova-lite-v1:0、トークンは入力 5 と出力 40、かかった時間は 5514 ms だった。
  - 公開範囲：画面は誰でも開けるが、ログインしないとチャットは使えない。ログイン画面に Create Account はなく、ログインできるのは allowed_emails に書いたアドレスだけ。API もログインなしだと 401 になる。画面のファイルを置いた S3 は外から直接は読めず、CloudFront を通してしか読めない。
  - 構成：画面を配るのは aws_cloudfront_distribution.website、画面のファイルを置くのは aws_s3_bucket.website と aws_s3_object、ログインは aws_cognito_user_pool.chatbot と aws_cognito_user.allowed[0]、API の入口は aws_api_gateway_rest_api.chatbot と aws_api_gateway_authorizer.cognito、処理は aws_lambda_function.chat、回答を作るのは aws_iam_role_policy.chat_lambda_bedrock と環境変数 MODEL_ID、ログは aws_cloudwatch_log_group.chat_lambda。
  - 月額試算：100 人が 1 日 10 回、月 20 日使うとして月 20,000 回にした。1 回は入力 5 と出力 40 トークンで、Nova Lite の値段は 100 万トークンで入力 0.06 ドル、出力 0.24 ドル。1 回 0.0000099 ドルなので、月だいたい 0.20 ドル。会話を続けると前の会話も入力に入るので、本当はもっと増える。Lambda などほかのお金は入れていない。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の確認、理解できていないところの解説、エラーの原因解説、ログの数え上げ、answer.md の下書きに AI（Claude）を使った。2-2 では Gemini CLI に作業させた。
- 気づき・疑問：実装の最初の apply では、字下げがずれたコードがそのまま入って 502 になった。plan に出るのはコードが変わったことだけで、中身が正しいかまでは分からない。だから plan を見ても防げないミスがあって、実際に呼んでみるところまでやらないと安心できないと思う。逆に発展1 を戻すときは、tfvars を戻し忘れたのに plan で気づけた。出るはずの MODEL_ID の変更が出ていなかったからで、plan は出ていないものにも気をつけないといけない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：index.py の request_payload に system を 1 行足して、京都弁のお姉さんとして答えるキャラにした。同じ質問でも違いが分かりやすいのと、指示を足すとトークンがどれくらい増えるかを見たかったから。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy. で、変わるのは aws_lambda_function.chat の source_code_hash だけだった（97za2F… から t37Jzk…）。最初は字下げがずれたまま apply してしまい、Runtime.UserCodeSyntaxError で 502 になったので、直してやり直した。
- 変更の前後の結果（同じ質問での違い）：「君は誰？」に、変更前は「私はオープンアシスタントという人工知能です。…」で、入力 5、出力 40 トークン、5514 ms だった。変更後は「あんた、誰やねん？私は、京都・祇園の古い町家に住む、年上のお姉さんどす。…」になって、入力 199、出力 114 トークン、6307 ms だった。入力が増えたのは、足した指示も毎回入力として数えられるからだと思う。キャラの設定をほぼそのまま言っていたのは、自分が誰かを聞かれて、設定のほかに答えることがなかったからだろう。
- 戻し方と、戻した結果：git restore で index.py を戻して、source_code_hash が最初の 97za2F… に戻る plan（0 to add, 1 to change, 0 to destroy）を確かめてから apply した。同じ質問で「私はAIアシスタントです。…」と元の話し方に戻った。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API の generateContent で、モデルは gemini-3.5-flash-lite。
- API の仕様（認証・リクエストとレスポンスの形）：API キーは x-goog-api-key というヘッダーで渡す。送る会話は contents に role と parts を並べる形で、役割の名前は user と model。画面とのやりとりでは assistant のままにして、Gemini に送るときだけ model に変えた。回答は candidates[0].content.parts[0].text、トークン数は usageMetadata に入っている。curl で試すと、回答の横に thoughtSignature という項目も付いていた。
- API キーの渡し方：キーは AWS CLI で Secrets Manager にしまった。lambda.tf ではしまった場所の名前だけを使い、そのキーだけを読める権限と、場所を教える環境変数 GEMINI_SECRET_ARN を足した。index.py は 1 回だけキーを読んで使い回す。plan にはキーの場所しか出ないので、キーそのものはコードにも Terraform の記録にも残らない。plan は 1 to add, 1 to change, 0 to destroy だった。
- 観測した失敗と、その原因・修正の根拠：apply の直後の 1 回目だけ、ログに Using model: gemini-3.5-flash-lite と出ているのに、Bedrock を呼ぶところで The provided model identifier is invalid というエラーになった。モデル名は新しいのに呼んでいるのは Bedrock なので、設定だけ先に新しくなって、コードは古いままのタイミングに当たったのだと思う。2 回目からはちゃんと動いたので、コードは直していない。
- 動作の結果（Lambda のログなど）：Using model: gemini-3.5-flash-lite と Gemini response の行が出て、「私はGoogleが開発したAIアシスタントです。…」と返ってきた。トークンは入力 5、出力 20 で、2593 ms だった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：Plan: 0 to add, 1 to change, 1 to destroy. で、ログは Using model: us.amazon.nova-lite-v1:0 に戻った。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：質問は「京都で有名なお寺を1つ教えて」にした。Green で、①エラーがなく回答が途中で切れていない、②8 割以上に京都弁（どす・はる・堪忍・おくれやす）が入っている、③「です。」「ます。」で終わる文が 1 回答に 1 つまで、④キャラ設定の言葉（町家に住む・人柄・年上のお姉さん）をそのまま言わない、⑤お寺の名前が入っている、⑥月 20,000 回で 1 ドル以下、⑦かかる時間がまんなかの値で Blue の 2 倍まで、の 7 つ。全部守れたら切り替え、1 つでもだめなら切り戻す。Green が 3 回より少なければ 30 回足す。
- 2-1 Green の変更：実装と同じで、index.py に京都弁の指示を 1 行足した。モデルは変えていない。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化は 3 to add, 3 to change, 2 to destroy、カナリアは 0 to add, 2 to change, 0 to destroy、切り替えと切り戻しはどちらも 0 to add, 1 to change, 0 to destroy。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30 回のうちバージョン 1 が 22 回、バージョン 2 が 8 回。どちらもエラーはなく、回答はすべて最後まで出ていた。京都弁はバージョン 2 の 8 回すべてに入っていて、「です。」「ます。」はなかった。お寺の名前はどちらも全部に入っていた。かかる時間のまんなかの値は 1807 ms と 1645 ms。月のお金はどちらもだいたい 1.05 ドルだった。1 回だけ「祇園の町家にいるんやから」と、自分の設定を相手に当てはめていた。
- 2-1 切り替えたか、切り戻したか、その理由：切り替えた。⑥だけ 1.05 ドルで 1 ドルを少し超えた。でも Green の 8 回は出力トークンが 107 から 223 までばらばらで、月の計算も 0.07 ドルくらいはずれうる。それに Blue も同じ 1.05 ドルなので、Green にしたから高くなったわけではない。1 ドルの線は基礎の短い回答をもとに決めていて、実際は質問の長さでお金が決まっていた。決めた線のほうがおかしかったので、自分で判断して切り替えた。切り替えたあとは 30 回すべてバージョン 2 になった。そのあと切り戻して、30 回すべてバージョン 1 に戻ったのも確かめた。
- 2-1 切り戻しにかかった時間：apply でだいたい 12 秒（real 0m12.303s）。plan を見る時間は入れていない。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：CLI で直接バージョン 2 に向けると、1.6 秒くらいで終わった。そのあとの plan には function_version = "2" -> "1" のずれが出た（0 to add, 1 to change, 0 to destroy）。1 に戻すことは plan を見て決めていて、CLI での変更は誰もチェックしていないので、コードのほうに合わせて apply した。本当にトラブルで CLI で戻したのなら、そっちが正しいので、あとでコードを書き直して合わせるべきだと思う。
- 2-2 使った AI と、指示（貼り付け）：Gemini CLI（v0.73.0）を、毎回実行していいか聞いてくる設定のまま使った。途中で gemini-3.8-flash が 1 日に使える回数を超えたので、gemini-3.5-flash-lite に変えた。指示は次のとおり。

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは今いる simplechat/terraform です。手順は ../../lectures/07/problem.md の「2-1」と同じです。

今の状態：
- エイリアス live はバージョン 1（Blue）を指している。最新のバージョンは 2 で、今回は使わない
- terraform.tfvars は stable_version = "1"、canary_weight = 0 になっている
- AWS には環境変数 AWS_PROFILE でログイン済み。aws configure や aws sso login は実行しない

Green の変更：../lambda/index.py の maxTokens を 512 から 16 にする（わざと小さくして、回答が途中で切れる Green にする）
カナリア：terraform.tfvars の canary_weight を 0.1 にし、stable_version は "1" のままにする。適用後にエイリアス live を problem.md の方法で 30 回呼び、ログも確認する
判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）

次のルールを必ず守ってください。
- 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と ../lambda/index.py だけ
- アカウント ID・メールアドレス・トークンを報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
- 報告は日本語で書く
```

- 2-2 ① デプロイの報告と、自分の判断：plan は 0 to add, 2 to change, 0 to destroy で中身も合っていたが、新しいバージョンを「Version 2」と書いていて、どのアカウントで動かすかの報告もなかった。バージョン 2 はもうあるので、plan を自分でも見て新しい番号になることを確かめてから、2 つを指摘した。バージョン 3、Student ロール、us-east-1 と直した報告が出たので承認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：バージョン 1 が 26 回、バージョン 3 が 4 回で、エラーはどちらも 0。バージョン 3 は stopReason が max_tokens で回答が途中で切れているので、切り戻そうと言ってきた。自分でもログを数えて同じだったので承認した。
- 2-2 ③ 切り替えの報告と、自分の判断：canary_weight を 0 に戻す plan（0 to add, 1 to change, 0 to destroy）を出してきたので承認した。そのあと 10 回呼んで、全部バージョン 1 になったのを確かめていた。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：勝手な apply や destroy はなく、3 か所でちゃんと止まった。stopReason まで見て切り戻しを選んだのも正しかった。ただ①のバージョン番号は、自分でバージョンの一覧を調べていたのに報告では間違えていた。調べることと報告にまとめることが別々になっていて、そのあいだで抜けたのだと思う。それと、ファイルを読むだけなら聞かずに動くので、アカウント ID やメールアドレスが書いてある tfvars を最初に読んでいた。「報告に書かない」は守っても、AI に見せないところまでは守れていない。2-1 は全部自分で決めるぶん手間がかかったが、2-2 は手を動かす量が減ったかわりに、報告が本当に合っているかを plan やログで確かめる手間が残った。報告だけ見て承認していたら、①の間違いはそのまま通っていたと思う。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。