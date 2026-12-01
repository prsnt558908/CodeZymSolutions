# Design E-commerce System with Cart, Stock and Orders in Java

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

The first idea that comes to mind is to keep products and carts in maps and put every placed order into one big list. To find an order, we loop over that list.

```java
Map<String, Product> products = new HashMap<>();
Map<String, Map<String, Integer>> carts = new HashMap<>(); // userId -> (productId -> quantity)
List<Order> allOrders = new ArrayList<>();

// Find an order by its id. Returns null if there is no such order.
Order findOrder(String orderId) {
    for (Order order : allOrders) {
        if (order.orderId.equals(orderId)) {
            return order;
        }
    }
    return null;
}

public List<String> getOrders(String userId) {
    List<String> result = new ArrayList<>();
    for (Order order : allOrders) {
        if (order.userId.equals(userId)) {
            result.add(order.orderId + "," + order.status + "," + order.total);
        }
    }
    return result;
}
```

`placeOrder()` calls `findOrder()` to see if the order id is already used, and `cancelOrder()` calls it to find the order to cancel.


### Problems with this approach

- `placeOrder()`, `cancelOrder()` and `getOrders()` all loop over the orders of **every** user, even when we need just one order or one user's orders.

- Cancelled orders must stay in the list, because their ids stay used and `getOrders()` still shows them. So the list only grows, and every call keeps getting slower.


## Better Solution: Look Up Orders by Id and by User

We keep each order in two places:

- a map `orders` from order id to order, for quick lookups in `placeOrder()` and `cancelOrder()`
- a list inside each user, for `getOrders()`

Both hold the **same** `Order` object. So when `cancelOrder()` changes the status, `getOrders()` sees it right away.

Each user now needs two things, a cart and a list of orders. So we group them in one `User` object.


### Classes and why we need them

**`Product`** stores `productId`, `price` and `stock`. When `addProduct()` gets an id that already exists, it replaces the price and adds the new stock to the old stock.

**`Order`** stores `orderId`, `userId`, `items`, `total` and `status`.

- `items` is a copy of the cart (product id to quantity). `cancelOrder()` needs it to put the stock back.
- `total` is saved once, when the order is placed. In Example 3, order `k1` keeps its total of `240` even after the mug price changes to `200`.
- `status` is a small enum with two values: `PLACED` and `CANCELLED`.

**`User`** stores a `cart` map (product id to quantity) and an `orders` list, in the order they were placed.

`getUser()` creates a user the first time it is asked for one, with an empty cart and no orders. So for a new user, `getCart()` and `getOrders()` return an empty list and `getCartTotal()` returns `0`.

**`EKart`** is the single entry point. It keeps `products`, `users` and `orders` in hash maps for fast lookup by id.

We never remove anything from `orders`, not even after a cancel. A successful order id stays used forever, so this map alone tells us if an id is taken. Failed orders are never added, so their ids stay free.


### Working with the cart

**`addToCart()`:** the product must exist, and the new cart quantity (old quantity plus `quantity`) must not be more than the current stock.

The stock is **not** reduced. That is why in Example 2, user `ravi` has 2 lamps and user `meera` has 3 lamps in their carts, while only 3 lamps are in stock.

**`removeFromCart()`:** if the product is not in the cart, return `false`. Otherwise subtract the quantity. If `0` or less is left, remove the product, so the cart never shows a zero or negative quantity.

**`getCart()`:** copy the product ids into a list, sort it and build the `"productId,quantity"` rows. Sorting only when asked lets the cart stay a plain hash map.

**`getCartTotal()`:** add up `price * quantity` using the **current** price of each product.

A price of `100,000` and a quantity of `100,000` give `10,000,000,000`, which is more than an `int` can hold. So we cast to `long` before multiplying.


### Placing an order

The stock may have run out since the items went into the cart, so `placeOrder()` checks every cart item again. The rule is: **check everything first, then change.**

1. Return `false` if the order id is already in `orders` or the cart is empty.
2. **First loop:** only check. If any product has less stock than its cart quantity, return `false`. Nothing has changed yet.
3. **Second loop:** reduce the stock of every cart product.
4. Create an `Order` with a copy of the cart and the cart total at current prices.
5. Add the order to `orders` and to the user's list, then empty the cart.

Why two loops? If we reduced the stock inside the first loop and the third product failed, the first two products would already be reduced. We would have to undo them.

Checking first means a failed call never leaves half-done changes behind.


### Cancelling an order

`cancelOrder()` returns `false` if the order does not exist, belongs to another user or is already cancelled.

Otherwise it sets the status to `CANCELLED` and adds each item's quantity back to its product's stock. The order stays in `orders` and in the user's list, so its id stays used and `getOrders()` still shows it.


## Why Not Use a Design Pattern?

**State:** an order has only two states and one move, from `PLACED` to `CANCELLED`.

The State pattern pays off when an object behaves very differently across many states, like `PLACED`, `SHIPPED` and `DELIVERED`, each with its own rules. Here an enum and one `if` check are enough.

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


## Java Code

