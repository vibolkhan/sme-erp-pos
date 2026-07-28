# SME ERP and POS — Ordered Feature Build Prompts

## Instructions for every prompt

Run these prompts in order. Before each implementation, tell the coding AI:

> Follow `ERP_POS_Master_Build_Prompt.md` and
> `ERP_POS_Route_and_Data_Map.md` as binding contracts. Preserve completed
> features. Reuse existing components and services. Do not create duplicate
> routes, schemas, or business logic. Implement server authorization,
> validation, audit logging, tests, loading/empty/error states, breadcrumbs,
> and every defined cross-link. At the end, report changed files, migrations,
> tests run, and remaining blockers.

---

## Prompt 01 — Application foundation and authentication

Create the application foundation, global design system, responsive shell,
authentication, and route guards.

Implement:

- Login and logout
- Secure password hashing and session handling
- Current-user endpoint
- Administrator and Salesperson roles
- App shell with sidebar, top bar, branch switcher placeholder, user menu, and
  breadcrumbs
- `/`, `/login`, `/403`, `/404`, and protected `/app` behavior
- Central route registry and permission policy
- Server middleware/guards and client navigation filtering
- Consistent table, form, modal, badge, money, quantity, date, toast,
  confirmation, loading, empty, and error components

Create the core user and audit tables. Seed one Administrator and two
Salespersons using development-only credentials documented in the seed output.
Never expose password hashes or hardcode production secrets.

Acceptance:

- Public users cannot enter `/app`.
- Signed-in users are redirected according to their authorized branch state.
- A Salesperson typing an Administrator URL receives `/403`.
- Refreshing a protected page preserves the valid session.
- Logout invalidates the session.
- Role checks are tested at API and page levels.

---

## Prompt 02 — Branch management and branch switching

Implement multiple branches, user-to-branch assignments, branch selection, and
strict data isolation.

Build:

- `/app/branches/select`
- `/app/admin/branches`
- `/app/admin/branches/new`
- `/app/admin/branches/:branchId/edit`
- Branch APIs and `user_branches`
- Active branch persistence
- Working top-bar branch switcher
- Administrator user-assignment controls needed by the later user feature

Rules:

- Administrators can manage branches and access every active branch.
- Salespersons see only assigned active branches.
- Every `/app/b/:branchId/...` page validates assignment on the server.
- Switching a branch preserves the equivalent branch page when valid; otherwise
  it opens `/app/b/:branchId/dashboard`.
- Deactivating a branch prevents new transactions but preserves history.

Acceptance:

- Two branches show independent context and URLs.
- Direct access to an unassigned branch returns `/403`.
- Branch selector, top bar, breadcrumbs, sidebar links, and API calls use the
  same active branch.
- Tests prove that changing request payload IDs cannot bypass branch isolation.

---

## Prompt 03 — User management and permissions

Implement Administrator-managed users and branch assignments.

Build:

- `/app/admin/users`
- `/app/admin/users/new`
- `/app/admin/users/:userId/edit`
- User list filters for role, branch, status, and search
- Create/edit name, login, role, active status, and assigned branches
- Secure password creation/reset workflow suitable for the project environment

Rules:

- Only Administrators can manage users.
- A Salesperson must have at least one assigned branch while active.
- The final active Administrator cannot be deactivated or demoted.
- Permission changes take effect on the next authorized request.
- Record important changes in the audit log.

Acceptance:

- A new Salesperson can sign in and see only assigned branches and the
  Salesperson sidebar.
- Removing a branch assignment immediately blocks that branch.
- Server tests cover every permission in the role matrix.

---

## Prompt 04 — Products, categories, units, and product images

Implement company-wide product master data.

Build:

- `/app/products`
- `/app/products/new`
- `/app/products/:productId`
- `/app/products/:productId/edit`
- `/app/product-categories`
- `/app/units`
- Product APIs and image upload/storage abstraction

Product fields:

