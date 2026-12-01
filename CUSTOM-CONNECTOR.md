# Custom connector for the Celonis MCP server

English | [日本語](./CUSTOM-CONNECTOR.ja.md) | [Back to the main guide](./README.md)

The main guide uses the prebuilt **Celonis MCP Server** connector. Build a custom connector instead when:

- You want to name each connection. The prebuilt connector gives every connection the same name, so several Celonis MCP servers become hard to tell apart.
- The prebuilt connector is not available in your environment or portal.

A custom connector is a Model Context Protocol tool that you create yourself in Copilot Studio. It gets its own redirect URL, and that URL has to be registered in the Celonis OAuth client.

## What to copy where

| Copy this from Celonis | Paste it into Copilot Studio (Add a Model Context Protocol server) |
|---|---|
| MCP server URL of the deployed asset (main guide, step 2) | **Server URL** |
| OAuth client **Client ID** | **Client ID** |
| OAuth client **Client Secret** | **Client secret** |
| Team URL + `/oauth2/authorize` | **Authorization URL**: `https://<team>.<realm>.celonis.cloud/oauth2/authorize` |
| Team URL + `/oauth2/token` | **Token URL template**: `https://<team>.<realm>.celonis.cloud/oauth2/token` |
| Team URL + `/oauth2/token` | **Refresh URL**: `https://<team>.<realm>.celonis.cloud/oauth2/token` |
| Scope of the OAuth client | **Scopes**: `mcp-asset.tools:execute` |

| Copy this from Copilot Studio | Paste it into Celonis |
|---|---|
| **Redirect URL** shown after you select **Create** | OAuth client > **Redirect Uris** (replaces the temporary value) |

`<team>.<realm>` is the part of your team hostname before `.celonis.cloud`, for example `<team>.try` or `<team>.eu-1`.

## Order of steps

The redirect URL only exists after the tool is created in Copilot Studio, but the OAuth client needs a redirect URI to be saved. So you create the client with a temporary URI, then replace it.

```text
Celonis: MCP asset + OAuth client (temporary redirect URI)
  -> Copilot Studio: create the MCP tool, copy its Redirect URL (don't select Next)
  -> Celonis: replace the redirect URI
  -> Copilot Studio: Next, create the connection, sign in
```

## Part 1: In Celonis

### 1. Create and deploy the MCP server asset

Follow steps 0 to 2 of the [main guide](./README.md). Copy the MCP server URL.

### 2. Create the OAuth client

1. Open **Admin & Settings** > **Applications**.
2. Select **Add New Application** > **OAuth Client**.
3. Fill in the form:

| Field | Value |
|---|---|
| Name and description | A name you'll recognize, such as `Copilot Studio - Celonis MCP (custom)` |
| Grant Type | **Authorization Code** |
| Redirect URI | Temporary: `https://global.consent.azure-apim.net/redirect/celonismcpserver`. You replace it in step 5. |
| Authentication Methods | **Client Secret**, with **Client Secret Basic** and **Client Secret Post** selected |
| Refresh Token | On |
| Require PKCE | **Off** (required for Copilot Studio) |

4. Select **Define Scopes**, search for `mcp` and select **MCP Server Execute** (`mcp-asset.tools:execute`).
5. Select **Create**. Copy the **Client ID** and **Client Secret**. The secret is shown only once.
6. Grant the OAuth client the **Use** permission on the package or MCP asset (main guide, step 5).

