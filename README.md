# n8n-nodes-supergreen

This is an n8n community node for [Supergreen](https://supergreen.cc/n8n?utm_source=n8n-node&utm_medium=readme), the managed headless WhatsApp & Telegram automation infrastructure.

Automate conversations, send text & media, manage groups, and receive real-time webhook events across WhatsApp and Telegram directly in your n8n workflows — **without requiring Meta Cloud API verification or template approvals**.

---

## 🚀 Features

### WhatsApp Node (`Supergreen`)
- **Messages**: Send text messages with link previews and quote/reply support, edit messages, delete messages, and show typing indicators.
- **Media**: Send Images, Documents / PDFs, Videos, and Audio:
  - Direct from n8n Binary Data (files downloaded by previous nodes like HTTP Request, Google Drive, Email).
  - From public URLs (auto-downloaded and sent).
  - From Base64 encoded strings.
- **Polls**: Create and send interactive multi-choice polls.
- **Reactions**: React to any message with emojis (or clear reactions).
- **Group Management**:
  - List all groups the account belongs to.
  - Get group details and member lists.
  - Retrieve group invite links or join groups by invite code.
  - Add or remove participants (admin permission required).

### Telegram Node (`Supergreen`)
- Send text messages to any Telegram chat ID or `@username`.
- List joined Telegram groups and channels.
- Join public Telegram groups by username.

### Trigger Node (`Supergreen Trigger`)
- Webhook trigger that automatically registers with your Supergreen account when activated.
- Captures incoming messages, edits, reactions, poll votes, and lifecycle events (`connected`, `disconnected`, `banned`).
- Built-in filter to automatically ignore outgoing messages sent by the bot (`fromMe: true`).

---

## 📦 Installation

### In n8n UI (Community Nodes)
1. Go to **Settings** > **Community Nodes** in your n8n instance.
2. Select **Install a community node**.
3. Enter `n8n-nodes-supergreen` and agree to the risks.
4. Click **Install**.

### For Docker / Self-Hosted n8n
Inside your n8n installation directory or custom Dockerfile:

```bash
npm install n8n-nodes-supergreen
```

---

## 🔑 Credentials Setup

1. Sign in to your [Supergreen Dashboard](https://supergreen.cc/app?utm_source=n8n-node&utm_medium=readme).
2. Connect your WhatsApp number (via QR code or pairing code).
3. Copy your account's **Secret Token**.
4. In n8n, create a new credential under **Supergreen API**:
   - **Account Secret Token**: Paste your secret token.
   - **Default Phone Number**: (Optional) Enter your connected phone number (e.g. `14155552671` or `972501234567`, digits only). If set, you can leave the "Sender Phone Number" field blank in your workflow nodes.
   - **Base URL**: `https://api.supergreen.cc` (leave default unless using a dedicated instance).

---

## 💡 Official n8n Templates & Example Workflows

### Official Published Templates on n8n.io
1. **[Qualify Typeform Leads via WhatsApp Polls with HubSpot, Google Sheets & Slack](https://n8n.io/workflows/23726)** (`workflows/typeform-hubspot-whatsapp-lead-qualification.json`) — Instantly send a WhatsApp qualification poll when a new Typeform lead arrives, update HubSpot contact & deal stages from live votes, log everything to Google Sheets, and alert Slack on hot leads.
2. **[Confirm WooCommerce COD Orders via WhatsApp Polls & Order Updates](https://n8n.io/workflows/23619)** (`workflows/woocommerce-cod-whatsapp-polls.json`) — Hold Cash-on-Delivery orders, send interactive 3-option WhatsApp confirmation polls, auto-update WooCommerce to `processing` or `cancelled` from live votes, escalate address changes to Slack, and follow up on unconfirmed COD orders.
3. **[Send Shopify Order Updates, Tracking Links & Delivery Feedback Polls](https://n8n.io/workflows/23403)** (`workflows/shopify-whatsapp-order-updates-polls.json`) — Send instant WhatsApp order confirmations, carrier tracking links, and cancellation notices from Shopify webhooks, alert Slack on VIP orders, and route 72-hour interactive delivery feedback polls into review requests or support escalations.
4. **[Manage Paid WhatsApp VIP Group Access & Anti-Leak Moderation](https://n8n.io/workflows/23346)** (`workflows/whatsapp-paid-community-access.json`) — Auto-add paying Stripe subscribers to a private WhatsApp group (with invite-link fallback), enforce 48h grace windows, remove churned members, and auto-evict unauthorized leaked-link joiners.
5. **[Send Stripe PDF Invoices & Recover Failed Payments on WhatsApp](https://n8n.io/workflows/23185)** (`workflows/send-whatsapp-document.json`) — Deliver official Stripe PDF receipts over WhatsApp and recover failed renewals using Stripe Billing Portal links + interactive WhatsApp polls with live charge retries.
6. **[WhatsApp Poll Appointment Reminders & Rescheduling](https://n8n.io/workflows/22968)** (`workflows/whatsapp-appointment-reminders-polls.json`) — Send 24-hour interactive WhatsApp confirmation polls synced with Google Calendar and Google Sheets.

### Starter Workflow Patterns

### 1. Inbound WhatsApp AI Responder
- **Import JSON**: [`workflows/whatsapp-ai-auto-responder.json`](workflows/whatsapp-ai-auto-responder.json) (1-click copy or `Import from URL` at [supergreen.cc/n8n](https://supergreen.cc/n8n))
- **Direct Import URL**: `https://supergreen.cc/workflows/whatsapp-ai-auto-responder.json`
```
[Supergreen Trigger] 
       ↓ (Incoming WhatsApp Message)
[AI Agent / LangChain Node] 
       ↓ (Generates Answer)
[Supergreen Node: Send Message]
```
- **Supergreen Trigger**: Set Network to `WhatsApp`, Events to `Message Received`, and check `Only Incoming Messages`.
- **Supergreen Node**: Action `Send Message`, set `toNumber` to `{{ $json.chat.id }}`, and `message` to the AI's generated response.

### 2. Send Invoices / PDFs via WhatsApp
- **Import JSON**: [`workflows/send-whatsapp-document.json`](workflows/send-whatsapp-document.json) (1-click copy or `Import from URL` at [supergreen.cc/n8n](https://supergreen.cc/n8n))
- **Direct Import URL**: `https://supergreen.cc/workflows/send-whatsapp-document.json`
```
[Webhook / CRM Trigger]
       ↓
[Generate PDF / Fetch Invoice Node]
       ↓ (Binary Data: 'data')
[Supergreen Node: Send Media]
```
- **Resource**: `Media`
- **Media Type**: `Document / PDF`
- **Media Source**: `Input Binary Field (Previous Node)` (`data`)
- **Recipient**: Customer's phone number

---

## 🛠️ Development & Building

```bash
# Clone the repository
git clone https://github.com/uriva/n8n-nodes-supergreen.git
cd n8n-nodes-supergreen

# Install dependencies
npm install

# Build TypeScript and copy assets
npm run build

# Link to local n8n for testing
npm link
cd ~/.n8n/custom
npm link n8n-nodes-supergreen
```

---

## 📄 License

[MIT](LICENSE)
