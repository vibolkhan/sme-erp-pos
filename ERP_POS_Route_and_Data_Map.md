# SME ERP and POS — Route, Link, Permission, and Data Map

## Route conventions

- `:branchId`, `:productId`, and similar values are stable record IDs.
- Branch operations always use `/app/b/:branchId/...`.
- Company-wide master data uses `/app/...` without a branch segment.
- `A` means Administrator; `S` means Salesperson.
- A Salesperson must also be assigned to the requested branch.

## Frontend route registry

| Path | Purpose | Access | Important links |
| --- | --- | --- | --- |
| `/` | Entry redirect | Public | Logged out → `/login`; logged in → last branch or `/app/branches/select` |
| `/login` | Sign in | Public | Success → `/app/branches/select` or last authorized branch |
| `/403` | Permission denied | Signed in | Back → last safe page; dashboard link |
| `/404` | Not found | Public | Home or dashboard |
| `/app/branches/select` | Select assigned branch | A, S | Branch → `/app/b/:branchId/dashboard` |
| `/app/b/:branchId/dashboard` | Branch dashboard | A, S | POS, filtered sales, inventory alerts; S sees own sales only |
| `/app/b/:branchId/pos` | Create POS sale | A, S | Product lookup, customer picker, completed sale → sale detail/receipt |
| `/app/b/:branchId/sales` | Branch sales list | A; S own only | New POS, sale detail, receipt |
| `/app/b/:branchId/sales/:saleId` | Sale detail | A; S own only | Customer, product details, receipt; A → create return |
| `/app/b/:branchId/sales/:saleId/receipt` | Printable receipt | A; S own only | Sale detail, print |
| `/app/b/:branchId/sales/:saleId/return` | Create return | A | Original sale, customer, return list |
| `/app/b/:branchId/returns` | Branch return list | A | Return detail, original sale |
| `/app/b/:branchId/returns/:returnId` | Return detail | A | Original sale, customer, product details |
| `/app/b/:branchId/purchases` | Purchase list | A | New purchase, purchase detail, supplier |
| `/app/b/:branchId/purchases/new` | Create purchase | A | Supplier picker, product picker, saved purchase detail |
| `/app/b/:branchId/purchases/:purchaseId` | Purchase detail | A | Supplier, products, receive action, related movements |
| `/app/b/:branchId/purchases/:purchaseId/receive` | Confirm full receipt | A | Success → purchase detail and inventory movements |
| `/app/b/:branchId/inventory` | Current branch stock | A | Product, movement ledger, adjustment |
| `/app/b/:branchId/inventory/movements` | Stock movement ledger | A | Source sale, purchase, return, or adjustment |
| `/app/b/:branchId/inventory/adjustments` | Adjustment list | A | New adjustment, detail |
| `/app/b/:branchId/inventory/adjustments/new` | Create adjustment | A | Product picker, save/post, adjustment detail |
| `/app/b/:branchId/inventory/adjustments/:adjustmentId` | Adjustment detail | A | Product, related movements |
| `/app/products` | Shared product list | A | New product, product detail |
| `/app/products/new` | Create product | A | Success → product detail |
| `/app/products/:productId` | Product detail | A | Edit, branch inventory, sales/purchase reports |
| `/app/products/:productId/edit` | Edit product | A | Save → product detail |
| `/app/product-categories` | Manage categories | A | Product list |
| `/app/units` | Manage units | A | Product list |
| `/app/customers` | Shared customer list | A | New customer, customer detail |
| `/app/customers/new` | Create customer | A | Success → customer detail |
| `/app/customers/:customerId` | Customer detail | A | Edit, sales report filtered by customer |
| `/app/customers/:customerId/edit` | Edit customer | A | Save → customer detail |
| `/app/suppliers` | Shared supplier list | A | New supplier, supplier detail |
| `/app/suppliers/new` | Create supplier | A | Success → supplier detail |
| `/app/suppliers/:supplierId` | Supplier detail | A | Edit, purchases filtered by supplier |
| `/app/suppliers/:supplierId/edit` | Edit supplier | A | Save → supplier detail |
| `/app/b/:branchId/reports/sales` | Branch sales report | A | Drill down → sale detail |
| `/app/b/:branchId/reports/purchases` | Branch purchase report | A | Drill down → purchase detail |
| `/app/b/:branchId/reports/inventory` | Branch inventory report | A | Product and movement drill-down |
| `/app/b/:branchId/reports/profit` | Branch gross-profit report | A | Drill down → sale detail/product |
| `/app/b/:branchId/reports/customers` | Branch customer report | A | Customer and sales drill-down |
| `/app/b/:branchId/reports/suppliers` | Branch supplier report | A | Supplier and purchase drill-down |
| `/app/reports/consolidated` | Company report overview | A | All consolidated report pages |
| `/app/reports/consolidated/sales` | All-branch sales | A | Branch and sale drill-down |
| `/app/reports/consolidated/purchases` | All-branch purchases | A | Branch and purchase drill-down |
| `/app/reports/consolidated/inventory` | All-branch inventory | A | Branch and product drill-down |
| `/app/reports/consolidated/profit` | All-branch gross profit | A | Branch, product, and sale drill-down |
| `/app/admin/branches` | Branch list | A | New branch, edit branch |
| `/app/admin/branches/new` | Create branch | A | Success → branch list |
| `/app/admin/branches/:branchId/edit` | Edit branch | A | Save → branch list or branch dashboard |
| `/app/admin/users` | User list | A | New user, edit assignments |
| `/app/admin/users/new` | Create user | A | Success → user list |
| `/app/admin/users/:userId/edit` | Edit role and branches | A | Save → user list |
| `/app/admin/settings/general` | Company and receipt settings | A | Other settings |
| `/app/admin/settings/references` | Reference sequence settings | A | Audit log |
| `/app/admin/settings/payments` | Enable supported payment methods | A | POS |
| `/app/admin/audit-log` | Security and business audit history | A | Linked actor and source record |

