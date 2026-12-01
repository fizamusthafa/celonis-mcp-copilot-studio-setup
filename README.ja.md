# Celonis MCP サーバーを Copilot Studio に接続する

[English](./README.md) | 日本語

このガイドでは、Celonis で MCP サーバーを作成し、事前構築済みの **Celonis MCP Server** コネクタを使って Copilot Studio のエージェントに接続する手順を説明します。

代わりにカスタムコネクタが必要な場合(接続ごとに名前を付けたい場合など)は、[カスタムコネクタ](./CUSTOM-CONNECTOR.ja.md)を参照してください。

画面の項目名はスクリーンショットと一致するよう英語表記のままにしています。「Celonis 参考スクリーンショット」と記載された画像は Celonis のドキュメントから引用しています。

## 事前準備

- 対象の Celonis チームとパッケージへのアクセス権、および OAuth クライアントを作成する権限が必要です。パッケージへのアクセスは管理者による付与が必要な場合があります。
- 編集可能な Copilot Studio のエージェントが必要です。**Celonis MCP Server** はプレミアムかつプレビューのコネクタです。
- MCP ツールで使用するデータとナレッジモデルなどのアセットを Celonis 側で準備しておいてください。アップロードしたデータが自動的にすべての MCP サーバーから使えるようになるわけではありません。

以下のプレースホルダーを自分のチームの値に置き換えてください。

| 項目 | 形式 |
|---|---|
| Celonis チーム URL | `https://<team>.<realm>.celonis.cloud` |
| コネクタの Team and Realm | `<team>.<realm>` |
| MCP サーバー URL | `https://<team>.<realm>.celonis.cloud/studio-copilot/api/v1/mcp-servers/mcp/<mcp-server-id>` |

## 認証の仕組み

コネクタは OAuth 2.0 の **Authorization Code**(認可コード)グラントを使用します。

1. Celonis で OAuth クライアントを登録します(手順 4)。クライアント ID とシークレットは Copilot Studio を Celonis に対して識別するためのもので、それだけではデータにアクセスできません。
2. 接続を作成すると(手順 8)、Copilot Studio が Celonis のサインイン画面を開きます。Celonis ユーザーがサインインし、`mcp-asset.tools:execute` スコープを承認します。
3. Celonis は認可コードを付けて `https://global.consent.azure-apim.net/redirect/celonismcpserver` にリダイレクトします。コネクタはクライアント ID とシークレットを使って、そのコードをアクセストークンとリフレッシュトークンに交換します。
4. MCP の呼び出しはすべてその Celonis ユーザーとして実行されます。エージェントが参照できるのは、そのユーザーが閲覧できるデータのうち、OAuth クライアントに **Use** 権限が付与されたパッケージ内のもの(手順 5)に限られます。
5. リフレッシュトークンにより、有効期限切れや取り消しまでは再サインインなしで接続を使い続けられます。

Copilot Studio では、ツールの接続に作成者の資格情報(共有の Celonis サインイン 1 つ)またはエンドユーザーの資格情報(各ユーザーが初回利用時に Celonis にサインイン)のどちらを使うかを選べます。ツールを追加した後、ツールの設定で選択してください。

## パート 1: Celonis での作業

### 0. ナレッジモデルを作成する(ドロップダウンに None と表示される場合)

MCP アセットを作成するとき、**Knowledge model** ドロップダウンには **同じパッケージ内** のナレッジモデルだけが表示されます。**None** と表示される場合は、そのパッケージにナレッジモデルがまだありません。先に次の手順で作成してください。