```java
import java.util.*;

/**
 * An order is PLACED when it is created and can be CANCELLED only once.
 */
enum OrderStatus {
    PLACED,
    CANCELLED
}

/**
 * A product in the store. Its price can change and its stock goes up and down.
 */
class Product {
    String productId;
    int price;
    int stock;

    Product(String productId, int price, int stock) {
        this.productId = productId;
        this.price = price;
        this.stock = stock;
    }
}

/**
 * A placed order. It keeps its own copy of the items and the total
 * calculated when it was placed, so later price changes do not affect it.
 */
class Order {
    String orderId;
    String userId;
    // productId -> quantity, used to put stock back if the order is cancelled
    Map<String, Integer> items;
    long total;
    OrderStatus status = OrderStatus.PLACED;

    Order(String orderId, String userId, Map<String, Integer> items, long total) {
        this.orderId = orderId;
        this.userId = userId;
        this.items = items;
        this.total = total;
    }

    // "orderId,status,total"
    String toRow() {
        return orderId + "," + status + "," + total;
    }
}

/**
 * A user with one cart and all the orders they have placed.
 */
class User {
    String userId;
    // productId -> quantity
    Map<String, Integer> cart = new HashMap<>();
    // in the order they were placed
    List<Order> orders = new ArrayList<>();

    User(String userId) {
        this.userId = userId;
    }
}

public class EKart {
    Map<String, Product> products = new HashMap<>();
    Map<String, User> users = new HashMap<>();

    // Every successful order of every user, cancelled ones included.
    // Orders are never removed, so a used order id stays used forever.
    Map<String, Order> orders = new HashMap<>();

    public EKart() {
    }

    // A user is created the first time we see their id, with an empty cart and no orders.
    User getUser(String userId) {
        if (!users.containsKey(userId)) {
            users.put(userId, new User(userId));
        }
        return users.get(userId);
    }

    public void addProduct(String productId, int price, int stock) {
        Product product = products.get(productId);
        if (product == null) {
            products.put(productId, new Product(productId, price, stock));
        } else {
            product.price = price;   // the new price replaces the old one
            product.stock += stock;  // the new stock is added to the old one
        }
    }

    public boolean addToCart(String userId, String productId, int quantity) {
        Product product = products.get(productId);
        if (product == null) {
            return false;
        }
        User user = getUser(userId);
        int newQuantity = user.cart.getOrDefault(productId, 0) + quantity;
        // the cart only checks the stock, it does not reduce it
        if (newQuantity > product.stock) {
            return false;
        }
        user.cart.put(productId, newQuantity);
        return true;
    }

    public boolean removeFromCart(String userId, String productId, int quantity) {
        User user = getUser(userId);
        if (!user.cart.containsKey(productId)) {
            return false;
        }
        int left = user.cart.get(productId) - quantity;
        if (left <= 0) {
            user.cart.remove(productId);
        } else {
            user.cart.put(productId, left);
        }
        return true;
    }

    public List<String> getCart(String userId) {
        Map<String, Integer> cart = getUser(userId).cart;
        List<String> productIds = new ArrayList<>(cart.keySet());
        Collections.sort(productIds);
        List<String> result = new ArrayList<>();
        for (String productId : productIds) {
            result.add(productId + "," + cart.get(productId));
        }
        return result;
    }

    public long getCartTotal(String userId) {
        Map<String, Integer> cart = getUser(userId).cart;
        long total = 0;
        for (String productId : cart.keySet()) {
            // cast to long first, price * quantity can be too big for an int
            total += (long) products.get(productId).price * cart.get(productId);
        }
        return total;
    }

    public boolean placeOrder(String userId, String orderId) {
        User user = getUser(userId);
        if (orders.containsKey(orderId) || user.cart.isEmpty()) {
            return false;
        }

        // first loop: only check, so a failure changes nothing
        for (String productId : user.cart.keySet()) {
            if (products.get(productId).stock < user.cart.get(productId)) {
                return false;
            }
        }

        // second loop: every check passed, now reduce the stock
        for (String productId : user.cart.keySet()) {
            products.get(productId).stock -= user.cart.get(productId);
        }

        // the order keeps a copy of the items and the total at current prices
        Order order = new Order(orderId, userId, new HashMap<>(user.cart), getCartTotal(userId));
        orders.put(orderId, order);
        user.orders.add(order);
        user.cart.clear();
        return true;
    }

    public boolean cancelOrder(String userId, String orderId) {
        Order order = orders.get(orderId);
        if (order == null || !order.userId.equals(userId)) {
            return false;
        }
        if (order.status == OrderStatus.CANCELLED) {
            return false;
        }
        order.status = OrderStatus.CANCELLED;
        // put the ordered quantities back into stock
        for (String productId : order.items.keySet()) {
            products.get(productId).stock += order.items.get(productId);
        }
        return true;
    }

    public List<String> getOrders(String userId) {
        List<String> result = new ArrayList<>();
        for (Order order : getUser(userId).orders) {
            result.add(order.toRow());
        }
        return result;
    }
}
```