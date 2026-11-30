# [Problem 1357: Apply Discount Every n Orders](https://leetcode.com/problems/apply-discount-every-n-orders/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)
We need to implement a `Cashier` class that remembers product prices and applies a discount to every `n`th customer. The core operations are:
1. Store a fast lookup from product ID → price.
2. Keep a running count of how many customers have been served.
3. For each `getBill`, compute the subtotal as `sum(amount[j] * price(product[j]))`.
4. If the current customer number is a multiple of `n`, apply the discount: `subtotal * (100 - discount) / 100`.

The constraints are small (at most 200 products, at most 1000 calls), so a straightforward dictionary lookup and linear scan per bill is more than efficient enough.

## Refining the problem, round 2 thoughts
- **Customer counting:** The first customer is #1, the second #2, etc. So we should increment a counter at the start of each `getBill` call, then check `counter % n == 0` to decide whether to discount.
- **Discount edge cases:** `discount = 0` means no change; `discount = 100` means the bill becomes 0. The formula `subtotal * (100 - discount) / 100` handles both naturally.
- **Precision:** The return type is `double`; Python's `float` is sufficient given the `1e-5` tolerance.
- **Complexity:** Constructor `O(m)` to build the price map (`m = len(products)`). Each `getBill` is `O(k)` where `k = len(product)`. Space `O(m)` for the map.

## Attempted solution(s)
```python
class Cashier:

    def __init__(self, n: int, discount: int, products: list[int], prices: list[int]):
        self.n = n
        self.discount = discount
        # Map product id -> price for O(1) lookups
        self.price_map = {pid: price for pid, price in zip(products, prices)}
        self.customer_count = 0

    def getBill(self, product: list[int], amount: list[int]) -> float:
        self.customer_count += 1
        
        subtotal = 0
        for pid, amt in zip(product, amount):
            subtotal += self.price_map[pid] * amt
        
        # Apply discount to every n-th customer
        if self.customer_count % self.n == 0:
            subtotal = subtotal * (100 - self.discount) / 100.0
        
        return float(subtotal)
```

- **Approach:** Build a hash map from product ID to price during initialization. Maintain a customer counter that increments on every `getBill` call. Compute the subtotal by iterating over the purchased items and looking up each price. If the counter is a multiple of `n`, apply the percentage discount.
- **Time Complexity:**  
  - Constructor: `O(m)` where `m` is the number of products.  
  - `getBill`: `O(k)` where `k` is the number of distinct products in the bill.
- **Space Complexity:** `O(m)` to store the price mapping.
- **Notes:** Using `100.0` ensures floating-point division in Python. The solution easily satisfies the `1e-5` accuracy requirement.