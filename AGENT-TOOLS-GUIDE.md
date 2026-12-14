# Using the USAi API with agents and other OpenAI-compatible tools

The USAi API follows the OpenAI Chat Completions format, so most tools that let you set an "OpenAI-compatible" server can use it: coding agents, chat clients, notebooks and SDKs. This page is what you need to point one at USAi.

## The three settings

| Setting | Value |
| --- | --- |
| Base URL | `https://api.[agency].usai.gov/api/v1` (GSA's is `https://api.gsa.usai.gov/api/v1`) |
| API key | Your USAi API key, sent as `Authorization: Bearer <key>` |
| Model | A model ID from `GET /api/v1/models`, such as `claude-opus-5.5` |

Tools ask for the base URL in different words: "base URL", "API base", "endpoint" or "OpenAI-compatible server". Give the address **up to and including `/api/v1`**. The tool adds `/chat/completions` itself. The web address of USAi Chat (`https://[agency].usai.gov`) is not the API: requests there return a web page.

Check the key and see the model IDs before you configure anything:

```sh
curl -s https://api.[agency].usai.gov/api/v1/models -H "Authorization: Bearer $USAI_API_KEY"
```

Use the `id` values exactly as listed. They are USAi's own names and do not always match the provider's (`claude_4_8_opus`, `claude-opus-5.5`, `gpt_5_5_default_v2`). Which models are listed depends on what your agency enabled in Models Manager.

## Setting it in common tools

Most tools built on the OpenAI SDKs read two environment variables:

```sh
export OPENAI_BASE_URL=https://api.[agency].usai.gov/api/v1
export OPENAI_API_KEY=<your USAi key>
```

In Python:

```python
import os

from openai import OpenAI

client = OpenAI(base_url="https://api.[agency].usai.gov/api/v1", api_key=os.environ["USAI_API_KEY"])
reply = client.chat.completions.create(model="claude-opus-5.5", messages=[{"role": "user", "content": "Hello"}])
```

A tool with its own settings file usually has a "provider: openai" or "custom OpenAI" option with the same three fields.

## What works for agents

Agents need tool calling (also called function calling) and usually streaming. Both work through USAi:

- **Tool calling:** send `tools` in the OpenAI format, and the reply has `tool_calls` and `finish_reason: "tool_calls"`. This was checked with Claude models on GSA's tenant.
- **Streaming:** `"stream": true` returns server-sent events in the OpenAI chunk format.
- **The tool name in every chunk:** when a streamed reply calls a tool, USAi sends the tool's whole `name` (and `id`) in every chunk, not only in the first. A client that joins the name from its pieces ends up with `bashbashbash`, and every tool call fails as unknown. If an agent keeps saying it called a tool that does not exist, this is why. Update the tool, or turn streaming off.

## Keys for something that keeps running

A personal API key is short-lived (7 days at GSA). That suits trying a tool. An agent or service that keeps running stops when its key expires.

- For a long-running agent, create a **Project** and use a **90-day project key** (see the [Administrator Guide](./Administrator-Guide.md#projects-and-90-day-api-keys)).
- Keep the key out of the command line and out of code you commit. Use a file only you can read (`chmod 600`), or your agency's secret store, and have the tool read it from there.
- An agent that runs shell commands should not pass the model key to those commands. Check how your tool handles that.
- If a key leaks, an Admin or API-Key-Admin can revoke it in API Key Management.

## Limits to plan for

- **Network:** like the rest of USAi, the API answers only from your agency's approved networks. A tool running on a home computer or a cloud server outside them cannot reach it.
- **Rate limit:** 3 calls per second per key. An agent that runs several conversations at once can hit `429`. Use separate keys, or ask support@usai.gov for more.
- **Budget:** a weekly API budget returns `429: budget limit reached for this billing cycle` when it runs out. Agents send their whole conversation with every call, so they use tokens faster than chat.
- **Features:** audio and structured output are not supported yet ([API guidance](<./(Template) USAi API guidance.docx>)).
