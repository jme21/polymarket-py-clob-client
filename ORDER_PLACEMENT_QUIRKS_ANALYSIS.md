# Order Placement Quirks Analysis

Analysis of the Polymarket Python CLOB client's limit and market order placement
logic, identifying quirks in rounding, validation, caching, and configuration that
could lead to unexpected behavior.

---

## 1. Floating-Point Truncation in `round_down` (HIGH IMPACT)

**File:** `py_clob_client/order_builder/helpers.py:5-6`

```python
def round_down(x: float, sig_digits: int) -> float:
    return floor(x * (10**sig_digits)) / (10**sig_digits)
```

IEEE 754 double-precision floats cannot represent all decimal fractions exactly.
When `x * (10**sig_digits)` produces a value slightly below the true integer
result, `floor()` drops it by one.

**Concrete examples:**

| Input | `x * 100` (actual) | `floor()` | Result | Expected |
|-------|---------------------|-----------|--------|----------|
| `round_down(0.29, 2)` | `28.999999999999996` | `28` | **0.28** | 0.29 |
| `round_down(0.57, 2)` | `56.999999999999990` | `56` | **0.56** | 0.57 |
| `round_down(0.58, 2)` | `57.999999999999990` | `57` | **0.57** | 0.58 |

**Impact on orders:** `round_down` is used to compute the share size (`raw_taker_amt`
for BUY, `raw_maker_amt` for SELL). A user requesting `size=0.29` shares in a BUY
order will get an order for 0.28 shares — a **3.4% size reduction**. The order is
smaller than intended, potentially causing underfills or missed positions.

**Affected values:** 3 out of 99 two-decimal-place fractional sizes (0.29, 0.57,
0.58) are affected. More values are affected at higher precision scales.

---

## 2. Multi-Stage Rounding Inflates BUY Costs (MEDIUM IMPACT)

**File:** `py_clob_client/order_builder/builder.py:59-63`

```python
raw_maker_amt = raw_taker_amt * raw_price
if decimal_places(raw_maker_amt) > round_config.amount:
    raw_maker_amt = round_up(raw_maker_amt, round_config.amount + 4)
    if decimal_places(raw_maker_amt) > round_config.amount:
        raw_maker_amt = round_down(raw_maker_amt, round_config.amount)
```

For BUY orders, the USDC amount (what the buyer pays) is first rounded **up** with
extra precision, falling back to round-down only if still too many decimals. This
means the first successful path rounds up — the buyer pays more.

**Concrete examples (tick_size=0.01):**

| Size | Price | Raw maker | 2-stage result | Single round_down | Buyer overpay |
|------|-------|-----------|----------------|-------------------|---------------|
| 0.1  | 0.35  | 0.0349... | 0.035 (35000)  | 0.0349 (34900)    | +100 tokens   |
| 0.1  | 0.69  | 0.0689... | 0.069 (69000)  | 0.0689 (68900)    | +100 tokens   |
| 0.1  | 0.70  | 0.0699... | 0.070 (70000)  | 0.0699 (69900)    | +100 tokens   |
| 0.2  | 0.35  | 0.0699... | 0.070 (70000)  | 0.0699 (69900)    | +100 tokens   |

Each overpay is small (0.0001 USDC), but across high-frequency strategies this
accumulates. The SELL side has the same asymmetry but reversed — sellers receive
slightly less USDC than a single round-down of their receivable would produce.

---

## 3. Banker's Rounding in Token Decimal Conversion (MEDIUM IMPACT)

**File:** `py_clob_client/order_builder/helpers.py:17-21`

```python
def to_token_decimals(x: float) -> int:
    f = (10**6) * x
    if decimal_places(f) > 0:
        f = round_normal(f, 0)    # Uses Python's round()
    return int(f)
```

`round_normal(f, 0)` delegates to Python's built-in `round()`, which uses
**banker's rounding** (round half to even), not the conventional round-half-up:

| Input | `10^6 * x` | `round()` | Expected (half-up) |
|-------|------------|-----------|-------------------|
| 0.5000005 | 500000.5 | **500000** | 500001 |
| 0.5000015 | 500001.5 | **500002** | 500002 |
| 0.5000025 | 500002.5 | **500002** | 500003 |

When the raw amount lands exactly on a 0.5 boundary in token decimals, the signed
order may contain 1 fewer token unit than expected. This affects the effective
price ratio embedded in the signed order.

---

## 4. Market Price Calculation Assumes Non-Standard Sort Order (HIGH IMPACT)

**File:** `py_clob_client/order_builder/builder.py:197-235`

```python
def calculate_buy_market_price(self, positions, amount_to_match, order_type):
    for p in reversed(positions):
        sum += float(p.size) * float(p.price)
        if sum >= amount_to_match:
            return float(p.price)
```