1. **データプール。** **Data Integration** でデータプールを開くか作成し、ファイルをアップロードします(**Data Jobs** または **File upload**)。続行する前に、テーブルがプールに読み込まれている必要があります。
2. **データモデル。** データプールで **Data models** > **New data model** を選択し、テーブルを追加してテーブル間の外部キーを定義します。プロセスマイニングにはアクティビティテーブルが必要ですが、MCP ではアクティビティテーブルのないアップロードデータでも使えます。**Load** を選択し、読み込みが完了するまで待ちます。
3. **パッケージ変数。** **Studio** で MCP アセットを置くパッケージを開きます。**Settings** > **Variables** で **Data model** 型の変数を追加し、手順 2 のデータモデルを指定します。
4. **ナレッジモデル。** 同じパッケージで **New asset** > **Knowledge model** を選択します。タイプは **Base** を選び、手順 3 のデータモデル変数を指定します。テーブルごとに 1 つのレコードが作成され、列が属性になります。
5. 必要に応じて KPI や計算属性(PQL)を追加し、すべての属性に 1 行の説明を付けます。MCP サーバーはこの説明をエージェントに渡し、エージェントは説明をもとに適切なフィールドを選びます。
6. パッケージを公開します。これで手順 1 のドロップダウンにナレッジモデルが表示されます。

ナレッジモデルが別のパッケージにある場合は、そのパッケージで MCP アセットを作成するか、このパッケージで新しいナレッジモデルを作成してください。別のパッケージのナレッジモデルは選択できません。

### 1. MCP サーバーアセットを作成する

1. Celonis チームにサインインし、左側のナビゲーションで **Studio** を選択します。
2. 公開したいデータを含むスペースとパッケージを開きます。
3. パッケージの左ペインで、画面に応じて **Create** または **New asset** を選択します。
4. **Agent Tools (MCP)** または **MCP Server** を選択します。アセットに名前を付け、求められたら適切なナレッジモデルを選択します。
5. アセットエディターで **Add Tools** を選択し、エージェントに必要なツールを選びます。

データ系のツール(`get_knowledge_model`、`search_data`、`load_data` など)はナレッジモデルを通じてデータを読み取ります。そのため、エージェントにデータについて回答させる場合はナレッジモデルが必要です。プロセスマイニングは必須ではなく、アップロードしたテーブルでも次の流れで構成すれば使えます。

```text
データプール(アップロードしたファイル) -> データモデル -> ナレッジモデル -> Agent Tools (MCP) アセット
```

ナレッジモデルで、エージェントが参照できるレコード、属性、KPI を定義します。Action Flow などアクションを実行するだけのツールはナレッジモデルを読み取りません。

