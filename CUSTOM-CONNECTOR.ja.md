# Celonis MCP サーバー用のカスタムコネクタ

[English](./CUSTOM-CONNECTOR.md) | 日本語 | [メインガイドに戻る](./README.ja.md)

メインガイドでは事前構築済みの **Celonis MCP Server** コネクタを使用します。次の場合は、代わりにカスタムコネクタを作成します。

- 接続ごとに名前を付けたい場合。事前構築済みコネクタではすべての接続が同じ名前になるため、複数の Celonis MCP サーバーを区別しにくくなります。
- 事前構築済みコネクタが環境またはポータルで利用できない場合。

カスタムコネクタは、Copilot Studio で自分で作成する Model Context Protocol ツールです。専用のリダイレクト URL が発行され、その URL を Celonis の OAuth クライアントに登録する必要があります。

## どの値をどこにコピーするか

| Celonis からコピーする値 | Copilot Studio (Add a Model Context Protocol server) の貼り付け先 |
|---|---|
| デプロイしたアセットの MCP サーバー URL(メインガイドの手順 2) | **Server URL** |
| OAuth クライアントの **Client ID** | **Client ID** |
| OAuth クライアントの **Client Secret** | **Client secret** |
| チーム URL + `/oauth2/authorize` | **Authorization URL**: `https://<team>.<realm>.celonis.cloud/oauth2/authorize` |
| チーム URL + `/oauth2/token` | **Token URL template**: `https://<team>.<realm>.celonis.cloud/oauth2/token` |
| チーム URL + `/oauth2/token` | **Refresh URL**: `https://<team>.<realm>.celonis.cloud/oauth2/token` |
| OAuth クライアントのスコープ | **Scopes**: `mcp-asset.tools:execute` |

| Copilot Studio からコピーする値 | Celonis の貼り付け先 |
|---|---|
| **Create** を選択した後に表示される **Redirect URL** | OAuth クライアント > **Redirect Uris**(仮の値と置き換え) |

`<team>.<realm>` はチームのホスト名のうち `.celonis.cloud` より前の部分です(例: `<team>.try`、`<team>.eu-1`)。

## 作業の順序

リダイレクト URL は Copilot Studio でツールを作成した後にしか発行されませんが、OAuth クライアントの保存にはリダイレクト URI が必要です。そのため、まず仮の URI でクライアントを作成し、後で置き換えます。

```text
Celonis: MCP アセット + OAuth クライアント(仮のリダイレクト URI)
  -> Copilot Studio: MCP ツールを作成し、Redirect URL をコピー(Next はまだ選択しない)
  -> Celonis: リダイレクト URI を置き換え
  -> Copilot Studio: Next、接続を作成、サインイン
```

## パート 1: Celonis での作業

### 1. MCP サーバーアセットを作成してデプロイする

[メインガイド](./README.ja.md)の手順 0 から 2 に従います。MCP サーバー URL をコピーします。

### 2. OAuth クライアントを作成する

1. **Admin & Settings** > **Applications** を開きます。
2. **Add New Application** > **OAuth Client** を選択します。
3. フォームに入力します。

| フィールド | 値 |
|---|---|
| Name と Description | 識別しやすい名前(例: `Copilot Studio - Celonis MCP (custom)`) |
| Grant Type | **Authorization Code** |
| Redirect URI | 仮の値: `https://global.consent.azure-apim.net/redirect/celonismcpserver`。手順 5 で置き換えます。 |
| Authentication Methods | **Client Secret**(**Client Secret Basic** と **Client Secret Post** を選択) |
| Refresh Token | オン |
| Require PKCE | **オフ**(Copilot Studio では必須) |

4. **Define Scopes** を選択し、`mcp` で検索して **MCP Server Execute**(`mcp-asset.tools:execute`)を選択します。
5. **Create** を選択します。**Client ID** と **Client Secret** をコピーします。シークレットは一度しか表示されません。
6. OAuth クライアントに、パッケージまたは MCP アセットの **Use** 権限を付与します(メインガイドの手順 5)。

