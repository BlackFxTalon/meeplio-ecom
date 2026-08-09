# Board Game Store

A storefront domain for discovering board games, assembling a cart, and placing demonstrational orders. The MVP models a coherent purchasing journey without operating as a real-money retail business.

## Language

**Game**:
One sellable boxed edition or localization of a board game, with its own Catalog content, price, and Stock. A different edition is a different Game; the MVP has no variants within a Game.
_Avoid_: Product, item, SKU, title

**Catalog**:
The collection of Games that visitors can discover, search, and filter.
_Avoid_: Assortment, inventory

**Category**:
A controlled classification describing a Game's theme or broad genre, such as strategy, adventure, or family.
_Avoid_: Mechanic, free-form tag

**Mechanic**:
A controlled classification describing how a Game is played, such as drafting, area control, or cooperative play.
_Avoid_: Category, genre, free-form tag

**Publisher**:
The organization that publishes one or more Games represented in the Catalog.
_Avoid_: Brand, manufacturer

**Account**:
A registered identity that can authenticate and carry one or more roles. Public registration creates an Account with the Customer role; Administrator access is assigned separately.
_Avoid_: User, login

**Guest**:
A visitor who has not authenticated and may browse the Catalog and assemble a Cart.
_Avoid_: Anonymous user

**Customer**:
The Account role that owns a profile, Cart, and Orders and may complete Checkout.
_Avoid_: User, client, buyer

**Administrator**:
The privileged Account role that operates the Catalog, Stock, and Order status workflow without owning Customer credentials or impersonating a Customer.
_Avoid_: Admin user, manager

**Cart**:
A mutable selection of Games and quantities that has not yet been committed as an Order.
_Avoid_: Basket, draft order

**Checkout**:
The Customer-confirmed process that validates a Cart and attempts to turn it into an Order at the current price and Stock.
_Avoid_: Purchase, payment

**Order**:
A Customer's confirmed request created by Checkout and tracked through an explicit status lifecycle.
_Avoid_: Purchase, transaction

**Payment**:
An attempt to settle the amount due on an Order. The MVP records simulated outcomes and never handles real payment credentials.
_Avoid_: Transaction, charge

**Stock Reservation**:
A time-limited claim on a Game quantity for an Order awaiting Payment. Reserved quantity is unavailable to other Carts until the Payment succeeds or the reservation is released.
_Avoid_: Hold, lock

**Stock**:
The quantity state for a Game: on-hand quantity physically represented by the demo store, quantity reserved by unpaid Orders, and available quantity (`on-hand - reserved`) that may be added to new Orders. No warehouse or location dimension exists.
_Avoid_: Inventory, warehouse balance

**Stock Adjustment**:
An append-only, reasoned change to a Game's on-hand Stock made by an Administrator.
_Avoid_: Stock edit, balance overwrite
