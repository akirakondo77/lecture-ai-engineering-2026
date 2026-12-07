# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
  - `[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：
  - `[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
  - `[tool call]   glossary_search_glossary({'query': 'MCP'})`
- STEP 4 の [tool call]：
  - `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング とは'})`
  - `[tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning S3 bucket Amazon Simple Storage Service', 'topics': ['general']})`
- 気づき・疑問：(1) モデルは質問文をそのまま渡さず、query を「3レベル」「MCP」のように短い用語に絞っていた。(2) STEP 3 では、指示していないのに fetch_fetch のあと glossary_search_glossary も呼ばれた。(3) STEP 4 では search_documentation が 2 回呼ばれ、2 回目は検索語が日本語から英語に変わった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Claude Code の公式ドキュメントでMCPサーバーの設定方法を調べ、演習の app/mcp_servers.json と比べた。
- 結果：
  - 共通点：最上位のキーが mcpServers で、サーバー名をキーにする。。
  - 違い1：外部サーバーは type（http など）が必須。url だけで type がない項目は設定エラーになり、そのサーバーは読み込まれない。演習の aws（url だけ）は、そのままでは Claude Code で動かない。
  - 違い2：置き場所。Claude Code は local・project・user の 3 つの範囲があり、project はプロジェクト直下の .mcp.json、local と user は ~/.claude.json に入る。演習は app/mcp_servers.json の 1 つだけ。
  - 違い3：Claude Code は env・headers を書け、${VAR} や ${VAR:-既定値} で環境変数を差し込める。project の .mcp.json は、対話で使うとき最初に承認を求められる。
  - 追加の方法：設定ファイルを直接書くほか、claude mcp add --transport http 名前 URL のコマンドでも足せる。
- 気づき・疑問：mcpServers という形が同じなので、他のソフトの設定をそのまま貼れば動くと思っていたが、type の有無で動かない場合があると分かった。