- Name
- Unique SKU
- Optional unique barcode
- Category
- Unit
- Default purchase price
- Selling price
- Minimum stock
- Image
- Active status

Rules:

- Products are shared across branches.
- Stock is never stored directly on the product.
- Purchase price is a default entry value; actual weighted-average cost belongs
  to each branch inventory balance.
- A product used by a transaction cannot be deleted; deactivate it instead.
- Salesperson product search returns only active sellable fields and does not
  expose purchase price, average cost, or profit.

Links:

- Product detail links to inventory and filtered sales/purchase reports for the
  selected branch.
- Inventory and transaction lines link back to product detail for
  Administrators.

Acceptance:

- SKU and non-empty barcode duplicates are rejected.
- Inactive products cannot be added to new purchases or sales.
- Image, no-image fallback, search, filters, pagination, and form validation
  work.

---

## Prompt 05 — Customers and suppliers

Implement shared customer and supplier master data.

Build:

- All customer and supplier routes defined in the route map
- Searchable, sortable, paginated lists
- Create, detail, and edit forms
- Customer quick-create modal for the POS
- Walk-in customer behavior using a nullable `customer_id` and the display name
  “Walk-in Customer”

Rules:

- Administrators manage all customer and supplier fields.
- Salespersons may search customers and quick-create a minimal customer from the
  POS, but cannot browse the full customer module.
- Suppliers are never exposed to Salespersons.
- Records used in transactions are deactivated instead of deleted.

Links:

- Customer detail links to filtered sales and returns.
- Supplier detail links to filtered purchases.
- Transaction details link to the related customer or supplier when the viewer
  has permission.

Acceptance:

- POS quick-create returns the selected customer to the unchanged cart.
- Walk-in sales work without creating duplicate anonymous customers.
- Permissions are enforced through APIs, not only navigation.

---

## Prompt 06 — Purchase workflow and receiving

Implement branch-specific purchasing and full receiving.

Build:

- `/app/b/:branchId/purchases`
- `/app/b/:branchId/purchases/new`
- `/app/b/:branchId/purchases/:purchaseId`
- `/app/b/:branchId/purchases/:purchaseId/receive`
- All purchase APIs, schemas, totals, statuses, references, and audit events

Purchase form:

- Branch from the route, read-only
- Supplier
- Order date
- Product lines with quantity, unit cost, discount, and line total
- Document discount if supported by the shared totals engine
- Notes and totals

Rules:

- Draft creation does not affect stock.
- Confirmation validates but does not affect stock.
- Receiving is idempotent and creates one positive movement per item.
- Receiving recalculates branch moving weighted-average cost:
  `(old quantity × old average cost + received quantity × received unit cost)
  ÷ new quantity`.
- A received document is immutable.
- v1 does not support partial receipts.

Links:

- Supplier → supplier detail.
- Product line → product detail.
- Received document → filtered stock movements using the purchase reference.
- Movement source → purchase detail.

Acceptance:

- Receiving once increases only the selected branch stock.
- Repeating the receive request cannot increase stock twice.
- Cancelling before receipt leaves stock unchanged.
- Purchase total, reference, status, and movement values are tested.

---

## Prompt 07 — Inventory balances and movement ledger

Implement branch inventory and the immutable stock ledger.

Build:

- `/app/b/:branchId/inventory`
- `/app/b/:branchId/inventory/movements`
- Inventory balance and movement APIs
- Search by product name, SKU, or barcode
- Filters for category, active product, low stock, movement type, source, and
  date range
- Stock-on-hand and stock-value summaries

Rules:

- The balance is unique by branch and product.
- Movement quantities are signed.
- Movement records cannot be edited or deleted.
- All stock-changing features call one shared inventory domain service.
- Salespersons receive only the availability fields needed by the POS.

Links:

- Low-stock dashboard card → `/app/b/:branchId/inventory?stock=low`.
- Inventory product → product detail.
- Movement reference → originating purchase, sale, return, or adjustment.
- Product detail → inventory filtered by product.

