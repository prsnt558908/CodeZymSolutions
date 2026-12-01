# Design E-commerce System with Cart, Stock and Orders in Python

#### Problem Statement
[https://codezym.com/question/497-ecommerce-cart-stock-orders](https://codezym.com/question/497-ecommerce-cart-stock-orders)


## Core Idea

This problem is mostly careful bookkeeping of three things: **products**, **carts** and **orders**. The key is to let each object remember its own data, so every check is a quick lookup.

No design pattern is needed here. Three small classes (`Product`, `Order`, `User`), an `OrderStatus` enum and one main class `EKart` give the cleanest design.

The State and Command patterns look tempting, but for this problem they only add extra classes. We will see why near the end.

Two rules shape most of the code:

- A cart only **checks** stock, it never holds it. So `placeOrder()` must check the stock again.
- An order **saves its total** when it is placed. Later price changes affect cart totals, but never order totals.


## Simple Solution: One List for All Orders

The first idea that comes to mind is to keep products and carts in dictionaries and put every placed order into one big list. To find an order, we loop over that list.

```python
self.products = {}   # productId -> Product
self.carts = {}      # userId -> {productId: quantity}
self.allOrders = []  # every placed order

# Find an order by its id. Returns None if there is no such order.
def findOrder(self, orderId: str):
    for order in self.allOrders:
        if order.orderId == orderId:
            return order
    return None

def getOrders(self, userId: str) -> List[str]:
    result = []
    for order in self.allOrders:
        if order.userId == userId:
            result.append(f"{order.orderId},{order.status.value},{order.total}")
    return result
```

`placeOrder()` calls `findOrder()` to see if the order id is already used, and `cancelOrder()` calls it to find the order to cancel.


### Problems with this approach

- `placeOrder()`, `cancelOrder()` and `getOrders()` all loop over the orders of **every** user, even when we need just one order or one user's orders.

- Cancelled orders must stay in the list, because their ids stay used and `getOrders()` still shows them. So the list only grows, and every call keeps getting slower.


## Better Solution: Look Up Orders by Id and by User

We keep each order in two places:

- a dictionary `orders` from order id to order, for quick lookups in `placeOrder()` and `cancelOrder()`
- a list inside each user, for `getOrders()`

Both hold the **same** `Order` object. So when `cancelOrder()` changes the status, `getOrders()` sees it right away.

Each user now needs two things, a cart and a list of orders. So we group them in one `User` object.


### Classes and why we need them

**`Product`** stores `productId`, `price` and `stock`. When `addProduct()` gets an id that already exists, it replaces the price and adds the new stock to the old stock.

**`Order`** stores `orderId`, `userId`, `items`, `total` and `status`.

- `items` is a copy of the cart (product id to quantity). `cancelOrder()` needs it to put the stock back.
- `total` is saved once, when the order is placed. In Example 3, order `k1` keeps its total of `240` even after the mug price changes to `200`.
- `status` is a small `Enum` with two values: `PLACED` and `CANCELLED`.

**`User`** stores a `cart` dictionary (product id to quantity) and an `orders` list, in the order they were placed.

`getUser()` creates a user the first time it is asked for one, with an empty cart and no orders. So for a new user, `getCart()` and `getOrders()` return an empty list and `getCartTotal()` returns `0`.

**`EKart`** is the single entry point. It keeps `products`, `users` and `orders` in dictionaries for fast lookup by id.

We never remove anything from `orders`, not even after a cancel. A successful order id stays used forever, so this dictionary alone tells us if an id is taken. Failed orders are never added, so their ids stay free.


### Working with the cart

**`addToCart()`:** the product must exist, and the new cart quantity (old quantity plus `quantity`) must not be more than the current stock.

The stock is **not** reduced. That is why in Example 2, user `ravi` has 2 lamps and user `meera` has 3 lamps in their carts, while only 3 lamps are in stock.

**`removeFromCart()`:** if the product is not in the cart, return `False`. Otherwise subtract the quantity. If `0` or less is left, remove the product, so the cart never shows a zero or negative quantity.

**`getCart()`:** sort the product ids with `sorted()` and build the `"productId,quantity"` rows. Sorting only when asked lets the cart stay a plain dictionary.

**`getCartTotal()`:** add up `price * quantity` using the **current** price of each product.


### Placing an order

The stock may have run out since the items went into the cart, so `placeOrder()` checks every cart item again. The rule is: **check everything first, then change.**

1. Return `False` if the order id is already in `orders` or the cart is empty.
2. **First loop:** only check. If any product has less stock than its cart quantity, return `False`. Nothing has changed yet.
3. **Second loop:** reduce the stock of every cart product.
4. Create an `Order` with a copy of the cart (`dict(user.cart)`) and the cart total at current prices.
5. Add the order to `orders` and to the user's list, then empty the cart.

Why two loops? If we reduced the stock inside the first loop and the third product failed, the first two products would already be reduced. We would have to undo them.

Checking first means a failed call never leaves half-done changes behind.


### Cancelling an order

`cancelOrder()` returns `False` if the order does not exist, belongs to another user or is already cancelled.

Otherwise it sets the status to `CANCELLED` and adds each item's quantity back to its product's stock. The order stays in `orders` and in the user's list, so its id stays used and `getOrders()` still shows it.


## Why Not Use a Design Pattern?

**State:** an order has only two states and one move, from `PLACED` to `CANCELLED`.

The State pattern pays off when an object behaves very differently across many states, like `PLACED`, `SHIPPED` and `DELIVERED`, each with its own rules. Here an `Enum` and one `if` check are enough.

**Command:** cancelling an order looks like an undo of placing it. So the Command pattern, with `execute()` and `undo()` methods, may come to mind.

But the `Order` object already remembers what was bought and how many. That is all an undo needs. A separate command class would only wrap the same data in more code.


## Complexity

`k` is the number of different products in the cart (or in the order) and `m` is the number of orders of the user.

| Method | Time |
|---|---|
| `addProduct`, `addToCart`, `removeFromCart` | O(1) |
| `getCart` | O(k log k) |
| `getCartTotal`, `placeOrder`, `cancelOrder` | O(k) |
| `getOrders` | O(m) |


## Python Code

```python
from enum import Enum
from typing import Dict, List


class OrderStatus(Enum):
    """An order is PLACED when it is created and can be CANCELLED only once."""
    PLACED = "PLACED"
    CANCELLED = "CANCELLED"


class Product:
    """A product in the store. Its price can change and its stock goes up and down."""

    def __init__(self, productId: str, price: int, stock: int):
        self.productId = productId
        self.price = price
        self.stock = stock


class Order:
    """A placed order. It keeps its own copy of the items and the total
    calculated when it was placed, so later price changes do not affect it."""

    def __init__(self, orderId: str, userId: str, items: Dict[str, int], total: int):
        self.orderId = orderId
        self.userId = userId
        # productId -> quantity, used to put stock back if the order is cancelled
        self.items = items
        self.total = total
        self.status = OrderStatus.PLACED

    def toRow(self) -> str:
        # "orderId,status,total"
        return f"{self.orderId},{self.status.value},{self.total}"


class User:
    """A user with one cart and all the orders they have placed."""

    def __init__(self, userId: str):
        self.userId = userId
        self.cart = {}    # productId -> quantity
        self.orders = []  # in the order they were placed


class EKart:
    def __init__(self):
        self.products = {}  # productId -> Product
        self.users = {}     # userId -> User
        # Every successful order of every user, cancelled ones included.
        # Orders are never removed, so a used order id stays used forever.
        self.orders = {}    # orderId -> Order

    def getUser(self, userId: str) -> User:
        # A user is created the first time we see their id, with an empty cart and no orders.
        if userId not in self.users:
            self.users[userId] = User(userId)
        return self.users[userId]

    def addProduct(self, productId: str, price: int, stock: int) -> None:
        product = self.products.get(productId)
        if product is None:
            self.products[productId] = Product(productId, price, stock)
        else:
            product.price = price   # the new price replaces the old one
            product.stock += stock  # the new stock is added to the old one

    def addToCart(self, userId: str, productId: str, quantity: int) -> bool:
        product = self.products.get(productId)
        if product is None:
            return False
        user = self.getUser(userId)
        newQuantity = user.cart.get(productId, 0) + quantity
        # the cart only checks the stock, it does not reduce it
        if newQuantity > product.stock:
            return False
        user.cart[productId] = newQuantity
        return True

    def removeFromCart(self, userId: str, productId: str, quantity: int) -> bool:
        user = self.getUser(userId)
        if productId not in user.cart:
            return False
        left = user.cart[productId] - quantity
        if left <= 0:
            del user.cart[productId]
        else:
            user.cart[productId] = left
        return True

    def getCart(self, userId: str) -> List[str]:
        cart = self.getUser(userId).cart
        return [f"{productId},{cart[productId]}" for productId in sorted(cart)]

    def getCartTotal(self, userId: str) -> int:
        cart = self.getUser(userId).cart
        total = 0
        for productId, quantity in cart.items():
            total += self.products[productId].price * quantity
        return total

    def placeOrder(self, userId: str, orderId: str) -> bool:
        user = self.getUser(userId)
        if orderId in self.orders or not user.cart:
            return False

        # first loop: only check, so a failure changes nothing
        for productId, quantity in user.cart.items():
            if self.products[productId].stock < quantity:
                return False

        # second loop: every check passed, now reduce the stock
        for productId, quantity in user.cart.items():
            self.products[productId].stock -= quantity

        # the order keeps a copy of the items and the total at current prices
        order = Order(orderId, userId, dict(user.cart), self.getCartTotal(userId))
        self.orders[orderId] = order
        user.orders.append(order)
        user.cart.clear()
        return True

    def cancelOrder(self, userId: str, orderId: str) -> bool:
        order = self.orders.get(orderId)
        if order is None or order.userId != userId:
            return False
        if order.status == OrderStatus.CANCELLED:
            return False
        order.status = OrderStatus.CANCELLED
        # put the ordered quantities back into stock
        for productId in order.items:
            self.products[productId].stock += order.items[productId]
        return True

    def getOrders(self, userId: str) -> List[str]:
        return [order.toRow() for order in self.getUser(userId).orders]
```