# Connect a Celonis MCP server to Copilot Studio

This guide shows how to create a Celonis MCP server and connect it to an agent with the prebuilt **Celonis MCP Server** connector.

Team names, server IDs and other workspace-specific details have been replaced with placeholders. Screenshots from our own tenant have agent names, existing tools and timestamps redacted. Screenshots credited to Celonis are linked from its documentation and require an internet connection; they show Celonis's own example environments, not your workspace.

## Before you start

- You need access to the relevant Celonis team and package, plus permission to create an OAuth client. An administrator may need to grant package access.
- You need an agent and permission to add tools in the intended Copilot Studio environment. The Celonis connector is a **premium, preview** connector; availability can depend on the environment, licensing and data policies.
- Have the data and the knowledge model or other assets that your MCP tools will use ready in Celonis. Uploaded data does not automatically become available through every MCP server.
- Keep the client secret out of documents, screenshots, source code and chat. Store and share it through an approved secret-management process.

Replace the placeholders below with values from your own team:

| Item | Format |
|---|---|
| Celonis team URL | `https://<team>.<realm>.celonis.cloud` |
| Team and Realm for the connector | `<team>.<realm>` |
| MCP server URL | `https://<team>.<realm>.celonis.cloud/studio-copilot/api/v1/mcp-servers/mcp/<mcp-server-id>` |

## Part 1: In Celonis

### 1. Create an MCP server asset

1. Sign in to your Celonis team and select **Studio** in the left navigation.
2. Open the space and package that contain the data you want to expose.
3. In the package's left pane, select **Create** or **New asset**, depending on the interface.
4. Choose **Agent Tools (MCP)** or **MCP Server**. Give the asset a name and select the appropriate knowledge model when prompted.
5. In the asset editor, select **Add Tools**. Choose and configure the tools the agent needs. Check their descriptions and whether they read data or can make changes.
6. Make sure the chosen knowledge model, tools and permissions expose only the data and actions intended for this agent.

A full process-mining scenario is not a prerequisite: an MCP server can expose configured tools over uploaded data, provided the required Celonis data and knowledge-model setup is in place.

