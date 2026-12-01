# Connect a Celonis MCP server to Copilot Studio

English | [日本語](./README.ja.md)

This guide shows how to create a Celonis MCP server and connect it to an agent with the prebuilt **Celonis MCP Server** connector.

Need a custom connector instead (for example, to name each connection)? See [Custom connector](./CUSTOM-CONNECTOR.md).

Screenshots marked as Celonis reference screenshots come from the Celonis documentation.

## Before you start

- You need access to the relevant Celonis team and package, plus permission to create an OAuth client. An administrator may need to grant package access.
- You need a Copilot Studio agent you can edit. **Celonis MCP Server** is a premium, preview connector.
- Have the data and the knowledge model or other assets that your MCP tools will use ready in Celonis. Uploaded data does not automatically become available through every MCP server.

Replace the placeholders below with values from your own team:

| Item | Format |
|---|---|
| Celonis team URL | `https://<team>.<realm>.celonis.cloud` |
| Team and Realm for the connector | `<team>.<realm>` |
| MCP server URL | `https://<team>.<realm>.celonis.cloud/studio-copilot/api/v1/mcp-servers/mcp/<mcp-server-id>` |

## How authentication works

The connector uses OAuth 2.0 with the **Authorization Code** grant:

1. You register an OAuth client in Celonis (step 4). Its client ID and secret identify Copilot Studio to Celonis. They do not grant access to data on their own.
2. When the connection is created (step 8), Copilot Studio opens a Celonis sign-in window. A Celonis user signs in and approves the `mcp-asset.tools:execute` scope.
3. Celonis redirects to `https://global.consent.azure-apim.net/redirect/celonismcpserver` with an authorization code. The connector exchanges it, using the client ID and secret, for an access token and a refresh token.
4. Every MCP call runs as that Celonis user. The agent sees only what the user can see, and only on packages where the OAuth client has the **Use** permission (step 5).
5. The refresh token keeps the connection working without signing in again until it expires or is revoked.

In Copilot Studio, the tool's connection can use the maker's credentials (one shared Celonis sign-in) or end-user credentials (each user signs in to Celonis on first use). Choose this in the tool's settings after you add it.

## Part 1: In Celonis

### 0. Create a knowledge model (if the dropdown shows None)

When you create the MCP asset, the **Knowledge model** dropdown only lists knowledge models in the **same package**. If it shows **None**, the package has no knowledge model yet. Build one first:

1. **Data pool.** In **Data Integration**, open or create a data pool and upload your files (**Data Jobs** or **File upload**). The tables must be loaded into the pool before you continue.
2. **Data model.** In the data pool, select **Data models** > **New data model**, add the tables, and define the foreign keys between them. Process mining needs an activity table, but uploaded data without one works for MCP. Select **Load** and wait until the load finishes.
3. **Package variable.** In **Studio**, open the package that will hold the MCP asset. Go to **Settings** > **Variables**, add a variable of type **Data model**, and point it at the data model from step 2.
4. **Knowledge model.** In the same package, select **New asset** > **Knowledge model**. Choose type **Base** and select the data model variable from step 3. Celonis creates one record per table, with the columns as attributes.
5. Optionally add KPIs and calculated attributes (PQL), and give every attribute a one-line description. The MCP server passes the descriptions to the agent, which uses them to pick the right field.
6. Publish the package. The knowledge model now appears in the dropdown in step 1.

If the knowledge model exists in a different package, either create the MCP asset in that package or create a new knowledge model in this one. You can't select a knowledge model from another package.

### 1. Create an MCP server asset

1. Sign in to your Celonis team and select **Studio** in the left navigation.
2. Open the space and package that contain the data you want to expose.
3. In the package's left pane, select **Create** or **New asset**, depending on the interface.
4. Choose **Agent Tools (MCP)** or **MCP Server**. Give the asset a name and select the appropriate knowledge model when prompted.
5. In the asset editor, select **Add Tools** and choose the tools the agent needs.

The data tools (such as `get_knowledge_model`, `search_data` and `load_data`) read through a knowledge model, so you need one if the agent should answer questions about your data. Process mining is not required: uploaded tables work, as long as they go through this chain:

```text
Data pool (uploaded files) -> Data model -> Knowledge model -> Agent Tools (MCP) asset
```

The knowledge model defines which records, attributes and KPIs the agent can see. Tools that only trigger actions, such as an Action Flow, do not read from it.

