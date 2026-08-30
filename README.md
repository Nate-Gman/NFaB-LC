# NFAB — Never Forget A Birthday

A prepaid celebration scheduling and dropshipping business system. Customers pay once in advance; the company holds the money in a reserve, then spends it to order and deliver gifts on the scheduled date — years or decades later if needed. The customer portal (B.py) also offers a trust fund — a basic income funding program where a community pool is distributed at no profit to selected recipients.

## Quick Start

```bash
# Start the business server (A.py)
python A.py

# Start the customer portal (B.py) — in another terminal
python B.py
```

A.py runs on `http://127.0.0.1:8420` by default and opens a Cloudflare tunnel for public access. B.py auto-discovers the server via `nfab_config.json` (written by A.py on every startup), LAN broadcast, and a global relay gist — no manual URL entry needed.

## Two Programs

| Program | Role |
|---------|------|
| **A.py** | Business server — database, payments, scheduling, fulfillment, banking, admin dashboard, trust fund drawings & payouts |
| **B.py** | Customer portal — scheduling, payment, receipts, tracking, trust fund purchases, payee lookup, payout claims, unclaimed payout tracking |

## What B.py Offers Customers

B.py is the customer-facing app. It runs on any machine — same network as A.py or across the world — and auto-connects to the business server. Everything below is available through B.py's tabbed interface.

### Tabs & Features

#### My People
- **Add/Enroll a person**: Enter the recipient's name, birthday or event date, delivery month/day, birth year, and contact info (email, SMS, WhatsApp). Choose from 6 plans (FREE through Legacy Forever). Select from 278 holidays and occasions. Add memories/notes, a custom item description, or a product link.
- **Free version checkbox**: Checked by default — no purchase necessary to send a free digital card for any occasion. Uncheck to browse paid plans.
- **Send as a digital card**: Optional checkbox to deliver a digital card/notification to the recipient via email, SMS, or WhatsApp. Physical plans ship regardless.
- **Guest checkout**: No email required to enroll and send — a placeholder guest identifier is used instead.
- **Update Address**: Change a recipient's shipping address using the receipt email and receipt call/lookup number. Only the address changes; no other data can be modified.
- **Plan statuses**: Active, awaiting payment, cancelled, or completed. Red background means the reserve is too low for the next gift (the business handles this automatically).
- **Plans are final**: All plans are scheduled prior to purchase and cannot be changed after.

#### What's Coming
- **Countdown**: How long until each scheduled send happens.
- **Status**: "all set" = active and paid; "payment not finished" = still needs checkout.

#### My Calendar
- **Calendar view**: All scheduled sends over the next 5 years, plotted by date. Click a day to see what's going out.
- **Event color**: Color-coded by plan type (digital card, physical card, physical + gift).

#### My Orders
- **Order tracking**: View orders the business placed with vendors on your behalf. Shows vendor, tracking number, and status (dispatched, delivered, failed).
- **Automatic order creation**: Orders are created automatically when the scheduler processes your scheduled sends — you don't place them yourself.

#### Gift Tracking
- **Live shipping status**: Pulled from the vendor in real time. Shows carrier, estimated delivery, and tracking number.
- **Refresh**: Click to see the latest shipping updates.

#### Receipt Status
- **Public status lookup**: Anyone with a receipt number can check live schedule/order status — no sign-in required, works across devices.
- **Your receipts**: A list of every receipt this app has shown you (free, paid, or renewal), saved in the B.py program folder. Double-click one to check its live status.
- **Auto-download**: When payment is verified and the schedule is activated, the receipt automatically downloads to your Downloads folder and is emailed to you.
- **Verify receipt**: Check the receipt's match key against the server to confirm authenticity.

#### My Trust Fund Chance
- **Basic income funding**: A community pool funded by ticket purchases. The entire pool is distributed to selected winners as monthly basic income payments. The business takes no profit.
- **Thirteen tiers**: The Scrapper ($0.01/ticket), NickelBack ($0.05/ticket), The Dime ($0.10/ticket), The Kennedy ($0.50/ticket), The Dollar ($1/ticket), The Declaration ($2/ticket), Quarter Rush ($0.25/ticket), Blue Diamond ($4/ticket), Green Giant ($10/ticket), The Twenty ($20/ticket), The Hundred ($100/ticket), The Benjamin ($100/ticket), The Grant ($100/ticket). Each tier has a 1,000,000 ticket cap per drawing. When the cap is reached, a drawing fires automatically and winners are selected using cryptographically secure random selection.
- **Funding cards**: Each tier is displayed as a slot-machine-style card with the fund name, entry price, prize pool, reel count, live ticket counts, exact odds, payout details, a progress bar, and a "Donate to this fund" button. Cards arrange responsively in 4/3/2/1 columns depending on window width.
- **Live ticket counts**: The marquee and funding cards show current tickets sold toward the 1,000,000 cap, pulled live from A.py.
- **Donate to this fund**: Each funding card has its own purchase button with a quantity picker and exact chance/payout math.
- **Receipt number & match key**: Every purchase generates a unique receipt number and cryptographic match key. You MUST save these — they are required to claim any payout.
- **View Trust Fund Payees**: A searchable list of all persons selected to receive payouts. Emails are masked for privacy. Use it to check if you were selected.
- **Claim Your Payout**: Enter your receipt number, match key, and direct deposit info (bank name, routing number, account last 4, holder name). A.py verifies your identity and stores your deposit info for payout delivery.
- **Save your receipt**: Receipts are auto-downloaded at purchase. If you lose your receipt number and match key, you cannot claim your payout — A.py does not store receipts indefinitely.

