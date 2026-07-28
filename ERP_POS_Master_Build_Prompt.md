# SME ERP and POS — Master Build Prompt

## How to use this artifact

Give this prompt to the coding AI first. Then run the prompts in
`ERP_POS_Feature_Prompts.md` in numerical order. The required frontend routes,
API endpoints, permissions, data entities, and cross-page links are defined in
`ERP_POS_Route_and_Data_Map.md`.

## Master prompt

Build a production-ready, web-based ERP and Point of Sale system for a small or
medium-sized business. Implement only the v1 scope described below.

Use the existing project stack when one already exists. If starting a new
project, use a full-stack TypeScript application with a relational PostgreSQL
database, database migrations, server-side authorization, responsive UI, and
automated tests. If the environment can create only a frontend artifact, use
seeded mock data behind a repository/service layer while preserving every
defined route, interface, validation rule, and workflow so a real backend can
replace the mock layer later.

### Product objective

The system must manage:

- Multiple branches and branch switching
- Administrator and Salesperson users
- Shared product records with branch-specific stock
- Customers and suppliers
- Purchases and receiving
- Inventory movements and stock adjustments
- POS sales, payments, discounts, receipts, and returns
- Branch and consolidated dashboards and reports

Do not add payroll, full accounting, general ledger, accounts payable,
accounts receivable, tax filing, or e-commerce.

### Core business flow

Product → Purchase → Receive → Increase branch stock → Sell through POS →
Reduce branch stock → Record cost of goods sold → Calculate gross profit →
View branch or consolidated reports.

### Required architecture

1. Use the exact route and API contract in `ERP_POS_Route_and_Data_Map.md`.
2. Every transactional record must include `branch_id`.
3. Products, categories, units, customers, and suppliers are company-wide
   master data. Stock, purchases, sales, returns, dashboards, and reports are
   branch-specific.
4. Keep an immutable stock-movement ledger. Never change stock without a
   corresponding movement record.
5. Use a database transaction and row locking when receiving purchases,
   completing sales, completing returns, or posting adjustments.
6. Enforce permissions on the server. Hiding a menu item is not sufficient.
7. Reject a route when the user is not assigned to its `branchId`.
8. Use decimal-safe money and quantity calculations. Never use binary
   floating-point arithmetic for financial totals.
9. Use UTC timestamps in storage and the business timezone for display.
10. Provide loading, empty, validation, permission-denied, failure, and success
    states for every screen.

### Roles and permissions

#### Administrator

The Administrator can manage all branches, products, inventory, purchases,
sales, returns, customers, suppliers, users, settings, audit history, and all
reports. The Administrator can view one branch or consolidated company data.

#### Salesperson

The Salesperson can:

- Enter only branches assigned to them
- Switch only between assigned branches
- Use the POS
- Select or create a customer from the POS
- Record payments
- Print or reprint receipts
- View only sales they created

The Salesperson cannot manage branches, users, suppliers, purchases, product
costs, inventory adjustments, system settings, consolidated reports, or profit
reports. In v1, only an Administrator can complete a return.

### Branch isolation

- The selected branch must be visible in the top bar at all times.
- Branch routes must use `/app/b/:branchId/...`.
- Every branch request must validate the user's branch assignment.
- Changing the branch updates all branch-scoped data.
- A branch switch should keep the equivalent page when it is valid; otherwise
  redirect to the new branch dashboard.
- Never accept `branch_id` from a request body without comparing it with the
  authorized branch from the route and session.
- A transaction must never contain products, inventory rows, payments, or
  documents belonging to another branch.

### Inventory and costing

- Store one inventory balance for each `branch_id + product_id`.
- Default to blocking negative stock.
- Receiving a purchase adds stock.
- Completing a sale subtracts stock.
- Completing a customer return adds returned stock when the item is marked
  restockable.
- Posted damage, loss, and expiry adjustments subtract stock.
- A posted positive correction adds stock; a posted negative correction
  subtracts stock.