## Global cross-link rules

1. The logo links to the active branch dashboard.
2. The branch switcher is visible in the top bar on all signed-in pages.
3. Every branch page breadcrumb starts with the active branch.
4. A dashboard metric links to its filtered detail list using query parameters.
5. A reference number always links to its document detail route.
6. A product name links to `/app/products/:productId` for Administrators.
7. Customer and supplier names link to their detail routes for Administrators.
8. Stock movement source references link to the originating sale, purchase,
   return, or adjustment.
9. Report rows drill down to the exact source list or document.
10. List filters are encoded in the URL, for example:
    `?from=2026-07-01&to=2026-07-31&status=COMPLETED`.
11. The POS customer picker can open a quick-create modal. It returns the new
    customer to the active cart without leaving the POS.
12. After a branch switch, replace only `:branchId` when the equivalent route is
    authorized and meaningful. Company-wide pages remain unchanged.

## Administrator sidebar

| Menu | Destination |
| --- | --- |
| Dashboard | `/app/b/:branchId/dashboard` |
| POS | `/app/b/:branchId/pos` |
| Sales | `/app/b/:branchId/sales` |
| Returns | `/app/b/:branchId/returns` |
| Purchases | `/app/b/:branchId/purchases` |
| Inventory | `/app/b/:branchId/inventory` |
| Products | `/app/products` |
| Customers | `/app/customers` |
| Suppliers | `/app/suppliers` |
| Reports | `/app/b/:branchId/reports/sales` |
| Branches | `/app/admin/branches` |
| Users | `/app/admin/users` |
| Settings | `/app/admin/settings/general` |
| Audit Log | `/app/admin/audit-log` |

## Salesperson sidebar

| Menu | Destination |
| --- | --- |
| My Dashboard | `/app/b/:branchId/dashboard` |
| POS | `/app/b/:branchId/pos` |
| My Sales | `/app/b/:branchId/sales?mine=true` |

## API route registry

### Authentication and current context