![Celonis package editor showing the new asset area, MCP server URL, Add Tools and Deploy controls](https://developer.celonis.com/assets/mcp-create-celonis-mcp.9843e1a83f12bc8a8e04d5051e7a0376176244ede6c85618d5fabe48630b1a04.a8ea4255.png)

*Celonis reference screenshot: **New asset** is on the left; **Add Tools** is at the lower right. The names and URL are Celonis's examples.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

### 2. Deploy the asset and copy its MCP server URL

1. For a **new or changed** asset, create a package version if your interface asks for one. Select **Deploy**, review the selected version and target, and deploy using your organization's release process.
2. Reopen the MCP asset. At the top, find **MCP server URL** or **Published Server URL**.
3. Select **Copy URL** or **Copy to clipboard**. Keep this value for the connection in Part 2.

![Celonis MCP server editor showing the published server URL and the copy button](https://developer.celonis.com/assets/mcp-server.110097acebd794f238e61d27704121b42a20e7fb0bb28ea05c9dd88f642ff690.a6bd5218.png)

*Celonis reference screenshot: copy the URL shown inside the asset. The URL in this image belongs to Celonis's example.* [Source](https://developer.celonis.com/mcp-server-asset/getting-started)

An MCP server URL has this format:

```text
https://<team>.<realm>.celonis.cloud/studio-copilot/api/v1/mcp-servers/mcp/<mcp-server-id>
```

The browser address for editing the asset and the data-pool address are different URLs. Enter the **MCP server URL** in Copilot Studio, not either of those addresses.

![Celonis deployment dialog with the deployment time redacted](./images/deployment-dialog.png)

*Example deployment dialog. The deployment time has been redacted. A version already being deployed does not mean later draft changes are live.*

### 3. Invite a user, if needed

Skip this step if the person who will authorize the connection already has a Celonis account and access to the package and its data.

1. Select the **Admin & Settings** icon in the Celonis left navigation.
2. Select **Users**, then **Invite new users**.
3. Enter the person's email address. Choose the appropriate member or administrator role if prompted; use the least access the person needs.
4. Send the invitation and grant access to the relevant package and data according to your organization's process.

Only an authorized administrator should invite users or change permissions. A team account alone does not automatically grant access to every package.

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
| Require PKCE | The demonstrated setup used **Off**. Verify connector support and your organization's policy before changing it. |

The redirect URI above is the fixed callback for the **prebuilt** connector. A custom connector may provide a different callback; use the exact callback provided by that connector instead. For other clients, follow their own PKCE and redirect requirements.

Celonis's published guide for the prebuilt connector lists the other settings in the table but does not explicitly state a PKCE setting. If the interface or your organization's security policy differs from the walkthrough, confirm the supported setting with Celonis and Microsoft before changing the policy.

![Celonis OAuth client configuration showing authorization code, redirect URI, client-secret methods, refresh token and Define Scopes](https://developer.celonis.com/assets/mcp-new-configuration.cf5fc9ac9248ff786d7689d2601cade95864c3c689a48321dbca43b4b7604a5a.a6bd5218.png)

*Celonis reference screenshot: fill the fields, select both client-secret methods and **Refresh Token**, then choose **Define Scopes**. This image does not show the PKCE control.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

5. Select **Define Scopes**.
6. Search for `mcp`, expand the **mcp** group, and select **MCP Server Execute**, shown as `mcp-asset.tools:execute`. This is the scope needed for the MCP server.
7. Select **Create**. Copy the **Client ID** and **Client Secret** from the credentials screen and store them securely. The secret may only be shown once.

![Celonis Define Scopes screen with mcp-asset.tools:execute selected](https://developer.celonis.com/assets/mcp-select-scope.e8ed661004f6ed518a5d519fc343c2e992a471959f69f8b2e6d914d5f67815c8.a8ea4255.png)

*Celonis reference screenshot: select the single MCP execution scope, then **Create**. The image comes from Celonis's custom-connector article; the scope is the same for the prebuilt connector.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

### 5. Grant access to the package and asset

1. Return to **Studio** and open the package containing the MCP asset.
2. Select **Permissions** in the package header, or open the asset's permissions if your interface provides them there.
3. Find the new OAuth client and grant the **Use** permission for the relevant package or MCP asset. If you cannot manage permissions, ask the package administrator.
4. Make sure the person who will sign in also has access to the relevant package, knowledge model and data.

The **Authorization Code** flow is delegated: the connection acts with the Celonis access of the account that authorizes it, subject to the OAuth client's scope and package/asset permissions. A client ID and secret alone do not replace user sign-in or grant access to every workspace. Depending on the agent's connection settings, the authorizing account can be a shared maker account or each individual user; check which identity your agent uses.

## Part 2: In Copilot Studio

### 6. Open the preview portal and your agent

1. Open [Copilot Studio preview](https://copilotstudio.preview.microsoft.com/) and sign in to the intended Microsoft tenant.
2. Select the correct Power Platform environment.
3. Open the agent that should use the Celonis server.
4. In the new agent experience, select **Build** and then **Tools** in the components panel. In the standard experience, open the agent's **Tools** tab and select **Add a tool**.

![Copilot Studio agent navigation with the agent name redacted and the Build tab outlined](./images/copilot-build-tab.png)

*The agent name has been redacted. Select the outlined **Build** tab. This preview portal address is separate from the agent's **Preview** testing tab.*

In the new agent experience (Microsoft Copilot harness), the components panel is on the right of the **Build** page. Click the **Tools** row or its **+** to open **Add a tool**.

![New agent experience components panel with the Tools row outlined](./images/new-harness-tools.png)

*New agent experience: click the outlined **Tools** row (or the **+** at its right). The agent's existing tools have been redacted.*

If the connector is missing, check the selected environment, preview availability, premium licensing and the organization's data policies. Opening the preview portal alone does not guarantee that a connector is enabled in every environment.

### 7. Select the prebuilt Celonis MCP tool

1. In **Tools**, select **Add a tool** if the tool picker is not already open.
2. Click the search box and type `Celonis`.
3. In the results, select **Celonis MCP Server**, published by Celonis. Do not select **Celonis Information Retrieval** or the trigger actions listed under the **Celonis** connector group. Do not use the **Create new** Model Context Protocol option or the **+ Add** button next to the search box: those create a custom tool rather than selecting the prebuilt connector.
4. On the server's details page, select **Add**. In the standard experience, open its connection setup and choose **Create new connection** when prompted.

![New agent experience Add a tool dialog with Celonis typed in the search box and the Celonis MCP Server result outlined](./images/new-harness-search-celonis.png)

*New agent experience: (1) type `Celonis` in the search box, then (2) click the **Celonis MCP Server** result. The blurred results above it belong to a separate Celonis connector; ignore them.*

![Celonis MCP Server details page in the new agent experience with the Add button outlined](./images/new-harness-celonis-add.png)

*New agent experience: on the details page, select **Add**. This opens the connection form in step 8.*

![Standard Copilot Studio Add tool dialog with the Celonis MCP Server tile in the right column](https://developer.celonis.com/assets/mcp-add-tool.bf9cac31d260c1678a94a0d9b7e800f0ead3c09a600a084d43f5da3bf7fd6c0b.a6bd5218.png)

*Celonis reference screenshot of the standard experience: select the **Celonis MCP Server** tile in the right column. The search box is empty in this image; your results will be filtered after you type `Celonis`. The new harness may look different.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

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

*New agent experience: (1) fill in the four required fields, then (2) select **Create**. **Create** stays unavailable until every required field has a value. **Display name** is optional.*

![Connection form with MCP server URL, Team and Realm, Client ID and Client Secret fields](https://developer.celonis.com/assets/mcp-connect-to-mcp-server.cd8d84cf16ea7b054af1427009579f23731767facb1a7ef5c40fe0a11ce6594f.a6bd5218.png)

*Celonis reference screenshot: enter the four connection values and select **Create**. Never put a real secret into a guide or screenshot.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

1. Select **Create**. If prompted, sign in with the intended Celonis account and authorize the requested access. Use that organization's normal sign-in method, which may be single sign-on.
2. Select **Add and configure** or **Add**, as shown in your agent experience.
3. Review the connected server's tools and enable only the tools the agent should use. Save and publish the agent when your change is approved.
4. If authorization is requested only on first use, follow the agent's **Open connection manager** link, select **Connect**, and complete Celonis sign-in.

![Copilot Studio server details showing the connected MCP server and its tools](https://developer.celonis.com/assets/mcp-view-tools.f6d58886e7b5d3d041676e1c85b4ac9c1abf3be18c9baaa382db9030b5a27278.a6bd5218.png)

*Celonis reference screenshot: the server's details show its connection and available tools. Your agent's layout may differ.* [Source](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

### 9. Check the connection

In the agent's **Preview** or test pane, ask a read-only question that requires the configured data, for example: "Using Celonis, show the suppliers' on-time delivery rates." Check the activity trace or tool details to confirm the Celonis tool was called and compare the answer with the source data. Use a permitted test environment and avoid write-enabled tools unless you intend to change data.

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
