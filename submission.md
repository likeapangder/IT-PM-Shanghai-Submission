# E-Commerce System MVP Design & Basic Technical Understanding

---

## Table of Contents

1. [User Roles & Core Scenarios](#1-user-roles--core-scenarios)
2. [MVP Feature List & Priority](#2-mvp-feature-list--priority)
3. [Core Process Design](#3-core-process-design)
4. [Simplified PRD — Product Detail Page](#4-simplified-prd--product-detail-page)
5. [API Understanding Answers](#5-api-understanding-answers)
6. [Code Logic Reading Answers](#6-code-logic-reading-answers)
7. [Order Status Understanding Answers](#7-order-status-understanding-answers)
8. [Bug / Exception Analysis Answers](#8-bug--exception-analysis-answers)
9. [Core Metrics Design](#9-core-metrics-design)

---

# Part 1: Product Design

---

## 1. User Roles & Core Scenarios

### Role Definitions

| Role | Goal | Core Scenarios |
|------|------|---------------|
| **Customer** | Find the right product and complete a purchase with minimal friction | Browse categories, search, view product details. Add items to a persistent cart and adjust quantities. Submit orders and complete payment. Track order status and shipment. Cancel orders or request refunds when needed. |
| **Operations Staff** | Ensure products are accurately listed and orders are fulfilled efficiently | Create and publish product listings with SKU variants, pricing, and stock levels. Review incoming orders, arrange shipment with tracking info. Process cancellation and refund requests. Monitor inventory to prevent stockouts. |
| **Platform Admin** | Maintain system integrity and resolve what automation can't | Manage staff accounts and permissions. Intervene in abnormal orders (fraud, disputes, stuck refunds). Manually trigger refunds or cancellations. Monitor platform-level metrics (GMV, conversion, payment success rate). |

### Roles Mapped to Transaction Flow

| Flow Step | Customer | Ops Staff | System |
|-----------|----------|-----------|--------|
| Browse | Views products, searches | — | Serves product list |
| Cart | Adds/removes items, adjusts qty | — | Validates stock, persists cart |
| Order | Submits order | — | Creates order, reserves stock |
| Pay | Completes payment | — | Verifies callback, marks PAID |
| Ship | Waits, tracks status | Enters tracking, ships | Notifies customer |
| Receive | Confirms receipt | — | Auto-confirms after N days |
| Cancel/Refund | Requests cancellation or refund | Approves/rejects, processes | Initiates refund via gateway |

### Key Cross-Role Conflict

**Cancel vs. Ship race condition**: A customer clicks "Cancel" at the same moment Operations Staff clicks "Ship." Both actions are valid from each role's perspective, but the system can only honour one. Thus, whoever writes first wins, and the second action is rejected with a clear message.

### Permission Matrix (MVP)

| Capability | Customer | Ops Staff | Admin |
|-----------|----------|-----------|-------|
| Browse & purchase products | Yes | No | No |
| Manage own orders | Yes | No | No |
| Create/edit products | No | Yes | Yes |
| Manage inventory | No | Yes | Yes |
| Process orders & shipments | No | Yes | Yes |
| Handle refunds | No | Yes | Yes |
| Manage user accounts | No | No | Yes |
| View platform analytics | No | Limited | Full |
| Configure system settings | No | No | Yes |

---

## 2. MVP Feature List & Priority

### Priority Framework

| Priority | Meaning | The test |
|----------|---------|----------|
| **P0** | Must-have | Remove it — does the core transaction flow break? |
| **P1** | Should-have | The flow works, but users suffer or support costs spike |
| **P2** | Nice-to-have | No one suffers at launch scale |

### Customer-Facing Features

| Feature | Priority | Justification |
|---------|----------|---------------|
| **Product List** | P0 | The core goal for customers is to find and buy products. A product list is the entry point — without it, there's nothing to browse. |
| **Product Detail Page** | P0 | Customers need price, specs, stock, and images to make a purchase decision. Without this page, there's nothing to add to cart. |
| **Shopping Cart** | P0 | Shopping is a session where customers browse, add, and think. Without a cart the flow breaks — there's no way to collect items before checkout. |
| **Submit Order** | P0 | The conversion step that turns a cart into a commitment. Without it, the order cannot be created. |
| **Payment** | P0 | The most crucial step to complete the transaction. No payment = no revenue. |
| **Login / Registration** | P1 | The core flow doesn't break without login — guest checkout with optional post-purchase registration reduces friction. Cart persists via local storage for guests. |
| **Product Search / Category Filter** | P1 | If the MVP launches with 20–50 products, customers can scroll the listing. If the catalogue exceeds 100 SKUs at launch, promote to P0. |
| **Order List / Order Detail** | P1 | P1 by strict transaction-flow logic, but customers will be anxious if order records are not visible post-purchase. The support cost of not having it outweighs the build cost — push hard to include in V1.0. |
| **Cancel Order / Refund** | P1 | P1 in the system, but we must have a manual process documented for Ops Staff on day one. Without any cancellation path, customers will dispute charges via their bank, which costs more. |
| **Coupons** | P2 | A marketing and retention tool. Not required for the basic transaction to work. Adds complexity (validation rules, stacking logic) that isn't justified until post-launch when we have traffic to optimize. |

### Admin / Operations Features

| Feature | Priority | Justification |
|---------|----------|---------------|
| **Product Management** | P0 | Without the ability to create products with names, prices, images, and descriptions, there is nothing for customers to browse or buy. |
| **SKU / Inventory Management** | P0 | P0 as a capability — Ops must set stock levels per SKU to prevent overselling. A full inventory module with low-stock alerts and batch updates is P1. |
| **Order Management** | P0 | Ops Staff must view and process incoming orders. Without this, orders stay at PAID and nothing ships. Also feeds the customer-facing Order Detail (P1). |
| **Shipment Management** | P0 | P0 as functionality embedded in Order Management — a "Mark as Shipped" button + tracking number field. A dedicated module with logistics provider integration is P1. |
| **User Management** | P1 | At launch with 2-3 staff, pre-created accounts with identical permissions are sufficient. Role-based access control becomes necessary when the team grows. |
| **Data Dashboard** | P1 | P1 as a basic reporting capability — a shared spreadsheet or simple SQL queries to track GMV, order count, and payment success rate. P2 as a built-in dashboard UI.|

### Capability vs. Module

To keep the MVP lean, several Admin features are built as **bare-bones capabilities** first, before evolving into **dedicated modules** in later iterations. This phasing applies across different priority levels:

| Feature | Lean Capability | Dedicated Module |
|---------|-----------------|------------------|
| **SKU / Inventory** | **(P0)** Set stock per SKU, decrement on sale | **(P1)** Low-stock alerts, batch import, warehouse sync |
| **Shipment** | **(P0)** "Mark Shipped" button + tracking field | **(P1)** Logistics API integration, auto-labels, multi-package |
| **Data Dashboard** | **(P1)** SQL queries / shared spreadsheet | **(P2)** Built-in UI with charts, alerts, real-time panel |

This pattern keeps the MVP lean while acknowledging that each area will need a full module post-launch.

### Release Sequence

- **V1.0 (P0)**: Core transaction flow — product list/detail, cart, order, payment, product management, order management with embedded shipment
- **V1.1 (P1)**: Reduce support costs — login, order history, search, cancel/refund, user management, basic reporting
- **V2.0 (P2)**: Growth tools — coupons, built-in data dashboard

### Core Transaction Flow (P0 Critical Path)

```
Browse Products → Add to Cart / Buy Now → Submit Order → Pay → Ship → Complete Order
```

Every P0 feature directly supports a step in this flow. If any P0 feature is missing, the flow breaks.

---

## 3. Core Process Design

*Two processes selected: (1) Customer Order & Payment, (4) Order Cancellation.*

### Process 1: Customer Order & Payment

#### Normal Flow

```
Customer has items in cart → clicks "Checkout"
  → System re-validates against backend:
      - Are all selected products still ON_SALE?
      - Is stock still sufficient for requested quantities?
      - Fetch current prices (not cart cache)
  → If validation passes, show Order Confirmation page:
      - Product details, quantities, current prices
      - Customer fills in: name, phone, shipping address
  → Customer clicks "Pay Now"
  → System creates order (status: PENDING_PAYMENT)
  → Inventory is reserved for this order
  → 30-minute auto-cancel timer starts
  → Customer is redirected to the payment gateway's page
  → Customer enters payment information on the gateway's page
  → Payment succeeds:
      - Gateway sends a webhook callback to our server
      - System verifies the callback (signature, amount, order ID match)
      - System marks order as PAID
      - Customer is redirected back to the app
  → Customer sees "Order placed successfully"
```

#### Exception Scenarios

| Exception | When | System | Customer Sees |
|-----------|------|--------|---------------|
| **Insufficient inventory** | Customer clicks "Pay Now" but stock ran out since page load | Block order creation. No order record, no status change. | "Sorry, this item is out of stock." + "Notify Me" button for email restock alerts. |
| **Payment failure** | Gateway returns failure (declined card, insufficient funds) | Order stays PENDING_PAYMENT. Inventory remains reserved. 30-min timer continues. Allow retry up to 3 times. | "Payment failed — please try again or use a different payment method." Retry button + change payment method option + countdown timer. |
| **Payment timeout** | 30 minutes pass with no successful payment | Auto-cancel order. Release reserved inventory. Notify customer via email/SMS. | "Your payment window has expired. Please repurchase your item." |
| **Product taken off sale** | Product set to OFF_SALE by Ops since it was added to cart | Block order creation for that item. Do not reserve inventory. Grey out item in cart. If other cart items are valid, allow checkout with those. | "This product is no longer available." Greyed-out item. Can proceed with remaining valid items. |
| **Price changed** | Product price updated by Ops since customer added it to cart | Re-fetch current price at checkout. Display updated price on confirmation page. | "Price has been updated to ¥X.XX." Customer decides whether to proceed at the new price. |

#### Status Changes (this process only)

```
(none) → PENDING_PAYMENT    (order created, inventory reserved)
PENDING_PAYMENT → PAID      (webhook callback verified)
PENDING_PAYMENT → CANCELLED (30-min timeout or customer cancels before paying)
```

### Process 2: Order Cancellation

#### Normal Flow — Unpaid Order (PENDING_PAYMENT)

```
Customer opens order detail → clicks "Cancel Order"
  → System shows confirmation dialog: "Are you sure you want to cancel this order?"
  → Customer confirms
  → System checks order status is still PENDING_PAYMENT
  → Order status changes to CANCELLED (instant)
  → Reserved inventory is released
  → Customer sees "Order cancelled successfully"
```

#### Normal Flow — Paid Order (PAID, not yet shipped)

```
Customer opens order detail → clicks "Cancel Order"
  → System shows confirmation dialog:
      "Are you sure? A refund will be issued to your original payment method."
  → Customer confirms
  → System checks order status is still PAID
  → Order status changes to REFUNDING
  → System initiates refund via payment gateway
  → Refund is processed by gateway
  → Order status changes to REFUNDED
  → Reserved inventory is released
  → Customer sees "Refund complete"
```

#### Exception Scenarios

| Exception | When | System | Customer Sees |
|-----------|------|--------|---------------|
| **Refund fails** | Payment gateway returns an error during refund processing | System retries automatically up to 3 times. Order stays in REFUNDING status. If all retries fail, alert Platform Admin for manual intervention. | During retries: "Refund in progress." After all retries fail: "Refund could not be processed. Our team has been notified." + "Submit Support Ticket" button. |
| **Cancel-vs-ship race condition** | Customer clicks "Cancel" at the same moment Ops Staff clicks "Ship" | Optimistic locking on order status. Whoever writes first wins. If Ops shipped first (status already changed to SHIPPED), the cancel request is rejected. | "This order has already been shipped and cannot be cancelled." |
| **Cancel on a shipped order** | Customer attempts to cancel an order that is already SHIPPED or COMPLETED | Reject cancellation. | "Your order has been shipped. Please submit a return request after receiving the package." (Return flow is out of MVP scope.) |
| **Partial cancellation** | Customer wants to cancel one item from a multi-item order | Not supported in MVP. Customer must cancel the entire order and re-place it without the unwanted item. | "To remove an item, please cancel this order and place a new one." (Partial cancellation is a P2 feature.) |

#### Status Changes (this process only)

```
PENDING_PAYMENT → CANCELLED   (customer cancels unpaid order; inventory released instantly)
PAID → REFUNDING              (customer cancels paid order; refund initiated)
REFUNDING → REFUNDED          (refund processed successfully; inventory released)
```

---

## 4. Simplified PRD — Product Detail Page

### Feature Background

The core flow of the e-commerce platform is Browse → Add to Cart → Submit → Pay → Ship → Complete. The foundation is Browse, and the Product Detail Page (PDP) is where browsing converts into intent. It is the decision point — the page where a customer determines whether to commit (add to cart / buy now) or leave.

### User Goal

Evaluate whether this product meets my needs so I can decide to add it to my cart or purchase it immediately.

### Page Fields

| Group | Fields |
|-------|--------|
| **Basic Product Info** | Product name, description, product images, shipping origin |
| **Pricing** | Original price, sale price (if applicable) |
| **SKU Selection & Stock** | Size, color (variant selectors), stock availability indicator |
| **Social Proof** | Rating, reviews, total sales count |

### Buttons

- **Add to Cart** — adds the selected SKU and quantity to the shopping cart. Customer stays on the PDP.
- **Buy Now** — adds the selected SKU and quantity and takes the customer directly to checkout.

### Business Rules

| When... | What Changes |
|---------|-------------|
| **Page loads** | Auto-select the first available SKU. Default quantity = 1. Display sale price (original price shown in grey strikethrough if different). |
| **Customer selects a different SKU** | Price updates to the selected SKU's price. Stock display updates to the selected SKU's available quantity. |
| **Customer changes quantity** | System checks quantity against stock. If qty > stock, cap at maximum available and show "Only X left in stock." |
| **Customer clicks "Add to Cart"** | Selected SKU + quantity is added to the cart. Customer stays on the PDP. Inventory is NOT reserved. |
| **Customer clicks "Buy Now"** | Selected SKU + quantity is taken to the checkout page. Customer is redirected to the checkout page. Inventory is NOT reserved until order is created. |
| **Selected SKU is out of stock** | SKU option is visible but disabled. Both "Add to Cart" and "Buy Now" buttons are disabled. |
| **Product is OFF_SALE** | Page displays product info as read-only. All SKU options are disabled. Both "Add to Cart" and "Buy Now" buttons are disabled. Message: "This product is currently unavailable." |

### Error Messages

| Scenario | What the Customer Sees |
|----------|----------------------|
| Selected SKU is out of stock | SKU option is visible but disabled. Text reads "Out of Stock." Add to Cart and Buy Now buttons are disabled. |
| All SKUs are out of stock | All SKU options are disabled. Text reads "Out of Stock." Add to Cart and Buy Now buttons are disabled. |
| Stock runs out while customer is browsing | The stock indicator updates to "Out of Stock." Buttons become disabled. |

### Acceptance Criteria

#### Page Load & Display

| # | Given | When | Then |
|---|-------|------|------|
| AC-1 | Product status is ON_SALE with multiple SKUs | Customer opens the PDP | The first available SKU is auto-selected. Default quantity = 1. Product name, description, images, shipping origin, rating, reviews, and total sales count are displayed. |
| AC-2 | Product has both an original price and a sale price | Customer opens the PDP | Sale price is displayed prominently. Original price is shown with grey strikethrough. |
| AC-3 | Product has only one price (no discount) | Customer opens the PDP | Single price is displayed. No strikethrough is shown. |

#### SKU Selection & Stock

| # | Given | When | Then |
|---|-------|------|------|
| AC-4 | Product has multiple SKUs (e.g., White, Black) | Customer selects a different SKU | Price updates to the selected SKU's price. Stock display updates to the selected SKU's available quantity. |
| AC-5 | A specific SKU has 0 stock | Customer views the SKU options | That SKU option is visible but disabled (greyed out). Text reads "Out of Stock." |
| AC-6 | All SKUs have 0 stock | Customer views the PDP | All SKU options are disabled. "Out of Stock" text is displayed. Both "Add to Cart" and "Buy Now" buttons are disabled. |

#### Quantity Selection

| # | Given | When | Then |
|---|-------|------|------|
| AC-7 | Selected SKU has stock = 10 | Customer sets quantity to 10 | Quantity is accepted. Buttons remain enabled. |
| AC-8 | Selected SKU has stock = 5 | Customer attempts to set quantity to 8 | Quantity is capped at 5. Message shown: "Only 5 left in stock." |
| AC-9 | Selected SKU has stock = 0 | Customer views the quantity selector | Quantity cannot be increased. "Add to Cart" and "Buy Now" buttons are disabled. |

#### Add to Cart

| # | Given | When | Then |
|---|-------|------|------|
| AC-10 | SKU is selected, quantity is valid, stock > 0 | Customer clicks "Add to Cart" | Selected SKU + quantity is added to the cart. Customer stays on the PDP. A success indicator is shown (e.g., cart badge updates). Inventory is NOT reserved. |
| AC-11 | SKU is out of stock | Customer views the page | "Add to Cart" button is disabled and cannot be clicked. |

#### Buy Now

| # | Given | When | Then |
|---|-------|------|------|
| AC-12 | SKU is selected, quantity is valid, stock > 0 | Customer clicks "Buy Now" | Customer is redirected to the checkout page with the selected SKU + quantity. Inventory is NOT reserved until order is created. |
| AC-13 | SKU is out of stock | Customer views the page | "Buy Now" button is disabled and cannot be clicked. |

#### Real-Time Stock Update

| # | Given | When | Then |
|---|-------|------|------|
| AC-14 | Customer is browsing the PDP | Stock runs out while the page is open (e.g., another customer purchased the last unit) | Stock indicator updates to "Out of Stock." Both "Add to Cart" and "Buy Now" buttons become disabled. |

#### Product Unavailable (OFF_SALE)

| # | Given | When | Then |
|---|-------|------|------|
| AC-15 | Product status is OFF_SALE | Customer navigates to the PDP (e.g., via a saved link or search engine cache) | Product info is displayed as read-only. All SKU options are disabled. "Add to Cart" and "Buy Now" buttons are disabled. Message shown: "This product is currently unavailable." |

---

# Part 2: Code / Technical Understanding

---

## 5. API Understanding Answers

The engineering team provides the following API response for a product detail page:

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "productId": 10001,
    "productName": "Bluetooth Earphones",
    "status": "ON_SALE",
    "price": 19900,
    "originalPrice": 29900,
    "stock": 25,
    "salesCount": 132,
    "images": ["https://example.com/product/10001/main.jpg"],
    "skuList": [
      { "skuId": 20001, "skuName": "White", "price": 19900, "stock": 10 },
      { "skuId": 20002, "skuName": "Black", "price": 20900, "stock": 15 }
    ]
  }
}
```

### Q1. What information can be displayed on the product detail page?

- **Product name**: "Bluetooth Earphones"
- **Product images**: Carousel/gallery from `images` array
- **Current selling price**: Derived from `price` or the selected SKU's price
- **Original price**: Shown with strike-through (from `originalPrice`) to indicate discount
- **Stock availability**: From `stock` or the selected SKU's `stock`
- **Sales count**: "132 sold" — serves as social proof
- **Product status**: Used internally to determine if "Buy Now" is enabled
- **SKU selector**: Let the customer choose between "White" and "Black"

> **Note:** Several fields defined in the PDP PRD (shipping origin, rating, reviews) are not present in this API response. See Q6 for the full list of missing fields.

### Q2. How should price 19900 be displayed to users?

The price is stored in **cents** (the smallest currency unit) to avoid floating-point precision issues.

> **¥199.00**

Calculation: `19900 / 100 = 199.00`. Always divide by 100 and format with two decimal places.

### Q3. If status = OFF_SALE, how should the page handle this product?

- Display product information normally (name, images, description) so the page is not blank.
- **Disable** the "Add to Cart" and "Buy Now" buttons.
- Show a clear notice: "This product is currently unavailable" or "Sold out."
- Optionally offer a "Notify me when available" button.

### Q4. If the total product stock is 0, how should the purchase button be displayed?

- The "Buy Now" and "Add to Cart" buttons should be **greyed out / disabled**.
- Show text: "Out of Stock."
- Optionally show "Notify me when restocked."
- Note: even if total stock = 0, the product could still have status ON_SALE (it just ran out). The system should check **both** status and stock.

### Q5. If the user selects the Black SKU, how should the displayed price and inventory change?

- **Price** updates from ¥199.00 to **¥209.00** (20900 / 100).
- **Stock** updates from the default display to **15 units**.
- The original price (¥299.00) stays the same since it is at the product level.
- However, ideally `originalPrice` should also exist at the SKU level — different variants may have different original prices. This is another candidate for Q6 (missing fields).
- The discount badge could update: "Save ¥90.00" instead of "Save ¥100.00."

### Q6. What fields are missing from this API response?

| Missing Field | Why It's Needed |
|---------------|----------------|
| `productDescription` / `details` | Customers need detailed specs, materials, and features to make a purchase decision. |
| `categoryId` / `categoryName` | Needed for breadcrumb navigation and related product recommendations. |
| `shippingInfo` (shipping fee, estimated delivery time) | Customers want to know delivery cost and timeline before buying. This significantly impacts conversion. |
| `reviews` / `averageRating` / `reviewCount` | Ratings and reviews are a top factor in purchase decisions. Even if loaded via a separate API, the average rating and count should appear on this page. |
| `createdAt` / `updatedAt` | Helps the frontend decide whether to show a "New" badge and helps with cache invalidation. |

---

## 6. Code Logic Reading Answers

### The Function

```javascript
function canSubmitOrder(productStatus, skuStock, buyCount) {
  if (productStatus !== 'ON_SALE') {
    return { canSubmit: false, reason: 'Product is off sale' };
  }
  if (skuStock <= 0) {
    return { canSubmit: false, reason: 'Insufficient inventory' };
  }
  if (buyCount > skuStock) {
    return { canSubmit: false, reason: 'Purchase quantity exceeds available inventory' };
  }
  return { canSubmit: true, reason: '' };
}
```

### Q1. What is this function mainly used to determine?

This function determines **whether a customer is allowed to submit an order**. It acts as a pre-submission validation gate that checks three business conditions in sequence: is the product still on sale, is there any stock left, and does the requested quantity fit within available stock.

### Q2. Under what conditions can the user NOT submit the order?

1. The product status is not `ON_SALE` (e.g., OFF_SALE, DELETED, DRAFT) — "Product is off sale."
2. The selected SKU's stock is 0 or negative — "Insufficient inventory."
3. The requested purchase quantity exceeds available stock — "Purchase quantity exceeds available inventory."

### Q3. If productStatus = 'ON_SALE', skuStock = 3, and buyCount = 5, what result?

```json
{ "canSubmit": false, "reason": "Purchase quantity exceeds available inventory" }
```

Walk-through: First check passes (status is ON_SALE). Second check passes (skuStock 3 > 0). Third check fails (buyCount 5 > skuStock 3). Returns cannot submit.

### Q4. What additional checks should be added?

| Check | Reason (Aligned with MVP Strategy) |
|-------|------------------------------------|
| **Contact & Address Validation** | Since the MVP supports **guest checkout** (Login is P1), we do *not* check login status. Instead, we validate that a phone/email and shipping address are provided so we can fulfill the order. |
| **buyCount Validity (Data Type)** | Prevent logic bugs by ensuring `buyCount` is a strictly positive integer (> 0, no decimals, no negative values). |
| **Price Verification** | As defined in the checkout PRD, the system must fetch the current backend price. If it differs from the cart cache, submission halts until the customer accepts the new price. |
| **Transaction Quantity Limit** | The prompt suggests "purchase limit per user," but with guest checkout, user-level tracking is unreliable. A better MVP check is a max quantity *per transaction* (e.g., cap at 50 units) to prevent inventory hoarding. |

---

## 7. Order Status Understanding Answers

### Defined Statuses

| Status | Display Name | Description |
|--------|-------------|-------------|
| PENDING_PAYMENT | Pending Payment | Order created, awaiting customer payment |
| PAID | Paid | Payment confirmed by gateway |
| SHIPPED | Shipped | Merchant has dispatched the order |
| COMPLETED | Completed | Customer confirmed receipt (or auto-confirmed) |
| CANCELLED | Cancelled | Order cancelled before fulfillment |
| REFUNDING | Refunding | Refund initiated, processing |
| REFUNDED | Refunded | Refund successfully completed |

### Q1. Initial status after order submission?

**PENDING_PAYMENT** — order created, payment not yet received.

### Q2. Status after payment success?

**PAID** — payment gateway confirms the transaction.

### Q3. Status after merchant ships?

**SHIPPED** — merchant enters tracking info and marks as shipped.

### Q4. Status if customer doesn't pay within the time limit?

**CANCELLED** — system auto-cancels after the payment window (e.g., 30 min). Reserved inventory is released.

### Q5. In which statuses can the customer request a refund?

- **PAID** — paid but not yet shipped; the only refund-eligible status in MVP.

Post-MVP, refunds could extend to:
- **SHIPPED** — customer may refuse delivery or request return after receiving.
- **COMPLETED** — within a return window (e.g., 7 days after delivery).

Not allowed in: PENDING_PAYMENT (cancel instead), CANCELLED, REFUNDING, REFUNDED.

### Q6. State Transition Diagram

```
                         ┌─────────────────┐
                         │ PENDING_PAYMENT  │
                         └────────┬────────┘
                                  │
                    ┌─────────────┼─────────────┐
                    │ payment     │ timeout /    │
                    │ success     │ user cancels │
                    ▼             ▼              │
               ┌────────┐   ┌───────────┐       │
               │  PAID  │   │ CANCELLED │       │
               └───┬────┘   └───────────┘       │
                   │                             │
          ┌────────┼────────────┐                │
          │ merchant            │ user requests  │
          │ ships               │ refund         │
          ▼                     ▼                │
     ┌─────────┐         ┌───────────┐          │
     │ SHIPPED │         │ REFUNDING │          │
     └────┬────┘         └─────┬─────┘          │
          │                    │                 │
          │ customer           │ refund          │
          │ confirms           │ processed       │
          │ receipt            ▼                 │
          ▼              ┌──────────┐            │
    ┌───────────┐        │ REFUNDED │            │
    │ COMPLETED │        └──────────┘            │
    └─────┬─────┘                                │
          │ user requests                        │
          │ return/refund                        │
          │ (within window)                      │
          ▼                                      │
    ┌───────────┐                                │
    │ REFUNDING │────────► REFUNDED              │
    └───────────┘                                │
```

### Key Transitions Summary

| From | To | Trigger |
|------|----|---------|
| PENDING_PAYMENT | PAID | Payment callback verified |
| PENDING_PAYMENT | CANCELLED | Timeout (30 min) or user cancels |
| PAID | SHIPPED | Merchant ships order |
| PAID | REFUNDING | User requests refund before shipment |
| SHIPPED | COMPLETED | Customer confirms receipt / auto-confirm after N days |
| COMPLETED | REFUNDING | User requests return within return window |
| REFUNDING | REFUNDED | Refund processed successfully |

---

## 8. Bug / Exception Analysis Answers

### Bug Report

**Issue**: A customer sees inventory = 1 on the product detail page, but when submitting the order, the system shows "Insufficient inventory."

### Possible Causes

#### Cause 1: Frontend cache / stale data

The product detail page loaded minutes ago and cached stock = 1. In the meantime, another customer purchased the last item. The displayed inventory is stale. The backend re-checks at order submission time and correctly rejects it.

**Investigation**: Check the timestamp of the last product detail API call vs. the order submission time. Compare `stock` in the API response with the actual DB value at submission time.

#### Cause 2: Race condition — another customer placed an order first

Two customers view the page when stock = 1. Customer A submits first and gets the item. Customer B submits second and is rejected.

**Investigation**: Query the order table for any orders placed for this SKU between when Customer B loaded the page and when they submitted. Check if inventory was deducted.

#### Cause 3: SKU-level vs. product-level inventory mismatch

The page might display the **product-level** total stock (= 1), but the selected SKU's stock is actually 0. The product stock could be the sum of all SKU stocks, and the last remaining unit belongs to a different SKU.

**Investigation**: Compare `product.stock` with the sum of `skuList[*].stock`. Check which SKU the customer selected and its individual stock.

#### Cause 4: Inventory reserved by unpaid orders

The system may have "reserved" the inventory for another customer's unpaid order. The backend counts reserved inventory as unavailable, but the product detail page shows total stock without subtracting reservations.

**Investigation**: Check the `reserved_stock` or pending orders table. See if there are PENDING_PAYMENT orders holding the last unit.

#### Cause 5: Stale shopping cart

The customer added the product to their cart hours or days ago when stock = 1. By the time they return and click "Submit Order," the inventory has already been purchased by someone else. Unlike Cause 1 (page cache), the staleness here originates from the **cart itself**, which may persist across sessions via local storage or database.

**Investigation**: Check when the cart item was added vs. when the order was submitted. Verify whether the cart-to-checkout flow re-validates inventory before order creation.

#### Cause 6: Data source mismatch (cache vs. database)

The product detail page reads from a cache (e.g., Redis) while the order submission API reads from the database. The cache has not been updated yet.

**Investigation**: Compare the Redis cached stock value with the database value. Check cache TTL and invalidation logic.

### Investigation Playbook

1. Pull the exact timeline: when did the customer load the page, and when did they click submit?
2. Query the order and inventory logs for this productId/skuId in that time window.
3. Compare the stock value from the product detail API response with the stock value at order submission.
4. Check if any other orders (paid or unpaid) consumed the inventory in between.
5. Check if the cart item was added long before submission and whether cart-to-checkout re-validates inventory.
6. Verify that the frontend is displaying the correct SKU's stock (not the aggregate product stock).
7. Review whether inventory reservation logic exists and if reserved stock is excluded from the displayed count.

### Recommendation

The backend validation is correct — it should always be the **source of truth**. The fix should focus on keeping the frontend display as accurate as possible:

- **Shorten cache TTL** for inventory data (e.g., 10 seconds instead of 5 minutes)
- **Use WebSocket / polling** for real-time stock updates on high-demand products
- **Show a clear error message** guiding the customer (e.g., "This item just sold out. Browse similar products.")
- **Display the selected SKU's stock**, not the aggregate product-level stock

---

# Part 3: Data and Metrics

---

## 9. Core Metrics Design

### Core Metrics

| # | Metric | Definition | Why It Matters |
|---|--------|-----------|---------------|
| 1 | **GMV (Gross Merchandise Value)** | Total value of all paid orders in a given period | The top-line revenue indicator. Shows overall business health and growth trajectory. |
| 2 | **Order Conversion Rate** | Orders submitted / Product detail page views | Measures how effectively the purchase funnel converts browsers into buyers. A drop signals UX or pricing issues. |
| 3 | **Payment Success Rate** | Paid orders / Submitted orders | Measures whether the payment flow is working smoothly. A low rate signals technical issues with the payment gateway or poor UX on the checkout page. |
| 4 | **Add-to-Cart Rate** | Users who add to cart / Users who view product detail | Measures product attractiveness and whether product pages provide enough information to drive action. |
| 5 | **Average Order Value (AOV)** | Total GMV / Number of paid orders | Indicates whether customers are buying more per transaction. Useful for evaluating cross-sell, bundle, and minimum-free-shipping strategies. |
| 6 | **Cart Abandonment Rate** | (Carts created - Orders submitted) / Carts created | Identifies friction between "I want this" and "I'll buy this." High abandonment points to checkout complexity, unexpected costs, or trust issues. |
| 7 | **Refund / Cancellation Rate** | (Cancelled + Refunded orders) / Total orders | Measures post-purchase satisfaction and operational quality. A rising rate may indicate product quality issues, inaccurate descriptions, or slow shipping. |
| 8 | **Inventory Turnover Rate** | Units sold / Average inventory in a period | Measures how efficiently inventory is being managed. Low turnover means capital is tied up in unsold stock; high turnover means healthy demand-supply balance. |

### North Star Metric

**GMV** — because it directly reflects whether customers are finding products, completing purchases, and the business is generating revenue. All other metrics feed into GMV.

#### Metric Hierarchy

```
                        GMV
                         │
            ┌────────────┼────────────┐
            │            │            │
      Order Volume      AOV     Payment Success Rate
            │
     ┌──────┼──────┐
     │      │      │
  Traffic  ATC   Conversion
  (views)  Rate    Rate
```

### Guardrail Metrics

These metrics should **not degrade** while optimizing the North Star:

| Guardrail | Threshold | Why |
|-----------|-----------|-----|
| Payment Success Rate | >= 95% | Below this signals system issues, not user behaviour |
| Refund/Cancellation Rate | <= 5% | Rising refunds indicate quality or trust problems |
| Page Load Time (P95) | < 3 seconds | Slow pages kill conversion |
| Order Error Rate | < 0.1% | System errors during checkout destroy trust |

### Recommended Dashboard Structure

#### Real-Time Panel
- GMV today (vs. same day last week)
- Orders today
- Payment success rate (last 1 hour)

#### Daily / Weekly Trends
- Conversion funnel: Page views → Add to cart → Submit order → Payment
- AOV trend
- Refund rate trend

#### Alerts

| Alert | Condition | Action |
|-------|-----------|--------|
| Payment failure spike | Payment success rate < 95% for 15 minutes | Page on-call engineer; check payment gateway status |
| Inventory stockout | Any top-20 product stock hits 0 | Notify operations team to restock |
| High refund rate | Refund rate > 5% over 24 hours | Investigate product quality or description accuracy |
| Cart abandonment spike | Cart abandonment rate > 80% for 24 hours | Review checkout flow for new bugs or UX issues |