| Method | API path | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/login` | Authenticate with username/email and password |
| `POST` | `/api/auth/logout` | End the current session |
| `GET` | `/api/auth/me` | Current user, role, assigned branches, active branch |
| `PUT` | `/api/auth/active-branch` | Set an assigned active branch |

### Branches and users

| Method | API path | Access |
| --- | --- | --- |
| `GET` | `/api/branches/assigned` | A, S |
| `GET, POST` | `/api/admin/branches` | A |
| `GET, PUT` | `/api/admin/branches/:branchId` | A |
| `GET, POST` | `/api/admin/users` | A |
| `GET, PUT` | `/api/admin/users/:userId` | A |

### Products and master data

| Method | API path | Access |
| --- | --- | --- |
| `GET, POST` | `/api/products` | A; S may only `GET` active sellable fields |
| `GET, PUT` | `/api/products/:productId` | A; S may only `GET` active sellable fields |
| `GET, POST` | `/api/product-categories` | A |
| `GET, PUT` | `/api/product-categories/:categoryId` | A |
| `GET, POST` | `/api/units` | A |
| `GET, PUT` | `/api/units/:unitId` | A |
| `GET, POST` | `/api/customers` | A; S may search and quick-create from POS |
| `GET, PUT` | `/api/customers/:customerId` | A; S read only when used in their sale |
| `GET, POST` | `/api/suppliers` | A |
| `GET, PUT` | `/api/suppliers/:supplierId` | A |

### Branch transactions

| Method | API path | Access and effect |
| --- | --- | --- |
| `GET` | `/api/branches/:branchId/dashboard` | A; S receives own-sales metrics only |
| `GET, POST` | `/api/branches/:branchId/sales` | A; S own sales and create |
| `GET` | `/api/branches/:branchId/sales/:saleId` | A; S only if creator |
| `POST` | `/api/branches/:branchId/sales/:saleId/complete` | A; S if creator; subtract stock |
| `GET` | `/api/branches/:branchId/sales/:saleId/receipt` | A; S only if creator |
| `GET, POST` | `/api/branches/:branchId/returns` | A; completed POST may add stock |
| `GET` | `/api/branches/:branchId/returns/:returnId` | A |
| `GET, POST` | `/api/branches/:branchId/purchases` | A |
| `GET, PUT` | `/api/branches/:branchId/purchases/:purchaseId` | A; edit draft only |
| `POST` | `/api/branches/:branchId/purchases/:purchaseId/confirm` | A; no stock effect |
| `POST` | `/api/branches/:branchId/purchases/:purchaseId/receive` | A; add stock |
| `POST` | `/api/branches/:branchId/purchases/:purchaseId/cancel` | A; allowed before receipt |
| `GET` | `/api/branches/:branchId/inventory` | A; S receives POS availability only |
| `GET` | `/api/branches/:branchId/inventory/movements` | A |
| `GET, POST` | `/api/branches/:branchId/inventory/adjustments` | A |
| `GET` | `/api/branches/:branchId/inventory/adjustments/:adjustmentId` | A |
| `POST` | `/api/branches/:branchId/inventory/adjustments/:adjustmentId/post` | A; change stock |

### Reports and settings

| Method | API path | Access |
| --- | --- | --- |
| `GET` | `/api/branches/:branchId/reports/:reportType` | A |
| `GET` | `/api/reports/consolidated/:reportType` | A |
| `GET, PUT` | `/api/admin/settings/:section` | A |
| `GET` | `/api/admin/audit-log` | A |

Allowed `reportType` values are `sales`, `purchases`, `inventory`, `profit`,
`customers`, and `suppliers`.

## Core data entities

| Entity | Important fields and constraints |
| --- | --- |
| `users` | id, name, email/username unique, password_hash, role, active |
| `branches` | id, code unique, name, address, phone, receipt_header, active |
| `user_branches` | user_id + branch_id unique |
| `categories` | id, name unique, active |
| `units` | id, name, symbol unique, decimal_allowed, active |
| `products` | id, name, sku unique, barcode unique nullable, category_id, unit_id, purchase_price, selling_price, minimum_stock, image_url, active |
| `inventory_balances` | branch_id + product_id unique, quantity, average_cost, version |
| `customers` | id, code unique, name, phone, email, address, active |
| `suppliers` | id, code unique, name, phone, email, address, active |
| `purchases` | id, branch_id, supplier_id, reference unique, status, ordered_at, received_at, subtotal, discount, total, notes, created_by |
| `purchase_items` | purchase_id, product_id, quantity, unit_cost, discount, line_total |
| `sales` | id, branch_id, customer_id nullable, reference unique, status, subtotal, discount, total, completed_at, created_by |
| `sale_items` | sale_id, product_id, quantity, unit_price, discount, net_total, unit_cost, cogs |
| `payments` | sale_id, method, amount, external_reference nullable, received_at |
| `returns` | id, branch_id, sale_id, reference unique, refund_method, refund_total, completed_at, created_by |
| `return_items` | return_id, sale_item_id, quantity, refund_total, unit_cost, cogs_reversal, restockable |
| `stock_movements` | id, branch_id, product_id, type, signed_quantity, unit_cost, source_type, source_id, reference, occurred_at, created_by |
| `stock_adjustments` | id, branch_id, reference unique, reason_type, status, notes, posted_at, created_by |
| `stock_adjustment_items` | adjustment_id, product_id, system_quantity, counted_quantity, difference, unit_cost |
| `document_sequences` | branch_id + document_type + year unique, next_number |
| `settings` | section + key unique, value |
| `audit_logs` | actor_id, branch_id nullable, action, entity_type, entity_id, before_json, after_json, occurred_at |

## Required enum values

| Type | Values |
| --- | --- |
| Role | `ADMIN`, `SALESPERSON` |
| Purchase status | `DRAFT`, `CONFIRMED`, `RECEIVED`, `CANCELLED` |
| Sale status | `DRAFT`, `COMPLETED`, `PARTIALLY_RETURNED`, `RETURNED`, `CANCELLED` |
| Adjustment status | `DRAFT`, `POSTED`, `CANCELLED` |
| Payment method | `CASH`, `BANK_TRANSFER`, `CARD`, `QR` |
| Adjustment reason | `DAMAGE`, `LOSS`, `EXPIRY`, `COUNT_CORRECTION`, `OTHER` |
| Movement type | `PURCHASE_RECEIPT`, `SALE`, `CUSTOMER_RETURN`, `DAMAGE`, `LOSS`, `EXPIRY`, `POSITIVE_ADJUSTMENT`, `NEGATIVE_ADJUSTMENT`, `REVERSAL` |

## Stock transaction contract

All stock-changing commands must:

1. Start a database transaction.
2. Lock the relevant `inventory_balances` rows in a stable product-ID order.
3. Re-read the latest quantities and costs.
4. Validate status, authorization, branch, quantities, and idempotency.
5. Calculate all document totals on the server.
6. Insert immutable stock movements.
7. Update inventory balances.
8. Update the source document status.
9. Write an audit log.
10. Commit once; roll back everything on failure.

## Report formulas

- Gross sales = total of completed sales before returns.
- Sales returns = total completed refunds.
- Net sales revenue = gross sales − sales returns.
- COGS = completed sale-item COGS − returned-item COGS reversal.
- Gross profit = net sales revenue − COGS.
- Current stock value = quantity on hand × current branch average cost.
- Low stock = quantity on hand ≤ product minimum stock.

## Required indexes

- `inventory_balances(branch_id, product_id)` unique
- `stock_movements(branch_id, product_id, occurred_at)`
- `sales(branch_id, completed_at, status)`
- `sales(created_by, branch_id, completed_at)`
- `purchases(branch_id, received_at, status)`
- `returns(branch_id, completed_at)`
- Unique indexes for document references, product SKU, optional non-empty barcode,
  branch code, and user login

