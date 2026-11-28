# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： search_glossary
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問： MCPを使用することで、エージェントの利便性をさらに高めることができると気づきを得た

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
https://cloud.google.com/blog/ja/topics/developers-practitioners/introducing-gemini-cli の理解
https://antigravity.google/docs/overview/　に従って環境構築
$ brew install --cask antigravity-cli # install 
$ agy #launch
- 結果：
https://antigravity.google/docs/mcp/ より複写

-- mcp_config.json
{
  "mcpServers": {
    "sqlite-explorer": {
      "command": "node",
      "args": ["/usr/local/bin/sqlite-mcp-server.js"],
      "env": {
        "SQLITE_DB_PATH": "/var/data/app.db"
      }
    }
}
- 気づき・疑問：
Gemini CLIは、現在 Gooble Antigravity　に名称変更されたことに気がついた
JSONファイルの書き方は、本環境のapp/mcp_servers.json とほぼ同じであった。