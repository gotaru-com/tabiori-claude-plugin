# tabiori — Claude Plugin

AI との会話から、[tabiori](https://tabiori.com/) の「旅のしおり」を作成・編集できる Claude プラグインです。

tabiori saves travel planning as shareable trip plans ("travel itinerary booklets"). With this plugin, Claude connects to the tabiori remote MCP server so you can create a trip plan and update itineraries, schedule items, checklists, notes, scraps, and sharing links through conversation. Changes are saved to your tabiori account.

## インストール / Installation

This repository is the public plugin root for Claude Code plugin review.
When submitting it to the Claude plugin form, use:

- Plugin link: `https://github.com/gotaru-com/tabiori-claude-plugin`
- Repository path: leave blank
- Plugin homepage: `https://mcp.tabiori.com/editor/docs`

After the plugin is approved for the community marketplace, users can install it with:

```bash
/plugin marketplace add anthropics/claude-plugins-community
/plugin install tabiori@claude-community
```

初回利用時に tabiori アカウントへの OAuth 接続(同意画面)が求められます。
On first use you will be asked to connect your tabiori account via OAuth (authorization code flow with PKCE).

## できること / What you can do

- しおり(旅行プラン)の作成・更新・削除 / Create, update, and delete trip plans
- 旅程・予定の追加・編集 / Add and edit schedule items
- 持ち物チェックリストの管理 / Manage packing checklists
- ノート・スクラップ・画像の追加 / Add notes, scraps, and images
- 旅のチャットの読み書き / Read and send trip chat messages
- 共有リンクの作成 / Create sharing links
- ホテル候補の検索と旅程への追加 / Search hotel candidates and add one to the schedule

### 使用例 / Example prompts

- 「tabioriで、1泊2日の京都旅行のしおりを作成して」
- 「このしおりの持ち物に『充電器』『雨具』『予約確認書』を追加して」
- 「このしおりの2日目の午前に伏見稲荷を追加して、更新後の旅程を表示して」

## MCP サーバー / MCP server

- Endpoint: `https://mcp.tabiori.com/editor` (Streamable HTTP)
- Authentication: OAuth 2.1 authorization code flow + PKCE (S256)
- Scopes:
  - `editor:read` — read trip plans the user participates in
  - `editor:write` — create, update, and delete trip plan contents when requested
- Documentation: https://mcp.tabiori.com/editor/docs

このプラグインは MCP サーバーへの接続設定のみを含みます。予約・決済は行いません(ホテル候補の外部リンクからの予約はユーザー自身が MCP 外で行います)。
This plugin only contains the connection configuration for the tabiori remote MCP server. It does not book or process payments.

## サポート / Support

- Website: https://tabiori.com/
- Support: info@tabiori.com
- Privacy Policy: https://tabiori.com/privacypolicy/
- Terms of Service: https://tabiori.com/termofservice/

---

© Gotaru Co., Ltd. (株式会社ゴタール)
