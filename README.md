# Enterprise Multi-Status Order & Inventory Ledger System (3NF + Node.js + Make)

An idempotent, multi-status inventory reconciliation service built with an **Airtable 3NF relational database**, a **Node.js / Express webhook API** deployed on **Render**, and **Make.com** event-driven middleware.

Instead of mutating baseline warehouse counts on every status toggle, this architecture dynamically recalculates committed allocations across active fulfillment states (`Approved`, `Processing`, `Fulfilled`)—keeping factory baselines permanently locked while preventing race conditions and duplicate stock deductions.

![Airtable 3NF Inventory Products](01-airtable-3nf-inventory-products.png)

---

## System Architecture

1. **Airtable 3NF Relational Schema**
   * **`Company Accounts`:** Corporate parent records with automated regex domain extraction (`LOWER(REGEX_EXTRACT(...))`).
   * **`Orders`:** Master transactional ledger tracking order lifecycles (`Draft`, `Pending Review`, `Processing`, `Approved`, `Fulfilled`), UTC-to-MST timestamp normalization, `Order Total` rollups, and `Last Modified Time` triggers watching only the `Order Status` field.
   * **`Line Items` (M:N Junction Table):** Resolves many-to-many product allocations (`Order ID Linked` ↔ `Product Linked`) with automated `Line Item Subtotal` formulas (`Unit Retail Price * Quantity Ordered`).
   * **`Products`:** Warehouse SKU catalog tracking `Starting Stock`, `Committed Stock`, and dynamic `Available Stock` (`{Starting Stock} - {Committed Stock}`).

2. **Make.com Event-Driven Middleware (`Airtable Order Approval Router`)**
   * Watches state transitions on `Orders` via evaluated formula triggers.
   * Routes regional fulfillment traffic (`Route North...` and `Route Europe...`) to `POST /api/webhook/inventory-sync` with an automated `Retry` (`Break`) error handler for transient network or cold-start resilience.

3. **Node.js / Express Reconciliation Microservice (`index.js`)**
   * Fetches and cross-indexes `Orders`, `Line Items`, and `Products` by both internal Airtable Record IDs and human-readable identifiers (`Order ID`, `SKU`).
   * Aggregates historical deductions strictly for active fulfillment statuses (`Approved`, `Processing`, `Fulfilled`).
   * Pushes bulk balance updates back to Airtable in paginated chunks of **10 records per API call** to respect Airtable's rate limits.

---

## Live Architecture & Execution Proof

### 1. Orders Status & Lifecycle Ledger (`Orders`)
Tracks order approvals, UTC/MST conversion formulas, linked line items, and rollup totals:

![Airtable Orders Status Ledger](02-airtable-orders-status-ledger.png)

### 2. Many-to-Many Junction Ledger (`Line Items`)
Bridges individual orders to warehouse SKUs cleanly without table circularity:

![Airtable Line Items Junction Table](03-airtable-line-items-junction.png)

### 3. Make.com Event Router & Error Handling
Dispatches status-change events to the Node.js reconciliation API with built-in retry protection:

![Make.com Webhook Router](04-make-webhook-inventory-router.png)

### 4. Render Microservice Production Logs (`index.js`)
Real-time webhook execution calculating the ledger deductions matrix and pushing chunked updates back to Airtable:

![Render Node.js Microservice Logs](05-render-nodejs-microservice-logs.png)

---

## Environment Variables Required

To run this service locally or deploy on **Render**, configure the following environment variables:

* `AIRTABLE_TOKEN` — Airtable Personal Access Token with `data.records:read` and `data.records:write` scopes
* `AIRTABLE_BASE_ID` — Target Airtable Base ID
* `PORT` — HTTP server port (defaults to `8080`)

---

## Local Setup & Deployment

```bash
npm install
node index.js
```

Send a `POST` request to `/api/webhook/inventory-sync` whenever an order status updates to trigger a full idempotent stock reconciliation across all warehouse SKUs.
