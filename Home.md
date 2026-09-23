# Welcome to the the-chuckle-canvas wiki!

## Roadmap

### Phase 1: Core Commerce Engine (Issues 1–4)
Objective: Close the loop from storefront browsing to authoritative checkout sessions.

Sprint 1.1: Catalog & Query Foundation (Issue 1)

Database Layer: Implement packages/db/src/queries/products.ts with getCatalogProducts(), resolving base variants, starting prices, and active publication flags.

API & Route Handler: Deploy GET /api/products with pagination, category filtering, and sorting (price-asc, newest).

Storefront UI: Build ProductGrid.tsx, ProductCard.tsx, and apps/web/src/app/(store)/products/page.tsx with responsive image rendering and zero cumulative layout shift (CLS).

Sprint 1.2: Dynamic PDP & Matrix Resolution (Issue 2)

Variant Matrix: Construct VariantSelector.tsx to handle dynamic SKU combinations (e.g., Size × Color), disabling unavailable or zero-stock combinations.

Image Swapping: Wire ProductGallery.tsx to switch the primary view when an active variant provides a distinct imageUrl.

Route: Complete apps/web/src/app/(store)/products/[slug]/page.tsx with dynamic SEO metadata generation.

Sprint 1.3: Cart State & Interaction Drawer (Issue 3)

Store Layer: Build useCartStore.ts utilizing Zustand with persist middleware configured for localStorage.

UI Drawer: Build CartDrawer.tsx and CartItemRow.tsx featuring live quantity adjustments, line-item deletions, and subtotal calculation.

Trigger: Mount AddToCartButton.tsx on the PDP to dispatch items and open the drawer without page refresh.

Sprint 1.4: Stripe Checkout & Webhooks (Issue 4)

Session Endpoint: Implement POST /api/checkout/session with server-side price lookup (bypassing client-submitted totals) and line-item construction.

Stripe Webhook Handler: Deploy POST /api/webhooks/stripe with raw signature validation (STRIPE_WEBHOOK_SECRET) to intercept checkout.session.completed.

Order Persistence: Record order headers and line items via packages/db/src/mutations/orders.ts.

Phase 2: Supply Chain & Print-on-Demand (POD) Automation
Objective: Automate post-purchase fulfillment pipelines directly to your POD provider (e.g., Printify API).

Sprint 2.1: Fulfillment Provider Adapter

Client Contract: Create packages/fulfillment/src/client.ts with standard endpoints for order creation, inventory sync, and tracking webhooks.

Variant Mapping: Establish a database table/lookup mapping internal store SKUs directly to supplier blueprint and provider variant IDs.

Sprint 2.2: Order Dispatch Trigger

Automated Dispatch: Hook the order fulfillment trigger into the Stripe webhook receiver upon verified payment.

Pre-Press Asset Verification: Ensure automated line-item payloads pass 300 DPI print-ready production assets rather than web-optimized thumbnails.   
Infosys - Net Web Dev - Resume
+ 1

Sprint 2.3: Shipping & Tracking Callbacks

Provider Webhook: Expose POST /api/webhooks/fulfillment to catch shipment events and tracking IDs.

Customer Notification: Integrate transactional email triggers (e.g., Resend or SendGrid) to send order confirmation and dispatch notices with live tracking links.

Phase 3: Administrative Control & Catalog Operations
Objective: Remove raw database/file manipulation for day-to-day inventory and order oversight.

Sprint 3.1: Admin Authentication & Layout

Set up secure role-based access for an internal route group apps/web/src/app/(admin)/admin.

Sprint 3.2: Product & Inventory Management

Interface to publish/unpublish products, adjust variant prices, and manually override stock availability.

Sprint 3.3: Order Monitoring & Exception Handling

Dashboard view of recent transactions, Stripe payment IDs, POD fulfillment status, and failed webhook retries.

Phase 4: Production Hardening, Compliance & Launch
Objective: Final performance, accessibility, and zero-defect deployment validation.

Sprint 4.1: Technical SEO & OpenGraph Pipeline

Automated sitemap generator (/sitemap.xml) and dynamic robots.txt.

Dynamic OpenGraph image generation (/api/og) for social sharing on Twitter/X, Facebook, and Pinterest.

Sprint 4.2: WCAG Accessibility & Core Web Vitals Audit

Run automated audits (axe-core/Lighthouse) to guarantee zero contrast, landmark, or label violations (WCAG 2.1 AA).   
Infosys - Net Web Dev - Resume
+ 1

Audit keyboard focus management across the mobile navigation, variant matrix, and cart slide-over drawer.

Sprint 4.3: End-to-End Regression & Staging Deployment

Execute end-to-end test purchases using Stripe test clocks and verify mock POD order generation.

Configure environment production keys (STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, POD production tokens, database connection pool tuning).