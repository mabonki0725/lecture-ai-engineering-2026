# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
- 基礎の記録（動作）：
- AI ツールを使った箇所と、自分で確かめた範囲：BedrockのChatの実行と回答
- curl -i -X POST "$(terraform output -raw chat_api_endpoint)" \
  -H 'Content-Type: application/json' \
  -d '{"message":"hello","conversationHistory":[]}'
HTTP/2 401 
content-type: application/json
content-length: 26
date: Thu, 03 Dec 2026 01:42:28 GMT
x-amz-apigw-id: HyRYyF0ZoAMElFg=
x-amzn-requestid: c1b012f9-c6ce-4d49-b1e9-257864d367e7
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 d6c5e2990d1950053025c4526a1ecbc2.cloudfront.net (CloudFront)
x-amz-cf-pop: SIN3-P5
x-amz-cf-id: nsPEg6yCCLUw17BUoUWCX5Rovnik-heSYNBniLLouZsmxO4sF2oUaw==

{"message":"Unauthorized"}@mabonki0725 ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terr@mabonki0725 ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-03T01:40:25.485000+00:00 2026/12/03/[$LATEST]33a98eaa9e7e476a8598e2c46da6ac43 Using model: us.amazon.nova-lite-v1:0
2026-12-03T01:40:26.713000+00:00 2026/12/03/[$LATEST]33a98eaa9e7e476a8598e2c46da6ac43 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私はリアルタイムの情報にアクセスする能力がありません。天気については、お住まいの地域の天気予報をチェックするか、天気アプリやウェブサイトを利用することをおすすめします。天気に関する最新情報を得るためには、地元のニュースチャンネルやラジオも参考にすると良いでしょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 71, "totalTokens": 79, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T01:40:26.715000+00:00 2026/12/03/[$LATEST]33a98eaa9e7e476a8598e2c46da6ac43 REPORT RequestId: f58450fb-a9ea-40b3-b33f-00a305f18ba1    Duration: 3047.76 ms    Billed Duration: 3397 msMemory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 348.81 ms
2026-12-03T01:40:45.815000+00:00 2026/12/03/[$LATEST]33a98eaa9e7e476a8598e2c46da6ac43 Using model: us.amazon.nova-lite-v1:0
2026-12-03T01:40:49.548000+00:00 2026/12/03/[$LATEST]33a98eaa9e7e476a8598e2c46da6ac43 Bedrock response: {"output": {"message": {"content": [{"text": "VAE（Variational Autoencoder）は、生成モデルの一種で、データを潜在空間にエンコードし、その潜在空間からデータをデコードして再生成するモデルです。VAEは深層学習に基づいており、潜在変数モデルの一種として位置づけられます。\n\nVAEは、潜在変数モデルの確率分布を近似するためにベイズ推論を用いる点が特徴です。具体的には、観測データを潜在変数に変換するエンコーダと、潜在変数を観測データに変換するデコーダで構成されます。エンコーダは観測データから潜在変数を生成し、デコーダは潜在変数から観測データを再生成します。VAEは、潜在変数の分布を正規分布として仮定し、潜在変数の生成過程を近似するエンコーダとデコーダのネットワークを学習します。\n\nVAEは、潜在変数の生成過程を近似するだけでなく、潜在変数の分布も近似します。具体的には、潜在変数の分布を正規分布として仮定し、その分布の平均と分散をエンコーダで推定します。そして、潜在変数を正規分布からサンプリングして、デコーダで観測データを再生成します。この過程により、観測データの生成過程を近似し、新しい観測データを生成することが可能になります。\n\nVAEは、画像生成やデータの次元削減などのタスクで活用されています。VAEは、潜在変数空間でのデータの分布を学習することで、データの生成過程を近似し、新しいデータを生成することが可能になります。また、VAEはデータの次元削減にも活用され、高次元のデータを低次元の潜在変数空間にマッピングすることで、データの可視化や特徴抽出が容易になります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 88, "outputTokens": 451, "totalTokens": 539, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T01:40:49.565000+00:00 2026/12/03/[$LATEST]33a98eaa9e7e476a8598e2c46da6ac43 REPORT RequestId: d1091f32-8e7e-4f99-96c5-9e73e47da023    Duration: 3750.16 ms    Billed Duration: 3751 msMemory Size: 128 MB     Max Memory Used: 90 MB
- 気づき・疑問：


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
