# Code Quality Checklist

Use these items as prompts. Follow the actual call path and check input contracts, existing validation, and framework handling before reporting missing checks or proposing new safeguards.

## Error Handling

### Anti-patterns to Flag

- **Swallowed exceptions**: Empty catch blocks or catch with only logging
  ```javascript
  try { ... } catch (e) { }  // Silent failure
  try { ... } catch (e) { console.log(e) }  // Log and forget
  ```
- **Overly broad catch**: Catching `Exception`/`Error` base class instead of specific types
- **Error information leakage**: Stack traces or internal details exposed to users
- **Unhandled failures**: A reachable error is lost, reaches an unsuitable boundary, or leaves state inconsistent. If the existing caller or middleware handles it correctly, let it propagate.
- **Async error handling**: A rejected promise is neither awaited nor handled through an existing error path, causing an observable failure.

### Best Practices to Check

- [ ] Errors are caught at appropriate boundaries
- [ ] Error messages are user-friendly (no internal details exposed)
- [ ] Errors are logged with sufficient context for debugging
- [ ] Async errors are properly propagated or handled
- [ ] A fallback is used only where recovery is possible and the fallback preserves the expected behavior
- [ ] Critical errors remain visible through the project's monitoring, where required

### Questions to Ask
- "What happens when this operation fails?"
- "Will the caller know something went wrong?"
- "Is there enough context to debug this error?"

---

## Performance & Caching

Tie performance findings to measurements or a concrete cost under the expected workload. Check whether removing duplicate work or batching solves the issue before suggesting caching or memoization.

### CPU-Intensive Operations

- **Expensive operations in hot paths**: Regex compilation, JSON parsing, crypto in loops
- **Blocking main thread**: Sync I/O, heavy computation without worker/async
- **Unnecessary recomputation**: Same calculation done multiple times
- **Costly repeated calculations**: A frequently used path repeats the same expensive work with a meaningful latency or resource cost.

### Database & I/O

- **N+1 queries**: Loop that makes a query per item instead of batch
  ```javascript
  // Bad: N+1
  for (const id of ids) {
    const user = await db.query(`SELECT * FROM users WHERE id = ?`, id)
  }
  // Good: Batch
  const users = await db.query(`SELECT * FROM users WHERE id IN (?)`, ids)
  ```
- **Missing indexes**: Queries on unindexed columns
- **Over-fetching**: SELECT * when only few columns needed
- **No pagination**: Loading entire dataset into memory

### Caching Issues

- **Costly repeated requests or reads**: Consider a cache only when the cost is established and the freshness and invalidation requirements are clear.
- **Cache without TTL**: Stale data served indefinitely
- **Cache without invalidation strategy**: Data updated but cache not cleared
- **Cache key collisions**: Insufficient key uniqueness
- **Caching user-specific data globally**: Security/privacy issue

### Memory

- **Unbounded collections**: Arrays/maps that grow without limit
- **Large object retention**: Holding references preventing GC
- **String building in large loops**: Repeated copying has a meaningful cost for the expected input size.
- **Loading entire files into memory**: The supported file sizes or concurrent reads can exceed the memory budget.

### Questions to Ask
- "What's the time complexity of this operation?"
- "How does this behave with 10x/100x data?"
- "Is this result cacheable? Should it be?"
- "Can this be batched instead of one-by-one?"

---

## Boundary Conditions

Verify that the input can reach the operation and would change the result, raise an error, or break a contract. Skip additional checks when the caller, types, or data constraints already exclude the case.

### Null/Undefined Handling

- **Reachable null dereference**: An actual input source can supply null, and no earlier guarantee excludes it.
- **Truthy/falsy confusion**: `if (value)` when `0` or `""` are valid
- **Optional chaining overuse**: `a?.b?.c?.d` hiding structural issues
- **Null vs undefined inconsistency**: Mixed usage without clear convention

### Empty Collections

- **Empty collection breaks an assumption**: Empty input is reachable, and the result depends on an item or property being present.

### Numeric Boundaries

- **Division by zero**: The denominator can be zero and the resulting error or value breaks downstream behavior.
- **Integer overflow**: Large numbers exceeding safe integer range
- **Floating point comparison**: Exact equality can reject results that should match under the operation's precision requirements.
- **Negative values**: Index or count that shouldn't be negative
- **Off-by-one errors**: Loop bounds, array slicing, pagination

### String Boundaries

- **Empty string**: Not handled as edge case
- **Whitespace-only string**: Passes truthy check but is effectively empty
- **Very long strings**: No length limits causing memory/display issues
- **Unicode edge cases**: Emoji, RTL text, combining characters

### Patterns to Verify in Context

```javascript
// Check whether the input contract allows a missing profile.
const name = user.profile.name

// Check whether the caller guarantees a nonempty list.
const first = items[0]

// Check whether count can be zero on this path.
const avg = total / count

// Check whether this operation accepts 0, an empty string, or false.
if (value) { ... }  // fails for 0, "", false
```

### Questions to Ask
- "What if this is null/undefined?"
- "What if this collection is empty?"
- "What's the valid range for this number?"
- "What happens at the boundaries (0, -1, MAX_INT)?"
