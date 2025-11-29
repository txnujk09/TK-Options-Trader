# TK-Options-Trader Efficiency Report

This report identifies several areas in the codebase where efficiency improvements can be made.

## 1. Duplicate API Calls in `get_options` (routes.py:143-145)

**Location:** `app/routes.py`, lines 143-145

**Current Implementation:**
```python
for exp in expirations[:2]:
    calls = stock.option_chain(exp).calls.fillna(0)
    puts = stock.option_chain(exp).puts.fillna(0)
```

**Issue:** The `stock.option_chain(exp)` method is called twice per expiration date - once to get calls and once to get puts. Since this is an external API call to Yahoo Finance, each call involves network latency and API overhead.

**Impact:** High - External API calls are typically the slowest operations in web applications. This doubles the number of network requests needed.

**Recommended Fix:** Call `option_chain(exp)` once and access both `.calls` and `.puts` from the result:
```python
for exp in expirations[:2]:
    chain = stock.option_chain(exp)
    calls = chain.calls.fillna(0)
    puts = chain.puts.fillna(0)
```

**Status:** Fixed in this PR

---

## 2. Multiple Database Commits in `match_orders` (trading.py:81-137)

**Location:** `app/trading.py`, lines 81-137

**Current Implementation:** The `match_orders` function contains multiple `db.session.commit()` calls inside nested loops:
- Line 123: After adding each trade
- Line 137: After deleting executed orders
- Additional commits inside `update_portfolio` and `update_user_available_balance`

**Issue:** Each database commit is an expensive operation involving disk I/O and transaction overhead. In a scenario with many order matches, this results in numerous round-trips to the database.

**Impact:** Medium-High - Database commits are expensive, especially under high trading volume.

**Recommended Fix:** Batch all database operations and commit once at the end of the matching process. This requires refactoring `update_portfolio` and `update_user_available_balance` to not commit internally.

---

## 3. O(n*m) Order Matching Algorithm (trading.py:93-137)

**Location:** `app/trading.py`, lines 93-137

**Current Implementation:**
```python
for buy_order in buy_orders:
    for sell_order in sell_orders:
        if buy_order.stock_name == sell_order.stock_name:
            if buy_order.price >= sell_order.price:
                # match logic
```

**Issue:** Despite sorting orders with merge sort, the matching algorithm uses nested loops resulting in O(B * S) complexity where B is the number of buy orders and S is the number of sell orders.

**Impact:** Medium - Performance degrades quadratically as order volume increases.

**Recommended Fix:** Implement a two-pointer approach similar to merge sort's merge step, walking through both sorted lists simultaneously. This would reduce complexity to O(B + S) for compatible orders.

---

## 4. Repeated Monte Carlo Simulations for Greeks (monte_carlo.py:88-139)

**Location:** `app/monte_carlo/monte_carlo.py`, lines 88-139

**Current Implementation:** The `monte_carlo_greeks` function calls `monte_carlo_price` 11 times (base price + 2 calls for each of 5 Greeks), each generating 50,000 random numbers independently.

**Issue:** Each call regenerates random numbers from scratch, resulting in 550,000 random number generations per Greeks calculation.

**Impact:** Medium - Computationally expensive for repeated calculations.

**Recommended Fix:** Generate a single set of random numbers and reuse them across all price calculations, or implement antithetic variates for variance reduction.

---

## 5. Python Loop in GBM Simulation (monte_carlo.py:29-30)

**Location:** `app/monte_carlo/monte_carlo.py`, lines 29-30

**Current Implementation:**
```python
for t in range(1, timesteps):
    paths[:, t] = paths[:, t-1] * np.exp(...)
```

**Issue:** Uses a Python for-loop to iterate through timesteps, which is slower than vectorized NumPy operations.

**Impact:** Low - With typical parameters (100 timesteps, 1000 simulations), the overhead is minimal compared to network/database operations.

**Recommended Fix:** Vectorize using `np.cumsum` on the log returns.

---

## 6. Bug: `datetime.now()` as Default Value (models.py:48, 59)

**Location:** `app/models.py`, lines 48 and 59

**Current Implementation:**
```python
timestamp = db.Column(db.DateTime, default=datetime.now())
```

**Issue:** `datetime.now()` is evaluated once at class definition time, not at each row creation. All records will have the same timestamp.

**Impact:** Low (efficiency) / High (correctness) - This is primarily a correctness bug, but it also means timestamps are not accurate.

**Recommended Fix:** Use `default=datetime.now` (without parentheses) or `default=datetime.utcnow` to ensure the function is called at row creation time.

---

## 7. Excessive Print Statements in Hot Paths

**Locations:** Multiple files including `routes.py`, `trading.py`, `monte_carlo.py`

**Issue:** Numerous `print()` statements in frequently-called functions add I/O overhead and clutter logs.

**Impact:** Low - Print statements are relatively cheap but add up in high-volume scenarios.

**Recommended Fix:** Replace with proper logging using Python's `logging` module with appropriate log levels.

---

## Summary

| Issue | Location | Impact | Complexity to Fix |
|-------|----------|--------|-------------------|
| Duplicate API calls | routes.py:143-145 | High | Low |
| Multiple DB commits | trading.py:81-137 | Medium-High | Medium |
| O(n*m) matching | trading.py:93-137 | Medium | Medium-High |
| Repeated MC simulations | monte_carlo.py:88-139 | Medium | Medium |
| Python loop in GBM | monte_carlo.py:29-30 | Low | Low |
| datetime.now() bug | models.py:48,59 | Low/High | Low |
| Print statements | Multiple | Low | Low |

The duplicate API calls issue (#1) has been fixed in this PR as it provides the highest impact with the lowest risk of breaking existing functionality.