Acceptance:

- Inventory totals reconcile with the sum of movements.
- Branch A inventory never appears in Branch B responses.
- Cost and stock value are never exposed to Salespersons.

---

## Prompt 08 — POS cart, sales, payments, and receipts

Implement the branch-scoped POS and completed sales workflow.

Build:

- `/app/b/:branchId/pos`
- `/app/b/:branchId/sales`
- `/app/b/:branchId/sales/:saleId`
- `/app/b/:branchId/sales/:saleId/receipt`
- Sale, sale item, and payment APIs
- Product search by name, SKU, and barcode
- Cart quantity controls, line discount, whole-sale discount, customer picker,
  payment modal, change calculation for cash, and receipt printing

Rules:

- Block inactive products, non-positive quantities, invalid discounts, and
  insufficient stock.
- Prices and totals are recalculated on the server.
- Payment total must equal the final payable amount.
- Completing a sale is atomic and idempotent.
- Snapshot each item's branch average cost and compute COGS.
- Completed sales subtract stock and create stock movements.
- Salespersons see only sales they created; Administrators see all branch sales.
- Payment methods are Cash, Bank Transfer, Card, and QR. Record optional payment
  references for non-cash methods.

Links:

- POS success → sale detail with `Print Receipt` and `New Sale`.
- Sales list reference → sale detail.
- Sale detail → receipt, customer, products, stock movements, and Administrator
  return action.
- Receipt → sale detail.

Acceptance:

- Barcode entry adds or increments the correct item.
- Simultaneous attempts to sell the last item cannot create negative stock.
- Refreshing or retrying completion cannot create a duplicate sale.
- The printed receipt includes company, branch, reference, cashier, date, items,
  discounts, totals, payments, and customer when present.
- Salesperson API responses do not expose cost or profit.

---

## Prompt 09 — Sales returns and refunds

Implement Administrator-only returns from completed sales.

Build:

- `/app/b/:branchId/sales/:saleId/return`
- `/app/b/:branchId/returns`
- `/app/b/:branchId/returns/:returnId`
- Return and return-item APIs
- Refund method, return reason, quantities, refund preview, and restockable flag

Rules:

- A return must belong to the same branch as the sale.
- Total returned quantity per sale item cannot exceed sold quantity.
- Use original sale price, discount allocation, and cost snapshot.
- Restockable items create positive customer-return movements.
- Non-restockable items do not increase available stock.
- Revenue and COGS reversals must be proportional and decimal-safe.
- Completion is atomic, immutable, auditable, and idempotent.

Links:

- Sale detail → create return and existing returns.
- Return detail → original sale, products, customer, and movements.
- Return list references → return detail.

Acceptance:

- A partial return updates the sale to `PARTIALLY_RETURNED`.
- Returning all remaining items updates it to `RETURNED`.
- A second request cannot exceed the remaining returnable quantity.
- Sales, stock, net revenue, COGS, gross profit, and refund data reconcile.

---

## Prompt 10 — Stock adjustments

Implement controlled stock corrections for damage, loss, expiry, and count
differences.

Build:

- `/app/b/:branchId/inventory/adjustments`
- `/app/b/:branchId/inventory/adjustments/new`
- `/app/b/:branchId/inventory/adjustments/:adjustmentId`
- Adjustment APIs, draft/post behavior, references, and audit logs

Form behavior:

- Select reason type.
- Add products.
- Show system quantity.
- Enter counted quantity or explicit quantity change according to the selected
  reason.
- Calculate the signed difference.
- Require notes for `OTHER` and configurable high-impact cases.

Rules:

- Only posting changes stock.
- Damage, loss, and expiry must be negative.
- Count correction may be positive or negative.
- Block a negative result below zero.
- Posting is atomic and idempotent.
- Posted adjustments are immutable; use a separate reversal if needed.

Links:

- Adjustment → product and related movements.
- Movement → adjustment detail.
- Inventory page → new adjustment.

