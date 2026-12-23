![Lemonado logo](https://storage.googleapis.com/lemonado-public-upload/lemonado_logo.png)

# Lemonado MCP server

Connect an external AI app to Lemonado. It can answer questions from your connected data and prepare changes in Google Ads and Meta Ads, which you approve before they are applied. Your connection determines which companies, sources, and tools the app can access.

- [Connect an app](https://docs.lemonado.io/external-ai)
- [MCP reference: tools, permissions, and examples](https://docs.lemonado.io/mcp-reference)

## Connect

1. Open your company in [Lemonado](https://app.lemonado.io).
2. Click the gear beside its name and choose **External access**.
3. Turn the connection on, select your AI app, and follow the setup instructions.
4. Ask the app to list the sources or accounts available through the connection.

A workspace owner or admin enables access. Follow the guide for OAuth or, where offered, a generated bearer token. Check the token's selected expiry and keep it private.

## MCP server address

For a custom MCP connection, use:

```text
https://mcp.lemonado.io/mcp
```

Configure a remote **Streamable HTTP** server in your client.

For ChatGPT or Claude, install Lemonado from the app's directory, or select your app in Lemonado's **External access** settings and follow its guide.

## Tools

The general `/mcp` address provides:

- `find_data_readers`, `list_data_readers`, and `query_data` for finding and querying data.
- `prepare_ad_change` for preparing changes in Google Ads and Meta Ads. A person approves each one.
- `list_connection_actions`, `get_action_details`, and `execute_action` for actions in other connected services.
- `show_ads`, `competitor_ads`, `competitor_summary`, and `ad_insights` for your own ads and your competitors' ads.
- `list_connectors`, `connect_data`, and `manage_connector` for connecting marketing sources.

See the [MCP reference](https://docs.lemonado.io/mcp-reference) for the full list, execution policies, and result limitations. Your client's tool list reflects the tools available to your connection; clients may add a prefix to their displayed names.

## AI, memory, and permissions

- **Queries:** `query_data` runs one `SELECT` and returns data. The external AI app interprets it.
- **Ad changes:** `prepare_ad_change` prepares a draft. ChatGPT and Claude show it as a review card, and other apps get a link to review it in Lemonado. Nothing changes in the ad account until a person approves it.
- **Other actions:** `execute_action` runs actions you have allowed in other connected services. Actions set to require approval return an error instead of running through an external MCP client.
- **Dedicated integrations:** ChatGPT and Claude have their own addresses and tool lists. See [integration details](https://docs.lemonado.io/mcp-reference#integration-details).
- **Memory:** These tools do not load or edit the memory files or instructions saved in Lemonado. Give the external AI app the relevant context separately.
- **Scope:** Requests remain subject to the connection's allowed companies, sources, and permissions. A supplied account ID does not grant access.

To stop access, turn off the connection in the company's **External access** settings.

## Troubleshooting and support

For missing tools, verify the server address and refresh tool discovery. For missing data, check the selected company, account, dates, and returned warnings. A partial result or query failure is not a measured zero.

See [access and troubleshooting](https://docs.lemonado.io/mcp-reference#access-and-troubleshooting), or contact [support@lemonado.io](mailto:support@lemonado.io). Include the server address, tool name, and error message, but never your token.