![mcp-asset.tools:execute が選択された Celonis の Define Scopes 画面](https://developer.celonis.com/assets/mcp-select-scope.e8ed661004f6ed518a5d519fc343c2e992a471959f69f8b2e6d914d5f67815c8.a8ea4255.png)

*Celonis 参考スクリーンショット: MCP 実行スコープを選択し、**Create** を選択します。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

## パート 2: Copilot Studio での作業

### 3. Model Context Protocol ツールを作成する

1. エージェントを開き、**Tools** > **Add a tool** に移動します。
2. **Create new** の下にある **Model Context Protocol** を選択します。

![Create new の下の Model Context Protocol が枠で囲まれた Copilot Studio の Add tool ダイアログ](https://developer.celonis.com/assets/mcp-add-custom-tool.945f22e540567a6bc0c8127d1d74360964ea65390c36aa347cca5f8c76172110.a8ea4255.png)

*Celonis 参考スクリーンショット: **Create new** の下の **Model Context Protocol**。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

3. **Server name** と **Server description** を入力します。この名前が接続に表示されるため、具体的な名前にします(例: `Celonis MCP - Procurement`)。
4. MCP サーバー URL を **Server URL** に貼り付けます。
5. **Authentication** で **OAuth 2.0** を選択し、Type で **Manual** を選択します。

![サーバー名、説明、サーバー URL、OAuth 2.0、Manual を含む Add a Model Context Protocol server フォーム](https://developer.celonis.com/assets/mcp-tool-details.b6992f1f0364a7473e43140003333bcd6449219a1ad8602897dce31cf99465d3.a8ea4255.png)

*Celonis 参考スクリーンショット: 名前、説明、サーバー URL、**OAuth 2.0**、**Manual**。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

6. 上の表の値を OAuth フィールドに入力します: **Client ID**、**Client secret**、**Authorization URL**、**Token URL template**、**Refresh URL**、**Scopes**。**Redirect URL** は自動生成されるため空のままにします。
7. **Create** を選択します。

![クライアント ID、クライアントシークレット、認可 URL、トークン URL、リフレッシュ URL、スコープ、Create ボタンを含む OAuth フィールド](https://developer.celonis.com/assets/mcp-add-mcp-server.2cab80b19b65da49dd2b11b4ffe62f3062b759f7e73bd36f19aa8a2f916414b8.a8ea4255.png)

*Celonis 参考スクリーンショット: URL はチームのホスト名の後に `/oauth2/authorize` または `/oauth2/token` を付けたものです。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

### 4. リダイレクト URL をコピーする

**Your tool was created successfully!** と表示され、`https://global.consent.azure-apim.net/redirect/` で始まる **Redirect URL** が表示されます。フィールド右側のコピーアイコンでコピーします。

**まだ Next を選択しないでください。** このページは開いたままにします。

![生成された Redirect URL とコピーアイコンが表示されたツール作成完了ページ](https://developer.celonis.com/assets/mcp-server-successful.86d27a6ce9fcc56cbdf8462ed1b0e59b19f44a9772a6e801a0877849656488e5.a8ea4255.png)

*Celonis 参考スクリーンショット: **Redirect URL** をコピーします。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

## パート 3: Celonis に戻る

### 5. リダイレクト URI を置き換える

1. **Admin & Settings** > **Applications** を開きます。
2. 作成した OAuth クライアントで **⋯** > **Edit** を選択します。
3. **Redirect Uris** の仮の値を、手順 4 のリダイレクト URL に置き換えます。
4. **Require PKCE** がオフになっていることを確認します。
5. **Define Scopes** を選択し、**Save** を選択します。

![新しいリダイレクト URI が入力された Edit OAuth Client フォーム](https://developer.celonis.com/assets/mcp-redirect-uris.de54c34514a43e8326e7f5c212ac0c72320cc5959b2ec5823a7f8f645f01c9d6.a8ea4255.png)

*Celonis 参考スクリーンショット: **Redirect Uris** に Copilot Studio のリダイレクト URI を入力します。この画像では **Require PKCE** にチェックが入っていますが、Copilot Studio ではチェックを外してください。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

## パート 4: Copilot Studio に戻る

### 6. 接続を作成する

1. 手順 4 のページで **Next** を選択します。

![Next ボタンが枠で囲まれたツール作成完了ページ](https://developer.celonis.com/assets/mcp-tool-created-next.38b0a58c7786c5c57f334a687468670558bc6dcd40e81dd01f67300f1b70d47f.a8ea4255.png)

*Celonis 参考スクリーンショット: Celonis でリダイレクト URI を保存してから **Next** を選択します。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

2. **Connection** を開き、**Create new connection** を選択します。
3. 開いたウィンドウで Celonis にサインインします。
4. **Add and configure**(または **Add**)を選択し、エージェントが使用するツールをオンにして、エージェントを保存して公開します。

![接続ドロップダウンが表示された Add tool ダイアログ](https://developer.celonis.com/assets/mcp-add-tool-connection.38de54da26d03a500b805c1fd47625ebbc9979558c43765f695c335769ae5569.a8ea4255.png)

*Celonis 参考スクリーンショット: 接続を作成します。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

テストは[メインガイド](./README.ja.md)の手順 9 と同じ方法で行います。

## トラブルシューティング

| 症状 | 確認事項 |
|---|---|
| サインイン時にリダイレクト URI の不一致 | Celonis の OAuth クライアントに仮の URI が残っています。**このツール**用に生成されたリダイレクト URL を貼り付けます(手順 5)。カスタムツールごとに URL は異なります。 |
| リダイレクト後にサインインが失敗する | **Require PKCE** がオンです。オフにします。 |
| `invalid_scope` | **Scopes** は正確に `mcp-asset.tools:execute` にします。 |
| トークン要求が失敗する | 認可 URL、トークン URL、リフレッシュ URL に自分のチームのホスト名を使用し、末尾にスラッシュを付けないでください。 |
| 接続済みだがツールが表示されない、または 403 | OAuth クライアントにパッケージまたは MCP アセットの **Use** 権限が必要です。サインインしたユーザーにもアクセス権が必要です。 |

## 参考資料

- [Celonis: Copilot Studio でのカスタム MCP サーバー](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)
- [Microsoft: 既存の MCP サーバーをエージェントに追加する](https://learn.microsoft.com/ja-jp/microsoft-copilot-studio/mcp-add-existing-server-to-agent)