![Celonis package editor showing the new asset area, MCP server URL, Add Tools and Deploy controls](https://developer.celonis.com/assets/mcp-create-celonis-mcp.9843e1a83f12bc8a8e04d5051e7a0376176244ede6c85618d5fabe48630b1a04.a8ea4255.png)

*Celonis reference screenshot: **New asset** is on the left; **Add Tools** is at the lower right. The names and URL are Celonis's examples.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

### 2. Deploy the asset and copy its MCP server URL

1. Create a package version if asked, then select **Deploy**.
2. Reopen the MCP asset. At the top, find **MCP server URL** or **Published Server URL**.
3. Select **Copy URL** or **Copy to clipboard**. Keep this value for the connection in Part 2.

![Celonis MCP server editor showing the published server URL and the copy button](https://developer.celonis.com/assets/mcp-server.110097acebd794f238e61d27704121b42a20e7fb0bb28ea05c9dd88f642ff690.a6bd5218.png)

*Celonis reference screenshot: copy the URL shown inside the asset. The URL in this image belongs to Celonis's example.* [Source](https://developer.celonis.com/mcp-server-asset/getting-started)

An MCP server URL has this format:

```text
https://<team>.<realm>.celonis.cloud/studio-copilot/api/v1/mcp-servers/mcp/<mcp-server-id>
```

The browser address for editing the asset and the data-pool address are different URLs. Enter the **MCP server URL** in Copilot Studio, not either of those addresses.

![Celonis deployment dialog](./images/deployment-dialog.png)

*Deployment dialog. Deploy again after every change; draft changes are not live.*

### 3. Invite a user, if needed

Skip this step if the person who will authorize the connection already has a Celonis account and access to the package and its data.

1. Select the **Admin & Settings** icon in the Celonis left navigation.
2. Select **Users**, then **Invite new users**.
3. Enter the person's email address and choose **Member** or **Admin**.
4. Send the invitation.

### 4. Create the OAuth application

1. In Celonis, open **Admin & Settings**.
2. Select **Applications** in the left menu.
3. Select **Add New Application** in the upper-right corner, then **OAuth Client**.

![Celonis Applications page with Applications and OAuth Client highlighted](https://developer.celonis.com/assets/applications-screen.3d9314966d9c198bce824871023cec25b160e74f146596b622b8eae1bcaa04bf.1df0a4ac.png)

*Celonis reference screenshot: **Users** is above **Applications** in the left menu. The expanded button at the top right shows **OAuth Client**.* [Source](https://developer.celonis.com/celonis-apis/connecting-to-celonis-platform)

4. Complete the first page of the OAuth client form:

| Field | Value for the prebuilt Celonis connector |
|---|---|
| Name and description | A recognizable name and description, such as `Copilot Studio - Celonis MCP` |
| Grant Type | **Authorization Code** |
| Redirect URI | `https://global.consent.azure-apim.net/redirect/celonismcpserver` |
| Authentication Methods | **Client Secret** |
| Client Secret Basic | Selected |
| Client Secret Post | Selected |
| Refresh Token | On |
| Require PKCE | **Off** (required for Copilot Studio) |

The redirect URI above is the fixed callback for the **prebuilt** connector. If you build your own connector, use the callback that connector gives you.

![Celonis OAuth client configuration showing authorization code, redirect URI, client-secret methods, refresh token and Define Scopes](https://developer.celonis.com/assets/mcp-new-configuration.cf5fc9ac9248ff786d7689d2601cade95864c3c689a48321dbca43b4b7604a5a.a6bd5218.png)

*Celonis reference screenshot: fill the fields, select both client-secret methods and **Refresh Token**, then choose **Define Scopes**. This image does not show the PKCE control.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

5. Select **Define Scopes**.
6. Search for `mcp`, expand the **mcp** group, and select **MCP Server Execute**, shown as `mcp-asset.tools:execute`. This is the scope needed for the MCP server.
7. Select **Create**. Copy the **Client ID** and **Client Secret** from the credentials screen. The secret is shown only once.

![Celonis Define Scopes screen with mcp-asset.tools:execute selected](https://developer.celonis.com/assets/mcp-select-scope.e8ed661004f6ed518a5d519fc343c2e992a471959f69f8b2e6d914d5f67815c8.a8ea4255.png)

*Celonis reference screenshot: select the single MCP execution scope, then **Create**. The image comes from Celonis's custom-connector article; the scope is the same for the prebuilt connector.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

### 5. Grant access to the package and asset

1. Return to **Studio** and open the package containing the MCP asset.
2. Select **Permissions** in the package header, or open the asset's permissions if your interface provides them there.
3. Find the new OAuth client and grant the **Use** permission for the package or MCP asset.

Permissions are delegated: the connection can reach the same workspaces as the Celonis user who signs in. You still sign in with a Celonis user either way.

## Part 2: In Copilot Studio

### 6. Open the preview portal and your agent

1. Open [Copilot Studio preview](https://copilotstudio.preview.microsoft.com/). The standard Celonis MCP connector only shows up in the preview portal.
2. Select your environment.
3. Open your agent.
4. In the new agent experience, select **Build** and then **Tools** in the components panel. In the standard experience, open the agent's **Tools** tab and select **Add a tool**.

![Copilot Studio agent navigation with the Build tab outlined](./images/copilot-build-tab.png)

*Select the **Build** tab.*

In the new agent experience (Microsoft Copilot harness), the components panel is on the right of the **Build** page. Click the **Tools** row or its **+** to open **Add a tool**.

![New agent experience components panel with the Tools row outlined](./images/new-harness-tools.png)

*New agent experience: click the **Tools** row (or the **+** at its right).*

### 7. Select the prebuilt Celonis MCP tool

1. In **Tools**, select **Add a tool** if the tool picker is not already open.
2. Click the search box and type `Celonis`.
3. In the results, select **Celonis MCP Server**, published by Celonis. Do not select **Celonis Information Retrieval** or the trigger actions listed under the **Celonis** connector group. Do not use the **Create new** Model Context Protocol option or the **+ Add** button next to the search box: those create a custom tool rather than selecting the prebuilt connector. For the custom route, see [Custom connector](./CUSTOM-CONNECTOR.md).
4. On the server's details page, select **Add**. In the standard experience, open its connection setup and choose **Create new connection** when prompted.

![New agent experience Add a tool dialog with Celonis typed in the search box and the Celonis MCP Server result outlined](./images/new-harness-search-celonis.png)

*New agent experience: (1) type `Celonis` in the search box, then (2) click the **Celonis MCP Server** result. Ignore the blurred results above it.*

![Celonis MCP Server details page in the new agent experience with the Add button outlined](./images/new-harness-celonis-add.png)

*New agent experience: on the details page, select **Add**. This opens the connection form in step 8.*

![Standard Copilot Studio Add tool dialog with the Celonis MCP Server tile in the right column](https://developer.celonis.com/assets/mcp-add-tool.bf9cac31d260c1678a94a0d9b7e800f0ead3c09a600a084d43f5da3bf7fd6c0b.a6bd5218.png)

*Celonis reference screenshot of the standard experience: select the **Celonis MCP Server** tile in the right column.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

### 8. Create the connection and sign in

Enter the values from Part 1:

| Connection field | What to enter |
|---|---|
| **Celonis MCP Server URL** | The URL copied from the deployed MCP asset in step 2 |
| **Team and Realm** | The part of the team hostname before `.celonis.cloud` |
| **Client ID** | The OAuth client ID from step 4 |
| **Client Secret** | The corresponding OAuth client secret from step 4 |

For a team URL such as `https://<team>.try.celonis.cloud`, **Team and Realm** is `<team>.try`. Include the realm, such as `.try` or `.eu-1`; omit `https://` and `.celonis.cloud`. Use the realm shown in your own team's URL.

![New agent experience connection form with the four required fields and the Create button outlined](./images/new-harness-connection.png)

*New agent experience: (1) fill in the four fields, then (2) select **Create**.*

![Connection form with MCP server URL, Team and Realm, Client ID and Client Secret fields](https://developer.celonis.com/assets/mcp-connect-to-mcp-server.cd8d84cf16ea7b054af1427009579f23731767facb1a7ef5c40fe0a11ce6594f.a6bd5218.png)

*Celonis reference screenshot of the standard experience.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

1. Select **Create** and sign in to Celonis when the OAuth window opens.
2. Select **Add and configure** or **Add**, as shown in your agent experience.
3. Turn on the tools the agent should use, then save and publish the agent.
4. If authorization is requested only on first use, follow the agent's **Open connection manager** link, select **Connect**, and complete Celonis sign-in.

![Copilot Studio server details showing the connected MCP server and its tools](https://developer.celonis.com/assets/mcp-view-tools.f6d58886e7b5d3d041676e1c85b4ac9c1abf3be18c9baaa382db9030b5a27278.a6bd5218.png)

*Celonis reference screenshot: the connected server and its tools.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

### 9. Check the connection

In the agent's **Preview** or test pane, ask a read-only question that requires the configured data, for example: "Using Celonis, show the suppliers' on-time delivery rates." Check the activity trace to confirm the Celonis tool was called.

## Troubleshooting

| Symptom | Check |
|---|---|
| **Celonis MCP Server** does not appear | Preview portal and environment, connector availability, premium licensing, and Power Platform data policies. |
| Redirect URI mismatch | The prebuilt connector uses `https://global.consent.azure-apim.net/redirect/celonismcpserver` exactly. A custom connector can have a different callback. |
| Sign-in or authorization fails | The client ID and secret, Authorization Code grant, refresh-token and PKCE settings, and the `mcp-asset.tools:execute` scope. |
| Signed in but access is denied | The authorizing user's Celonis access and the OAuth client's **Use** permission on the package or asset. |
| Tools are missing or data is stale | The MCP server URL, enabled tools, configured data/knowledge model, and the version deployed to the target. Draft changes are not necessarily deployed. |

## References

- [Celonis: MCP server getting started](https://developer.celonis.com/mcp-server-asset/getting-started)
- [Celonis: prebuilt connector for Copilot Studio](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)
- [Microsoft: Celonis MCP Server connector](https://learn.microsoft.com/en-us/connectors/celonismcpserver/)
- [Microsoft: add a tool in the new agent experience](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-tools-custom-agent)
