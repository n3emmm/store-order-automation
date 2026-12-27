# Store order intake and notifications

A missing quantity can send a bad order to the sales sheet. This n8n example checks incoming fields, routes VIP and regular orders and prepares Telegram notifications.

![n8n order validation, spreadsheet logging and Telegram notification paths](workflow-screenshot.png)

## Quick start

Import [the inactive workflow](Store%20Order%20Automation.json) in a disposable n8n profile. Set a fresh path and Header Auth with the header X-Order-Key. Select test credentials and sheet tabs for every branch. Use the test listener with a synthetic order. [Setup](#setup)

## Verification scope

Imported into an isolated n8n 2.20.0 profile and exported again with the same node names and connections. The workflow stayed inactive. Checked the graph and inactive state. No live webhook, spreadsheet or Telegram delivery was tested in this review.

## What it does

- Receives an order through a webhook.
- Rejects incomplete orders and alerts the owner.
- Classifies each order as VIP or regular and sends the owner a matching Telegram notification.
- Saves every valid order to Google Sheets, with a normalized product name, order type, and timestamp.
- Sends the customer a confirmation message after the order is saved. VIP customers get a different message.
- Alerts the owner with the full order details if saving fails, so no order gets lost.
- Sends a daily report built from the orders sheet and the prices sheet.

## How it works

**Order flow**

1. `Order Webhook` receives a POST request with the order data.
2. `Check Data Complete` verifies that all required fields exist. Incomplete orders go to `Alert Incomplete Order`.
3. `Classify order` sorts valid orders into VIP and regular.
4. `Notify VIP Order` or `Notify Regular Order` messages the owner on Telegram.
5. `Set Type VIP` or `Set Type Normal` adds the order type.
6. `Save Order to Sheet` appends the order to Google Sheets. It trims the product name and fixes its capitalization, so `laptop`, `LAPTOP`, and `  laptop ` all save as `Laptop`.
7. On success, `Send Customer Confirmation` messages the customer.
8. On failure, `Alert Save Failed` sends the owner the order details and the error.

**Daily report flow**

1. `Daily Schedule` starts the flow on a schedule.
2. `Get Orders` and `Get Prices` read the two sheets.
3. `Merge Orders and Prices` joins them on the product name.
4. `Send Daily Report` posts the report to Telegram.

## Example request

Set TEST_WEBHOOK_URL to the test listener URL and ORDER_WEBHOOK_KEY to the matching private header value. Do not use production data.

```bash
curl -X POST "$TEST_WEBHOOK_URL" \
  -H "X-Order-Key: $ORDER_WEBHOOK_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Ahmad", "budget": 1500, "product": "Laptop", "qty": 1}'
```

## Setup

**You need**

- An n8n instance (n8n Cloud or self-hosted).
- A Telegram bot token from [@BotFather](https://t.me/BotFather), and the chat ID that should receive alerts.
- A Google account with access to Google Sheets.

**Steps**

1. In n8n, import `Store Order Automation.json` (workflow menu, then Import from File).
2. Create the credentials. Credentials do not travel inside the JSON file.
   - Telegram: paste the bot token.
   - Google Sheets: connect your Google account through OAuth.
3. Create a Google Sheet with an orders tab with these columns: `product`, `qty`, `time`, `type`, `name`. Add a prices tab with product names and prices.
4. Open each Google Sheets node and select your own spreadsheet and tabs.
5. Open each Telegram node and set your own chat ID.
6. Set the workflow timezone in the workflow settings.
7. Keep the demo inactive. For a separate deployment, verify Header Auth and the new path before switching callers to its production URL.

## Tech used

n8n, Webhooks, Telegram Bot API, Google Sheets API, JavaScript expressions.

## Notes

- The webhook expects the fields `name`, `budget`, `product`, and `qty` inside the request body.
- Error handling on the save step uses the node's error output, so the flow keeps running when Google Sheets fails.