Acceptance:

- Draft and cancelled adjustments do not change stock.
- Posted changes appear in balance, movement ledger, audit log, and inventory
  report only for the selected branch.

---

## Prompt 11 — Dashboards and branch reports

Implement role-specific dashboards and all branch reports.

Build:

- `/app/b/:branchId/dashboard`
- All `/app/b/:branchId/reports/...` routes
- Date range, product, category, customer, supplier, salesperson, payment
  method, and status filters where relevant
- Summary cards, tables, lightweight charts, CSV export, and print-friendly
  views

Administrator dashboard:

- Today's sales
- Current-month sales
- Gross profit
- Number of transactions
- Low-stock count
- Recent sales
- Top products
- Purchase totals

Salesperson dashboard:

- Their sales today
- Their current-month sales
- Their transaction count
- Their recent sales

Reports:

- Sales
- Purchases
- Inventory
- Gross profit
- Customers
- Suppliers

Rules:

- Use the formulas in the route/data contract.
- Completed returns reduce net revenue and COGS.
- Reports use source transactions, not editable manually stored totals.
- Salespersons cannot access report APIs or profit data.

Links:

- Every card and chart segment opens the matching filtered list.
- Every reference drills down to its source document.
- Every product/customer/supplier row links to its detail page when permitted.

Acceptance:

- Filters persist in the URL.
- Exported totals match on-screen totals.
- All report totals reconcile with seeded source documents.
- Empty periods show zero values and helpful empty states.

---

## Prompt 12 — Consolidated reports, settings, and audit log

Implement Administrator-only company-wide reporting, settings, and audit
history.

Build:

- `/app/reports/consolidated`
- All consolidated report routes in the route map
- `/app/admin/settings/general`
- `/app/admin/settings/references`
- `/app/admin/settings/payments`
- `/app/admin/audit-log`

Consolidated reports must:

- Combine only authorized company branches
- Show branch comparison and all-branch totals
- Support the same relevant filters as branch reports
- Link branch names to branch dashboards
- Link references to the correct branch-scoped detail route

Settings must cover:

- Company and receipt identity
- Business timezone and currency display
- Enabled payment methods
- Read-only preview of reference formats and safely editable next-number
  controls with validation

Audit log must capture:

- Login/logout and denied high-risk actions
- User, branch, product, customer, supplier, and setting changes
- Purchase confirmation/receipt/cancellation
- Sale completion
- Return completion
- Adjustment posting

Acceptance:

- Consolidated totals equal the sum of branch totals for the same filters.
- Salespersons cannot load any consolidated, settings, audit, or profit endpoint.
- Audit rows link to actors and source records where those pages exist.

---

## Prompt 13 — Integration hardening and end-to-end verification

Review the entire application as one connected system. Do not add new business
scope. Fix broken routes, inconsistent permissions, data leaks, duplicate
logic, calculation differences, missing states, and dead-end screens.

Verify every frontend and API path in the route registry.

Add end-to-end tests for:

1. Administrator creates a branch and assigns a Salesperson.
2. Administrator creates a product, category, unit, supplier, and customer.
3. Administrator creates, confirms, and receives a purchase.
4. Received stock appears only in the selected branch.
5. Administrator completes a sale and prints a receipt.
6. Salesperson completes a sale in an assigned branch and sees it in My Sales.
7. Salesperson is blocked from another salesperson's sale and all restricted
   modules by direct URL and API call.
8. Administrator completes a partial restockable return.
9. Administrator posts damage, loss, expiry, and count correction adjustments.
10. Branch and consolidated reports reconcile with stock movements and document
    totals.
11. Retried stock-changing requests are idempotent.
12. Concurrent sale attempts cannot oversell.

Run migration checks, type checking, linting, unit tests, integration tests, and
end-to-end tests. Produce a final route coverage table with each path marked as
working, protected, linked, responsive, and tested. Report any remaining
limitations without claiming incomplete work is finished.