![Celonis Define Scopes screen with mcp-asset.tools:execute selected](https://developer.celonis.com/assets/mcp-select-scope.e8ed661004f6ed518a5d519fc343c2e992a471959f69f8b2e6d914d5f67815c8.a8ea4255.png)

*Celonis reference screenshot: select the MCP execution scope, then **Create**.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

## Part 2: In Copilot Studio

### 3. Create the Model Context Protocol tool

1. Open your agent and go to **Tools** > **Add a tool**.
2. Under **Create new**, select **Model Context Protocol**.

![Copilot Studio Add tool dialog with Model Context Protocol under Create new outlined](https://developer.celonis.com/assets/mcp-add-custom-tool.945f22e540567a6bc0c8127d1d74360964ea65390c36aa347cca5f8c76172110.a8ea4255.png)

*Celonis reference screenshot: **Model Context Protocol** under **Create new**.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

3. Enter a **Server name** and **Server description**. The name is what you'll see on the connection, so make it specific, for example `Celonis MCP - Procurement`.
4. Paste the MCP server URL into **Server URL**.
5. Under **Authentication**, select **OAuth 2.0**, then type **Manual**.

![Add a Model Context Protocol server form with server name, description, server URL, OAuth 2.0 and Manual](https://developer.celonis.com/assets/mcp-tool-details.b6992f1f0364a7473e43140003333bcd6449219a1ad8602897dce31cf99465d3.a8ea4255.png)

*Celonis reference screenshot: name, description, server URL, **OAuth 2.0**, **Manual**.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

6. Fill in the OAuth fields from the table at the top: **Client ID**, **Client secret**, **Authorization URL**, **Token URL template**, **Refresh URL** and **Scopes**. Leave **Redirect URL** empty; it is generated.
7. Select **Create**.

![OAuth fields with client ID, client secret, authorization URL, token URL, refresh URL, scopes and the Create button](https://developer.celonis.com/assets/mcp-add-mcp-server.2cab80b19b65da49dd2b11b4ffe62f3062b759f7e73bd36f19aa8a2f916414b8.a8ea4255.png)

*Celonis reference screenshot: the URLs use the team hostname followed by `/oauth2/authorize` or `/oauth2/token`.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

### 4. Copy the redirect URL

The page now says **Your tool was created successfully!** and shows a **Redirect URL** that starts with `https://global.consent.azure-apim.net/redirect/`. Copy it with the copy icon at the right of the field.

**Don't select Next yet.** Leave this page open.

![Tool created page with the generated Redirect URL and its copy icon](https://developer.celonis.com/assets/mcp-server-successful.86d27a6ce9fcc56cbdf8462ed1b0e59b19f44a9772a6e801a0877849656488e5.a8ea4255.png)

*Celonis reference screenshot: copy the **Redirect URL**.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

## Part 3: Back in Celonis

### 5. Replace the redirect URI

1. Open **Admin & Settings** > **Applications**.
2. On your OAuth client, select **⋯** > **Edit**.
3. In **Redirect Uris**, replace the temporary value with the redirect URL from step 4.
4. Check that **Require PKCE** is off.
5. Select **Define Scopes**, then **Save**.

![Edit OAuth Client form with the new redirect URI](https://developer.celonis.com/assets/mcp-redirect-uris.de54c34514a43e8326e7f5c212ac0c72320cc5959b2ec5823a7f8f645f01c9d6.a8ea4255.png)

*Celonis reference screenshot: the redirect URI from Copilot Studio in **Redirect Uris**. This image shows **Require PKCE** ticked; untick it for Copilot Studio.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

## Part 4: Back in Copilot Studio

### 6. Create the connection

1. On the page from step 4, select **Next**.

![Tool created page with the Next button outlined](https://developer.celonis.com/assets/mcp-tool-created-next.38b0a58c7786c5c57f334a687468670558bc6dcd40e81dd01f67300f1b70d47f.a8ea4255.png)

*Celonis reference screenshot: select **Next** only after the redirect URI is saved in Celonis.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

2. Open **Connection** and select **Create new connection**.
3. Sign in to Celonis in the window that opens.
4. Select **Add and configure** (or **Add**), turn on the tools the agent should use, then save and publish the agent.

![Add tool dialog with the connection dropdown](https://developer.celonis.com/assets/mcp-add-tool-connection.38de54da26d03a500b805c1fd47625ebbc9979558c43765f695c335769ae5569.a8ea4255.png)

*Celonis reference screenshot: create the connection.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

Test it the same way as in step 9 of the [main guide](./README.md).

## Troubleshooting

| Symptom | Check |
|---|---|
| Redirect URI mismatch at sign-in | The Celonis OAuth client still has the temporary URI. Paste the redirect URL generated for **this** tool (step 5). Each custom tool gets its own URL. |
| Sign-in fails after the redirect | **Require PKCE** is on. Turn it off. |
| `invalid_scope` | **Scopes** must be exactly `mcp-asset.tools:execute`. |
| Token request fails | Authorization, token and refresh URLs must use your own team hostname, with no trailing slash. |
| Connected but no tools or 403 | The OAuth client needs **Use** on the package or MCP asset, and the signed-in user needs access too. |

## References

- [Celonis: custom MCP server in Copilot Studio](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)
- [Microsoft: add an existing MCP server to an agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent)