#### Unclaimed Payouts
- **Unclaimed payout tracking**: Shows all trust fund winners who have NOT yet claimed their payouts. These persons were selected in a drawing but have not submitted their receipt number, match key, and direct deposit info — so their payouts are unpaid and on hold.
- **Search**: Filter the unclaimed list by fund code, ticket number, masked email, or drawing number to find yourself.
- **Stats bar**: Shows the count of unclaimed payouts and the total unpaid amount waiting to be claimed.
- **Claim Your Payout**: Direct link to the claim dialog where winners enter their receipt number, match key, and direct deposit info.
- **Important notice**: Unclaimed payouts are NOT paid. Payouts cannot be processed until the winner claims them using their receipt number and match key.

#### Support
- **Support contact**: How to reach the business. Include your order ID or receipt reference for faster help.
- **Common issues**: Payment didn't go through, gift hasn't arrived, verification failed.

#### Privacy & Consent
- **Consent**: Your agreement to let the business process your data (GDPR Article 7).
- **Data export**: Download all your data in JSON format (GDPR Article 20 — portability).
- **Right to deletion**: Request removal of your personal data (GDPR Article 17). Financial records are kept for 7 years per tax law, but personal identifiers are redacted.

#### Info / Definitions
- **Full dictionary**: Every term and value you see across the app, defined in one place. Organized by tab — find any term here.

#### Live Status
- **Green/red status dots**: Shown next to every search button and business setting. Green = that capability is configured and live; red = it's off or not set up.
- **Server connection**: Green/red light showing whether B.py is connected to A.py. Always seeking, even while connected — switches to new tunnel addresses automatically.
- **Business bank balance**: Real-time balance via Plaid, showing the business has funds to fulfill orders.
- **Transaction readiness**: Whether the business has configured everything needed for live payments.

### Auto-Connection (How B.py Finds A.py)

B.py uses a 4-tier seeking chain to find A.py automatically — no manual URL entry needed:

1. **Direct ping** (every 1 second): Pings the current server URL's `/api/status` endpoint.
2. **Shared config re-read** (every 1 second when down): Re-reads `nfab_config.json` for A.py's current tunnel URL and LAN address.
3. **LAN broadcast** (every 2 seconds when down): UDP broadcast to discover A.py on the same network.
4. **Global relay gist** (every 10 seconds when down, 60 seconds when up): Reads A.py's published address from a public GitHub Gist — works from any network worldwide.

B.py never stops looking for the business's public address, even while already connected. If A.py restarts with a new Cloudflare tunnel URL, B.py picks it up automatically.

## Plan Catalog

All plans schedule ALL sends at purchase time. Prices are live from A.py.

| Plan | Price | Term | Sends | What it covers |
|---|---|---|---|---|
| Party Starter (FREE) | $0 | 1 year | 1 | AI e-card, email/SMS/WhatsApp |
| Digital Magic | $0.99 | 1 year | 1 | Personalized AI card with video/song |
| Surprise Card | $29 | 3 years | 3 | Physical card, printed & mailed |
| Gift Boss | $79 | 3 years | 3 | Card + real gift (candy → jewelry) |
| Legend Mode | $129 | 3 years | 3 | Gift Boss + AI video message each year |
| Legacy Forever | $179 | 25 years | 25 | Surprise Card for 25 years |

**Plans are final** — scheduled prior to purchase, cannot be changed after.

## Trust Fund Tiers