![New asset 領域、MCP server URL、Add Tools、Deploy が表示された Celonis パッケージエディター](https://developer.celonis.com/assets/mcp-create-celonis-mcp.9843e1a83f12bc8a8e04d5051e7a0376176244ede6c85618d5fabe48630b1a04.a8ea4255.png)

*Celonis 参考スクリーンショット: **New asset** は左側、**Add Tools** は右下にあります。名前と URL は Celonis のサンプルです。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

### 2. アセットをデプロイし、MCP サーバー URL をコピーする

1. 求められたらパッケージバージョンを作成し、**Deploy** を選択します。
2. MCP アセットを開き直します。上部にある **MCP server URL** または **Published Server URL** を確認します。
3. **Copy URL** または **Copy to clipboard** を選択します。この値はパート 2 の接続で使います。

![公開済みサーバー URL とコピーボタンが表示された Celonis MCP サーバーエディター](https://developer.celonis.com/assets/mcp-server.110097acebd794f238e61d27704121b42a20e7fb0bb28ea05c9dd88f642ff690.a6bd5218.png)

*Celonis 参考スクリーンショット: アセット内に表示される URL をコピーします。画像内の URL は Celonis のサンプルです。* [出典](https://developer.celonis.com/mcp-server-asset/getting-started)

MCP サーバー URL の形式は次のとおりです。

```text
https://<team>.<realm>.celonis.cloud/studio-copilot/api/v1/mcp-servers/mcp/<mcp-server-id>
```

アセット編集画面のブラウザーのアドレスやデータプールのアドレスは別の URL です。Copilot Studio にはこれらではなく **MCP server URL** を入力してください。

![Celonis のデプロイダイアログ](./images/deployment-dialog.png)

*デプロイダイアログ。変更のたびに再デプロイしてください。下書きの変更は反映されません。*

### 3. 必要に応じてユーザーを招待する

接続を承認するユーザーがすでに Celonis アカウントを持ち、パッケージとデータにアクセスできる場合は、この手順は不要です。

1. Celonis の左側ナビゲーションで **Admin & Settings** アイコンを選択します。
2. **Users** を選択し、**Invite new users** を選択します。
3. メールアドレスを入力し、**Member** または **Admin** を選択します。
4. 招待を送信します。

### 4. OAuth アプリケーションを作成する

1. Celonis で **Admin & Settings** を開きます。
2. 左側のメニューで **Applications** を選択します。
3. 右上の **Add New Application** を選択し、**OAuth Client** を選択します。

![Applications と OAuth Client が強調表示された Celonis の Applications ページ](https://developer.celonis.com/assets/applications-screen.3d9314966d9c198bce824871023cec25b160e74f146596b622b8eae1bcaa04bf.1df0a4ac.png)

*Celonis 参考スクリーンショット: 左側のメニューでは **Users** の下に **Applications** があります。右上のボタンを展開すると **OAuth Client** が表示されます。* [出典](https://developer.celonis.com/celonis-apis/connecting-to-celonis-platform)

4. OAuth クライアントフォームの 1 ページ目を入力します。

| フィールド | 事前構築済み Celonis コネクタ用の値 |
|---|---|
| Name and description | わかりやすい名前と説明(例: `Copilot Studio - Celonis MCP`) |
| Grant Type | **Authorization Code** |
| Redirect URI | `https://global.consent.azure-apim.net/redirect/celonismcpserver` |
| Authentication Methods | **Client Secret** |
| Client Secret Basic | 選択 |
| Client Secret Post | 選択 |
| Refresh Token | オン |
| Require PKCE | **オフ**(Copilot Studio では必須) |

上記のリダイレクト URI は **事前構築済み** コネクタ用の固定コールバックです。独自のコネクタを作成する場合は、そのコネクタが提示するコールバックを使用してください。

![Authorization Code、リダイレクト URI、クライアントシークレット方式、リフレッシュトークン、Define Scopes が表示された Celonis OAuth クライアント設定](https://developer.celonis.com/assets/mcp-new-configuration.cf5fc9ac9248ff786d7689d2601cade95864c3c689a48321dbca43b4b7604a5a.a6bd5218.png)

*Celonis 参考スクリーンショット: 各フィールドを入力し、両方のクライアントシークレット方式と **Refresh Token** を選択してから **Define Scopes** を選びます。この画像には PKCE の設定は表示されていません。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

5. **Define Scopes** を選択します。
6. `mcp` で検索し、**mcp** グループを展開して **MCP Server Execute**(`mcp-asset.tools:execute`)を選択します。MCP サーバーに必要なスコープはこれだけです。
7. **Create** を選択します。認証情報の画面から **Client ID** と **Client Secret** をコピーします。シークレットは一度しか表示されません。

![mcp-asset.tools:execute が選択された Celonis の Define Scopes 画面](https://developer.celonis.com/assets/mcp-select-scope.e8ed661004f6ed518a5d519fc343c2e992a471959f69f8b2e6d914d5f67815c8.a8ea4255.png)

*Celonis 参考スクリーンショット: MCP 実行スコープを 1 つ選択し、**Create** を選びます。画像はカスタムコネクタの記事からの引用ですが、事前構築済みコネクタでも同じスコープです。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/custom-mcp-server)

### 5. パッケージとアセットへのアクセスを付与する

1. **Studio** に戻り、MCP アセットを含むパッケージを開きます。
2. パッケージのヘッダーで **Permissions** を選択します。画面によってはアセットの権限設定から開きます。
3. 作成した OAuth クライアントを探し、パッケージまたは MCP アセットに **Use** 権限を付与します。

権限は委任型です。接続からアクセスできるのは、サインインした Celonis ユーザーがアクセスできるワークスペースと同じ範囲です。いずれの場合も Celonis ユーザーでのサインインが必要です。

## パート 2: Copilot Studio での作業

### 6. プレビューポータルでエージェントを開く

1. [Copilot Studio プレビュー](https://copilotstudio.preview.microsoft.com/)を開きます。標準の Celonis MCP コネクタはプレビューポータルでのみ表示されます。
2. 環境を選択します。
3. エージェントを開きます。
4. 新しいエージェントエクスペリエンスでは、**Build** を選択し、コンポーネントパネルの **Tools** を選択します。標準エクスペリエンスでは、エージェントの **Tools** タブを開き、**Add a tool** を選択します。

![Build タブが枠で囲まれた Copilot Studio のエージェントナビゲーション](./images/copilot-build-tab.png)

*「**Build**」タブを選択します。*

新しいエージェントエクスペリエンス(Microsoft Copilot ハーネス)では、コンポーネントパネルは **Build** ページの右側にあります。**Tools** の行または右端の **+** をクリックして **Add a tool** を開きます。

![Tools 行が枠で囲まれた新しいエージェントエクスペリエンスのコンポーネントパネル](./images/new-harness-tools.png)

*新しいエージェントエクスペリエンス: **Tools** の行(または右端の **+**)をクリックします。*

### 7. 事前構築済みの Celonis MCP ツールを選択する

1. ツールピッカーが開いていない場合は、**Tools** で **Add a tool** を選択します。
2. 検索ボックスをクリックし、`Celonis` と入力します。
3. 検索結果から、Celonis が公開している **Celonis MCP Server** を選択します。**Celonis Information Retrieval** や、**Celonis** コネクタグループの下に表示されるトリガーアクションは選択しないでください。**Create new** の Model Context Protocol オプションや検索ボックス横の **+ Add** ボタンも使用しないでください。これらは事前構築済みコネクタではなく、カスタムツールを作成します。カスタムの手順は[カスタムコネクタ](./CUSTOM-CONNECTOR.ja.md)を参照してください。
4. サーバーの詳細ページで **Add** を選択します。標準エクスペリエンスでは、接続の設定を開き、求められたら **Create new connection** を選択します。

![検索ボックスに Celonis と入力され、Celonis MCP Server の結果が枠で囲まれた新しいエージェントエクスペリエンスの Add a tool ダイアログ](./images/new-harness-search-celonis.png)

*新しいエージェントエクスペリエンス: (1) 検索ボックスに `Celonis` と入力し、(2) **Celonis MCP Server** の結果をクリックします。上部のぼかした結果は無視してください。*

![Add ボタンが枠で囲まれた新しいエージェントエクスペリエンスの Celonis MCP Server 詳細ページ](./images/new-harness-celonis-add.png)

*新しいエージェントエクスペリエンス: 詳細ページで **Add** を選択すると、手順 8 の接続フォームが開きます。*

![右列に Celonis MCP Server タイルがある標準 Copilot Studio の Add tool ダイアログ](https://developer.celonis.com/assets/mcp-add-tool.bf9cac31d260c1678a94a0d9b7e800f0ead3c09a600a084d43f5da3bf7fd6c0b.a6bd5218.png)

*標準エクスペリエンスの Celonis 参考スクリーンショット: 右列の **Celonis MCP Server** タイルを選択します。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

### 8. 接続を作成してサインインする

パート 1 で取得した値を入力します。

| 接続フィールド | 入力する値 |
|---|---|
| **Celonis MCP Server URL** | 手順 2 でデプロイ済み MCP アセットからコピーした URL |
| **Team and Realm** | チームのホスト名のうち `.celonis.cloud` より前の部分 |
| **Client ID** | 手順 4 の OAuth クライアント ID |
| **Client Secret** | 手順 4 の対応する OAuth クライアントシークレット |

チーム URL が `https://<team>.try.celonis.cloud` の場合、**Team and Realm** は `<team>.try` です。`.try` や `.eu-1` などのレルムを含め、`https://` と `.celonis.cloud` は除きます。自分のチーム URL に表示されているレルムを使用してください。

![4 つの必須フィールドと Create ボタンが枠で囲まれた新しいエージェントエクスペリエンスの接続フォーム](./images/new-harness-connection.png)

*新しいエージェントエクスペリエンス: (1) 4 つのフィールドを入力し、(2) **Create** を選択します。*

![MCP server URL、Team and Realm、Client ID、Client Secret のフィールドがある接続フォーム](https://developer.celonis.com/assets/mcp-connect-to-mcp-server.cd8d84cf16ea7b054af1427009579f23731767facb1a7ef5c40fe0a11ce6594f.a6bd5218.png)

*標準エクスペリエンスの Celonis 参考スクリーンショット。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

1. **Create** を選択し、OAuth ウィンドウが開いたら Celonis にサインインします。
2. エージェントエクスペリエンスに応じて **Add and configure** または **Add** を選択します。
3. エージェントに使わせるツールをオンにし、エージェントを保存して公開します。
4. 初回利用時に承認を求められた場合は、エージェントの **Open connection manager** リンクから **Connect** を選択し、Celonis のサインインを完了します。

![接続済みの MCP サーバーとそのツールが表示された Copilot Studio のサーバー詳細](https://developer.celonis.com/assets/mcp-view-tools.f6d58886e7b5d3d041676e1c85b4ac9c1abf3be18c9baaa382db9030b5a27278.a6bd5218.png)

*Celonis 参考スクリーンショット: 接続済みのサーバーとそのツール。* [出典](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)

### 9. 接続を確認する

エージェントの **Preview** またはテストペインで、設定したデータが必要な読み取り専用の質問をします。例: 「Celonis を使って、サプライヤーの納期遵守率を表示して」。アクティビティトレースで Celonis ツールが呼び出されたことを確認します。

## トラブルシューティング

| 症状 | 確認事項 |
|---|---|
| **Celonis MCP Server** が表示されない | プレビューポータルと環境、コネクタの提供状況、プレミアムライセンス、Power Platform のデータポリシー |
| リダイレクト URI の不一致 | 事前構築済みコネクタは `https://global.consent.azure-apim.net/redirect/celonismcpserver` を正確に使用します。カスタムコネクタではコールバックが異なる場合があります。 |
| サインインまたは承認に失敗する | クライアント ID とシークレット、Authorization Code グラント、リフレッシュトークンと PKCE の設定、`mcp-asset.tools:execute` スコープ |
| サインインできるがアクセスが拒否される | 承認したユーザーの Celonis アクセス権と、パッケージまたはアセットに対する OAuth クライアントの **Use** 権限 |
| ツールが表示されない、またはデータが古い | MCP サーバー URL、有効化したツール、設定したデータとナレッジモデル、デプロイ先のバージョン。下書きの変更はデプロイされていない場合があります。 |

## 参考資料

- [Celonis: MCP サーバーの概要(英語)](https://developer.celonis.com/mcp-server-asset/getting-started)
- [Celonis: Copilot Studio 向け事前構築済みコネクタ(英語)](https://developer.celonis.com/mcp-server-asset/integrations/msft-connector)
- [Microsoft: Celonis MCP Server コネクタ](https://learn.microsoft.com/ja-jp/connectors/celonismcpserver/)
- [Microsoft: 新しいエージェントエクスペリエンスでツールを追加する](https://learn.microsoft.com/ja-jp/microsoft-copilot-studio/agents-experience/add-tools-custom-agent)