The `reversed()` call means the function expects:
- **Asks sorted descending** (highest/worst price first)
- **Bids sorted ascending** (lowest/worst price first)

This is the **opposite** of the typical orderbook convention (asks ascending, bids
descending). The calculation is correct only if the Polymarket API returns books in
this order. If:

1. The API changes its sort order, or
2. A user constructs `OrderSummary` lists manually with standard sort order, or
3. A third-party data source provides conventionally-sorted books

...the function returns the **wrong price**. For a BUY, it would return the best
ask instead of the worst needed ask, causing the market order to be signed with a
price that's too favorable. A FOK order would fail to fill; a FAK order would only
partially fill at the best level.

---

## 5. `neg_risk=False` Cannot Be Explicitly Set (MEDIUM IMPACT)

**File:** `py_clob_client/client.py:483-486`

```python
neg_risk = (
    options.neg_risk
    if options and options.neg_risk
    else self.get_neg_risk(order_args.token_id)
)
```

The condition `options.neg_risk` uses Python truthiness. If a user explicitly
passes `neg_risk=False`, the condition is falsy, and the code falls through to the
API call. This means:

- Passing `PartialCreateOrderOptions(neg_risk=False)` is **ignored** — the client
  fetches the server value anyway.
- If the server returns `True` but the user intended `False`, the order gets signed
  against the wrong exchange contract (neg-risk vs. regular).

The fix would be `options.neg_risk is not None` instead of `options.neg_risk`.
The same pattern appears in `create_market_order` at line 538-541.

---

## 6. Tick Size / Neg Risk / Fee Rate Caches Never Invalidate (MEDIUM IMPACT)

**File:** `py_clob_client/client.py:398-424`

```python
def get_tick_size(self, token_id: str) -> TickSize:
    if token_id in self.__tick_sizes:
        return self.__tick_sizes[token_id]     # Cached forever
    result = get(...)
    self.__tick_sizes[token_id] = str(result["minimum_tick_size"])
    return self.__tick_sizes[token_id]
```

All three caches (`__tick_sizes`, `__neg_risk`, `__fee_rates`) store values
permanently with no TTL or invalidation mechanism. If a market's parameters change
during the lifetime of a `ClobClient` instance:

- **Stale tick size** -> wrong `ROUNDING_CONFIG` used, producing amounts with
  incorrect precision. The server may reject orders or accept them at unexpected
  prices.
- **Stale neg_risk** -> order signed against wrong exchange contract. The order's
  signature won't verify on-chain.
- **Stale fee rate** -> wrong fee embedded in signed order. The exchange may reject
  the order or charge a different fee than expected.

Long-running bots are most affected.

---

## 7. Default Nonce=0 for All Orders (LOW-MEDIUM IMPACT)

**File:** `py_clob_client/clob_types.py:72-75`

```python
nonce: int = 0
"""
Nonce used for onchain cancellations
"""
```

Every order defaults to `nonce=0`. The nonce is used for on-chain cancellation — a
user can cancel all orders sharing a nonce by submitting a single on-chain
transaction. If all orders use `nonce=0`:

- **Intentional bulk cancel** is easy (cancel everything with one tx).
- **Selective cancel is impossible** — you cannot cancel a subset of orders by
  nonce because they all share the same one.
- An accidental or malicious on-chain cancel-by-nonce wipes **all** outstanding
  orders at once.

---

## 8. No Expiration Validation for Limit Orders (LOW IMPACT)

**File:** `py_clob_client/order_builder/builder.py:142`

```python
expiration=str(order_args.expiration),  # No validation
```

The client accepts any integer for `expiration` without checking whether it's in
the future. A user could:

- Set `expiration=1` (a Unix timestamp in 1970), creating an already-expired order.
- Set a negative value, which becomes a negative string in the signed order.

Market orders hardcode `expiration="0"` (no expiration), so they're unaffected. The
server likely rejects expired orders, but the client wastes a signing operation and
API call.

---

## 9. Fee Rate Silently Overwritten (LOW IMPACT)

**File:** `py_clob_client/client.py:442-456, 490-493`

```python
def __resolve_fee_rate(self, token_id, user_fee_rate=None):
    market_fee_rate_bps = self.get_fee_rate_bps(token_id)
    if (market_fee_rate_bps is not None and market_fee_rate_bps > 0
        and user_fee_rate is not None and user_fee_rate > 0
        and user_fee_rate != market_fee_rate_bps):
        raise Exception(...)
    return market_fee_rate_bps    # Always returns market rate
```

The function **always** returns the market fee rate, even when:
- Market rate is 0 and user provided a non-zero rate -> returns 0, silently
  ignoring the user's value.
