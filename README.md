# JS Order Status Helper

A small JavaScript helper that builds a concise order summary (paid/shipped flags, delivery message, and whether the order needs attention).

Project page: https://roadmap.sh/projects/js-order-status-helper

## Run

This project is plain JavaScript (no bundler required).

### Prerequisites

- Node.js installed

### Execute

From the project folder:

```bash
node orderStatusHelper.js
```

You should see printed objects/messages in the terminal.

## What’s inside

- `orderStatusHelper.js`
  - `isPaid(order)`: checks payment status
  - `hasShipped(order)`: checks shipping status
  - `getDeliveryMessage(order)`: generates delivery/shipping message
  - `needsAttention(order)`: determines if payment is unpaid or shipping is still processing
  - `createOrderSummary(order)`: returns the combined summary