- Cancelling a draft or confirmed-but-unreceived purchase does not affect stock.
- Cancelling an uncompleted sale does not affect stock.
- Do not delete posted stock movements. Reverse them with a new movement.
- Use moving weighted-average cost per product and branch.
- Snapshot `unit_cost` on each completed sale item.
- Gross profit is `net sales revenue - cost of goods sold`.
- Reverse revenue and COGS proportionally for completed returns.

### Transaction references

Generate references on the server, not the client. Use an atomic sequence per
branch and document type:

- Sale: `SAL-{BRANCH_CODE}-{YYYY}-{000001}`
- Purchase: `PUR-{BRANCH_CODE}-{YYYY}-{000001}`
- Return: `RET-{BRANCH_CODE}-{YYYY}-{000001}`
- Adjustment: `ADJ-{BRANCH_CODE}-{YYYY}-{000001}`

References must be unique and must never be reused after cancellation.

### Purchase workflow

`DRAFT → CONFIRMED → RECEIVED`

- A draft can be edited or cancelled.
- Confirmation validates the supplier and items but does not change stock.
- Receiving creates positive stock movements and updates weighted-average cost.
- A received purchase cannot be deleted or directly edited.
- v1 uses full receipt only; partial receiving is outside scope.

### Sale workflow

`DRAFT → COMPLETED`

- Validate branch, products, stock, discounts, totals, and payment before commit.
- One sale may contain one or more payment records.
- Supported methods: Cash, Bank Transfer, Card, and QR.
- v1 records payment information only; external payment-gateway integration is
  outside scope.
- The sum of payments must equal the final payable amount.
- Completing a sale creates stock movements, sale-item cost snapshots, payment
  records, a reference number, and a printable receipt in one transaction.
- An incomplete or cancelled sale must not change stock.

### Return workflow

- Start a return from a completed sale.
- Return quantities cannot exceed the remaining returnable quantities.
- Use the original sale item's price, discount allocation, and cost snapshot.
- Record the refund method and amount.
- Restock only items marked restockable.
- A completed return cannot be edited or deleted.
- Only an Administrator can complete returns in v1.

### User experience

- Use a responsive business application layout.
- Use a left sidebar for navigation and a top bar for branch switching, current
  user, notifications, and logout.
- Optimize POS for quick keyboard and barcode-scanner use.
- Show the active branch on every printed receipt and transactional document.
- Include breadcrumbs and consistent back links.
- Tables require search, sorting, filters, pagination, and clear empty states.
- Destructive or final actions require confirmation.
- Use accessible labels, keyboard focus states, semantic controls, and readable
  contrast.

### Navigation by role

Administrator navigation:

- Dashboard
- POS
- Sales
- Returns
- Purchases
- Inventory
- Products
- Customers
- Suppliers
- Reports
- Branches
- Users
- Settings
- Audit Log

Salesperson navigation:

- My Dashboard
- POS
- My Sales

### Required quality

- Include database constraints and indexes for unique references, SKUs,
  barcodes when present, branch/product inventory rows, and common report
  filters.
- Validate on both client and server.
- Add unit tests for totals, weighted-average cost, permissions, reference
  generation, and return limits.
- Add integration tests for stock-changing transactions.
- Add end-to-end tests for the main Administrator and Salesperson journeys.
- Seed demo data for three branches, one Administrator, two Salespersons,
  products, branch inventory, customers, suppliers, completed sales, and
  purchases.
- Never mark a feature complete until its routes, permissions, cross-links,
  validation, tests, and responsive states work.

### Final acceptance journeys

1. Administrator logs in, selects a branch, creates a product, creates and
   receives a purchase, sees stock increase, sells the product, sees stock
   decrease, prints the receipt, and sees correct gross profit.
2. Administrator switches branches and sees different stock and transactions.
3. Salesperson enters an assigned branch, completes a POS sale, prints a
   receipt, and sees the sale in My Sales.
4. Salesperson cannot open an unassigned branch, purchases, adjustments, users,
   settings, or profit reports, even by typing a URL.
5. Administrator completes a partial return and the system updates returnable
   quantity, stock, refund, net revenue, and COGS correctly.
6. Administrator views branch reports and consolidated reports with drill-down
   links to the source documents.

