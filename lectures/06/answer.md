# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})、aws_aws___search_documentation({'search_phrase': 'Using versioning S3 buckets developer guide', 'topics': ['general']})
- 気づき・疑問：fetchの説明文を見ると、もともとインターネットにつなげないと言われていても、このツールで今はつなげる、という一文が英語で入っていた。説明文はそのままモデルに渡るから、外のサーバーを足せば、その提供者が書いた文でモデルの動きが変わりそうだと感じた。足す前に提供元を確かめろと言われていたのはこういうことかと実感できた。あと、AWSのツール名がaws_aws___search_documentationのようにawsが2回ついていた点が気になった。mcp_agent.pyを見たら、エージェントが設定ファイルのサーバー名をaws_として頭に付けていたので残りのaws___search_documentationがAWS側でつけたツール名ということになると思う。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Claude CodeとChatGPTの2つについて、MCPサーバーの設定方法を公式ドキュメントで調べ、演習のapp/mcp_servers.jsonと比べた。2026年11月30に調べた。Claude Codeが https://code.claude.com/docs/en/mcp 、ChatGPTが https://developers.openai.com/api/docs/guides/developer-mode と https://developers.openai.com/api/docs/guides/secure-mcp-tunnels 。
- 結果：Claude Codeは演習の設定ファイルとほとんど同じで、プロジェクトの一番上の.mcp.jsonか、ホームの~/.claude.jsonにmcpServersを書く。claude mcp addというコマンドでも登録できる。commandとargsで起動するところは同じだが、URLでつなぐサーバーはtypeにhttpなどを書かないと、コマンドで起動するサーバーだと思われて飛ばされる。演習のエージェントはurlだけで自動でStreamable HTTPとして扱っていたので、awsの1行はそのままだと動かない。有効にする範囲は、今のプロジェクトで自分だけ、チームで共有、自分のすべてのプロジェクトで、チームで共有した設定のサーバーは使う前に承認を求められる。ChatGPTは設定ファイルではなく、Web版のPluginsの画面で名前とURLを入れて登録する。commandにあたる書き方は見つからず、つなげるのはURLのサーバーだけで手元のサーバーはSecure MCP Tunnelでtunnel-clientというプログラムを動かしてつなぐ。使えるのは自分用か作ったワークスペースの中で、登録の途中でリスクの警告に同意する必要がある。
- 気づき・疑問：MCPは共通の決まりだから設定もどこでも同じだと思っていたが、そろっていたのはやりとりの形くらいで、サーバーをどこで動かし、誰が許すかは考えていたものと反対でばらばらだった。Claude Codeは利用者のパソコンで動くので、自分の責任でコマンドを起動させられる。ChatGPTはOpenAIの側から外につなぐので、他人の書いたコマンドを動かすわけにはいかずURLだけにしたのだと思う。commandには自分の環境を触らせるリスク、urlには入力が外に出るリスクがあるはずで、ChatGPTは前者をあらかじめ背負わないようになっている。トンネルも手元のサーバーをURLのように見せる仕組みなので、方針は同じに見える。このままMCPサーバーはURLで提供するのが当たり前になって、commandで起動する形は手元で試す用だけになるのか。それと、登録したあとでサーバーが説明文を書き換えたら、利用者は気づけるのか。fetchのように説明文でモデルの動きを変えられるなら、最初に一度確認するだけでは足りない気がする。