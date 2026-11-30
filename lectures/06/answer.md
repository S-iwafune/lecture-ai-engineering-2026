# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：fetch はまず robots.txt を取得していることが HTTP Request の行に表示されれており、補足の表にある既定の動作（robots.txt で禁止されたページは取得しない）が、実際に働いているが確認できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を 1 行書き足し、`get_lecture_summary` を MCP のツールとして公開した。エージェント側の `app/mcp_servers.json` と `app/mcp_agent.py` は変えていない（`git status` で、変更が `app/mcp_server.py` だけであることを確認）。
- 結果：
  - `--list-tools` で、ツールが 7 個から 8 個に増え、`glossary_get_lecture_summary` が表示された（引数：`{"lecture": {"title": "Lecture", "type": "integer"}}`）
  - 「第2回では何を学びますか？」の [tool call]：`glossary_get_lecture_summary({'lecture': 2})`。返された第2回の要点をもとに回答し、モデル応答は 2 回だった
  - `uv run pytest -q`：21 passed
- 気づき・疑問：
  - エージェント側を変えなくてもツールが増えたのは、エージェントが `mcp_server.py` のファイルを読んでいるからではない。起動のたびにサーバーを起動し、MCP の通信でツールの一覧（名前・説明文・引数）を問い合わせているからだと分かった。AWS のサーバーのようにソースコードが見えなくても、ツールを取得できるのも同じ理由である。
  - その一方で、モデルが判断の材料にできるのは、サーバーが返す説明文と結果だけで、中で何が実行されるかは確かめられない。出所の分からないサーバーを使うと、次のリスクがある。
    1. 説明文や返す内容に指示が紛れ込んでいると、モデルが誘導される（プロンプトインジェクション）。`fetch_fetch` の説明文にも、モデルへの指示のような文（"this tool now grants you internet access"）がそのまま入っていた
    2. `command` で起動するサーバーは、自分の環境で、自分の権限で動くプログラムなので、起動しただけでファイルを読んだり外部に送ったりできる
    3. `url` で接続するサーバーでは、ツールに渡した内容が提供者に送られる
  - 設定ファイルに 1 行足すだけで使えて便利な分、提供元とリスクの記載を確認してから足すことが大事だと感じた。
