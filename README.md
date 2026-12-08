# Muse custom connectors

Two custom connectors for Muse, the personal AI agent. Each connector is
a folder with a `connector.yaml`, a `CONNECTOR.md`, and a `bin/client.py`
(MCP client). MIT licensed (see LICENSE).

## context7

Fetch current, version-specific library documentation and code examples
from Context7's index of 170k+ libraries, through its hosted MCP server
(`https://mcp.context7.com/mcp`). Anonymous requests work at low rate
limits; a registered API key raises the limit. Tools:
`resolve-library-id`, `query-docs`.

## deepwiki

Read AI-generated wiki documentation and ask grounded questions about
any public GitHub repository, without cloning it, through DeepWiki's
hosted MCP server (`https://mcp.deepwiki.com/mcp`). No sign-in, no API
key, no account. Tools: `read_wiki_structure`, `read_wiki_contents`,
`ask_wiki_question`.

## Using these

These connectors were written for Muse's custom-connector system. Each
`bin/client.py` authenticates through Muse's secure credential flow
(`dynamic_credentials`, surrogate exchange) — no key, token, or password
appears in any file. Drop a connector folder into your custom-connectors
directory and follow its `CONNECTOR.md` to connect.