| Name | Ticket price | Winners per drawing | Monthly payout | Payout months | Total per winner | Prize pool |
|---|---:|---:|---:|---:|---:|---:|
| **THE SCRAPPER** | $0.01 | 40 | $125.00 | 2 | $250 | $10,000 |
| **NICKELBACK** | $0.05 | 25 | $500.00 | 4 | $2,000 | $50,000 |
| **THE DIME** | $0.10 | 100 | $500.00 | 2 | $1,000 | $100,000 |
| **THE KENNEDY** | $0.50 | 500 | $500.00 | 2 | $1,000 | $500,000 |
| **THE DOLLAR** | $1.00 | 500 | $500.00 | 4 | $2,000 | $1,000,000 |
| **THE DECLARATION** | $2.00 | 5 | $33,333.33 | 12 | $400,000 | $2,000,000 |
| **QUARTER RUSH** | $0.25 | 5 | $8,333.33 | 6 | $50,000 | $250,000 |
| **BLUE DIAMOND** | $4.00 | 80 | $8,333.33 | 6 | $50,000 | $4,000,000 |
| **GREEN GIANT** | $10.00 | 25 | $33,333.33 | 12 | $400,000 | $10,000,000 |
| **THE TWENTY** | $20.00 | 1,000 | $3,333.33 | 6 | $20,000 | $20,000,000 |
| **THE HUNDRED** | $100.00 | 10,000 | $3,333.33 | 3 | $10,000 | $100,000,000 |
| **THE BENJAMIN** | $100.00 | 5,000 | $1,666.67 | 12 | $20,000 | $100,000,000 |
| **THE GRANT** | $100.00 | 1,000 | $4,166.67 | 24 | $100,000 | $100,000,000 |

Each tier runs one ongoing drawing. When 1,000,000 tickets are sold, the drawing fires automatically and a new drawing starts. Winners receive monthly payouts over the term shown — not a lump sum. This is basic income funding: pool distribution at no profit.

## Payment Processing

- **Stripe** for card payments (hosted checkout — card never touches NFAB)
- **Plaid** for bank balance and ACH transfers
- **Free plan** requires no payment

Payment success is server-verified: a browser redirect alone is not sufficient. The schedule is not active until both payment confirmation AND schedule activation succeed.

## Key Behaviors

- **Multi-year scheduling**: All sends for a plan's full term are scheduled at purchase. A 25-year plan creates 25 scheduled sends.
- **Receipt preview**: Customers see a full receipt before paying, with all scheduled send dates listed.
- **Auto-download receipt**: After payment is verified, the receipt downloads to the customer's device and is emailed to them.
- **Per-transaction sign-in**: One-time email code per transaction — no persistent login, no saved credentials.
- **Pricecheck**: A.py calculates a minimum payment (break-even floor) while accepting more. Customers can pay above the suggested price.
- **278 holidays/occasions**: Searchable holiday selection with descriptions.
- **Live pricing**: Plan prices in B.py come from A.py's `/api/catalog` — changes in A.py's Pricing tab appear in B.py on the next refresh.
- **Local cache**: After a successful server refresh, B.py saves a copy of your people, orders, calendar, receipts, and trust-fund tickets in the program folder so you can see them immediately on reopen.
- **Celebration theme**: B.py uses a balanced multi-color celebration theme with animated confetti, streamers, sparkles, and balloons.
- **Reattempt guarantee**: If a vendor order doesn't go through, the system automatically retries until the vendor confirms.
- **Replace-don't-refund**: If a gift is lost or damaged, the business sends a replacement rather than refunding.

## Testing

```bash
python -m py_compile A.py    # compile check
python -m py_compile B.py    # compile check
```

## Configuration

A.py's Settings tab configures: Stripe keys, Plaid keys, SMTP, business name, public URL, currency, bank account info, pricing, trust fund tiers, global relay gist, and more. Non-secret values are written to `nfab_config.json` for B.py to consume.

Environment variables (see `OVERVIEW.md` for the full list):

| Variable | Default | Purpose |
|----------|---------|---------|
| `NFAB_LIVE_MODE` | `1` | Set to `0` for sandbox |
| `NFAB_PUBLIC_BASE_URL` | auto | Public URL for checkout redirects |
| `NFAB_WEB_HOST` / `NFAB_WEB_PORT` | `127.0.0.1` / `8420` | Server bind address |
| `STRIPE_SECRET_KEY` | empty | Stripe secret (stays on A.py) |
| `PLAID_CLIENT_ID` | empty | Plaid client ID |
| `NFAB_GLOBAL_RELAY_GIST_ID` | empty | GitHub Gist ID for cross-network discovery |
| `NFAB_GLOBAL_RELAY_GITHUB_TOKEN` | empty | GitHub token for publishing the gist |

## Documentation

- **OVERVIEW.md** — Complete technical overview (architecture, API, database, scheduler)
- **ABOUT.md** — Customer-facing explanation of how the service works
- **updates.md** — Implementation history and current state
- **LEGAL_CHECKLIST.md** — Legal/compliance checklist
- **informational.md** — Original business concept

## Legal Note

This software does not make you compliant with money-transmission, escrow, or consumer-protection law. Consult counsel before taking real customer payments at scale.
