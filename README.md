# Connect a language model to an MCP server with mcp-use

Use [mcp-use](https://github.com/mcp-use/mcp-use) to let a language
model list files through a Model Context Protocol (MCP) server.
[agent.py](agent.py) loads the server configuration, constructs a
`ChatOpenAI` client and gives `MCPAgent` up to 15 steps to complete the task.

![Connect a language model to an MCP server with mcp-use · Architecture and data flow](docs/architecture.svg)

## Run the example

1. Install Python and Node.js. The filesystem server starts through `npx`.
2. Open [mcp_config.json](mcp_config.json). Replace `/tmp` with the
   absolute path to a dedicated test directory containing only sample
   files. The configured model may receive directory listings.
3. Set `OPENAI_API_KEY` in your environment for the default model.
4. From the repository root, install the Python packages and run the agent.

```bash
python -m pip install -r requirements.txt
python agent.py
```

## Use a local model

With Ollama running and `llama3.1` available, install the optional adapter
with `python -m pip install langchain-ollama`. In `agent.py` replace the
`ChatOpenAI` import with `from langchain_ollama import ChatOllama` and
replace the model assignment inside `main()` with
`llm = ChatOllama(model="llama3.1")`. This variant uses the local model
without an OpenAI key.

## Links

- mcp-use: https://github.com/mcp-use/mcp-use