- Market rate is `None` (shouldn't happen due to `or 0` default, but
  defensively worth noting).

The user's `fee_rate_bps` on `OrderArgs` is then overwritten:
```python
order_args.fee_rate_bps = fee_rate_bps
```

This mutates the caller's dataclass, which could be surprising if the `OrderArgs`
is reused.

---

## 10. `create_and_post_order` Always Uses GTC (LOW IMPACT)

**File:** `py_clob_client/client.py:620-627`

```python
def create_and_post_order(self, order_args, options=None):
    ord = self.create_order(order_args, options)
    return self.post_order(ord)    # Defaults: orderType=GTC, post_only=False
```

This convenience method provides no way to specify order type (FOK, GTD, FAK) or
the `post_only` flag. Users of this shortcut unknowingly create GTC orders that sit
on the book indefinitely.

---

## 11. Market BUY Amount Rounded with Share-Precision Config (LOW IMPACT)

**File:** `py_clob_client/order_builder/builder.py:91`

```python
# BUY market order
raw_maker_amt = round_down(amount, round_config.size)
```

For a market BUY, `amount` represents **USDC dollars** to spend, but it's rounded
using `round_config.size` (always 2 decimal places), which is designed for **share
amounts**. This happens to work correctly (USDC has 2 relevant decimal places for
human-readable amounts), but it's a semantic coincidence rather than intentional
design. If share rounding precision ever differs from USDC precision, market BUY
orders would be incorrectly rounded.

---

## 12. HMAC Signature Body Quote Replacement (LOW IMPACT)

**File:** `py_clob_client/signing/hmac.py:17`

```python
message += str(body).replace("'", '"')
```

This replaces **all** single quotes with double quotes in the string representation
of the body. This is a compatibility shim for matching Go/TypeScript HMAC output,
but it's fragile:

- If `body` is a Python dict, `str(body)` produces Python repr format
  (`{'key': 'value'}`) which differs from JSON (`{"key": "value"}`).
- The replacement converts `'` to `"` to approximate JSON, but doesn't handle
  other Python repr differences (e.g., `True` vs `true`, `None` vs `null`).

In practice, the code uses pre-serialized JSON strings for order bodies (via
`serialized_body`), so this code path mainly affects non-order endpoints. But if
`serialized_body` is ever `None` while `body` is a dict, the HMAC signature will be
computed over a non-JSON string, causing authentication failures.

---

## 13. `decimal_places` Uses String Conversion of Float (LOW IMPACT)

**File:** `py_clob_client/order_builder/helpers.py:24-25`

```python
def decimal_places(x: float) -> int:
    return abs(Decimal(x.__str__()).as_tuple().exponent)
```

Python's `str(float)` representation hides the true IEEE 754 value. For example:
- `str(0.1)` = `'0.1'` (1 decimal place)
- But `0.1` in float is actually `0.1000000000000000055511151231257827021...`

This means `decimal_places` understates the true decimal complexity of the float.
Combined with the rounding logic that conditionally rounds based on `decimal_places`,
some values that should trigger rounding may bypass it because `str()` shows fewer
decimals than actually exist.

---

## Summary Table

| # | Quirk | Severity | Type | Can be exploited? |
|---|-------|----------|------|-------------------|
| 1 | `round_down` float truncation | HIGH | Rounding | Size silently reduced by 1 tick on specific values |
| 2 | Multi-stage rounding inflates BUY cost | MEDIUM | Rounding | Buyers systematically overpay by ~0.0001 USDC per order |
| 3 | Banker's rounding in token conversion | MEDIUM | Rounding | Half-boundary values round unpredictably |
| 4 | Market price assumes non-standard sort | HIGH | Logic | Wrong price if book sort order changes |
| 5 | `neg_risk=False` cannot be set | MEDIUM | Logic | Orders signed against wrong exchange contract |
| 6 | Infinite cache TTL | MEDIUM | Caching | Stale params after market config changes |
| 7 | Default nonce=0 | LOW-MED | Design | Bulk on-chain cancel wipes all orders |
| 8 | No expiration validation | LOW | Validation | Wasted signing + API calls on expired orders |
| 9 | Fee rate silently overwritten | LOW | Logic | User-specified fee ignored; OrderArgs mutated |
| 10 | `create_and_post_order` always GTC | LOW | API | No way to specify order type via shortcut |
| 11 | Market BUY amount uses share precision | LOW | Semantic | Coincidentally correct, fragile |
| 12 | HMAC quote replacement | LOW | Auth | Non-JSON bodies cause auth failures |
| 13 | `decimal_places` via `str()` | LOW | Rounding | Rounding conditions may not trigger |
