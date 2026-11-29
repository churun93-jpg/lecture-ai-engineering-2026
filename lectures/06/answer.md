# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`（`app.agent --list-tools` では `search_materials`）
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  `[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニングとは'})`
  `[tool call]   aws_aws___read_documentation({'requests': [{'url': 'https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html'}]})`
- 気づき・疑問：エージェント本体のコードを一切書き換えなくても、`app/mcp_servers.json` にローカル起動コマンド（`uv` や `uvx`）や外部URL（`https://...`）を追記するだけで、自作サーバー・公開パッケージ・外部クラウド上のサーバーのツールがすべて `サーバー名_ツール名` という統一された形式でモデルに渡り、質問に応じて自律的に使い分けられることを確認できた。また、外部のMCPサーバーを接続する際は、提供元の信頼性やプライベートIP・`robots.txt` の扱い、外部へ送信される情報などのリスクを事前に確認する必要があると感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：エージェント側のコード（`app/mcp_agent.py`）や設定ファイル（`app/mcp_servers.json`）は一切変更せず、サーバー側の `app/mcp_server.py` の TODO 行の下に `server.tool()(tools.get_lecture_summary)` の1行を書き足した。その上で `--list-tools` による一覧確認、「第2回では何を学びますか？」という質問での `--trace` 実行、`uv run pytest -q` によるテスト実行を行った。
- 結果：
  - ツール一覧（`--list-tools`）：モデルに見えているツールが 7個 から 8個 に増え、`[glossary_get_lecture_summary]`（引数：`{"lecture": {"title": "Lecture", "type": "integer"}}`）が追加された。
  - 質問の実行（`--trace`）：
    - `[tool call]   glossary_get_lecture_summary({'lecture': 2})` が呼び出された。
    - `[tool return]` で `# 第2回 ファインチューニングとLoRA` の要点データが返り、事前学習とFTの違い・SFT・PEFTとLoRA・QLoRA・演習内容について正しく回答された（`[usage] 入力 5,942 tokens / 出力 268 tokens / モデル応答 2 回`）。
  - テスト実行（`uv run pytest -q`）：`21 passed in 4.63s` となり、全21件のテストがすべて通過した。
- 気づき・疑問：エージェントは起動するたびに接続先の MCP サーバーへ公開ツールの一覧（関数名・docstringの説明文・型ヒントからの引数スキーマ）を問い合わせる仕組みになっているため、サーバー側（`app/mcp_server.py`）に1行追加するだけでクライアント側を一切変更せずに新機能を使えるという、MCP によるサーバーとクライアントの疎結合化のメリットを実感できた。
