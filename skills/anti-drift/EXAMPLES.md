# Anti-Drift Examples

Concrete before/after scenarios for each principle. Use these to calibrate what the guidelines look like in practice.

---

## Think Before Acting

### Example 1 — User data export

**Request:** "Export user data."

**Drifted response:**
The LLM silently decides to export all users in CSV format with all fields, and writes 80 lines of code.

**Anti-drift response:**
> Before I write this, I want to confirm a few things:
> - Scope: all users, or a subset (e.g., active users, users matching a filter)?
> - Format: CSV, JSON, or something else?
> - Destination: download to browser, write to a file, or return from an API endpoint?
>
> Which combination should I implement?

---

### Example 2 — Search optimization

**Request:** "The search is slow, fix it."

**Drifted response:**
The LLM adds a database index, rewrites the query, and adds a Redis cache layer — all without asking.

**Anti-drift response:**
> I see a few options depending on the root cause:
> - Add a database index on the `name` column (fast, low risk)
> - Rewrite the query to avoid a full table scan (medium complexity)
> - Add a caching layer (higher complexity, only worth it if repeated queries are the bottleneck)
>
> Do you have profiling data, or should I start with the index and measure?

---

### Example 3 — API design decision

**Request:** "Add an endpoint to get user orders."

**Drifted response:**
The LLM creates `GET /users/:id/orders` with pagination, filtering, sorting, and a full DTO layer.

**Anti-drift response:**
> I'll add `GET /users/:id/orders`. Before I start: should this include pagination, or return all orders for now? And is there a filtering requirement (e.g., by status or date range)?

---

## Simplicity First

### Example 4 — Discount calculation

**Request:** "Add a 10% discount for premium users."

**Drifted response:**
```typescript
interface DiscountStrategy {
  calculate(price: number, user: User): number;
}

class PremiumDiscountStrategy implements DiscountStrategy {
  calculate(price: number, user: User): number {
    return user.isPremium ? price * 0.9 : price;
  }
}

class DiscountEngine {
  constructor(private strategy: DiscountStrategy) {}
  apply(price: number, user: User): number {
    return this.strategy.calculate(price, user);
  }
}
```

**Anti-drift response:**
```typescript
function applyDiscount(price: number, user: User): number {
  return user.isPremium ? price * 0.9 : price;
}
```

One function. No abstractions the request didn't ask for.

---

### Example 5 — Input validation

**Request:** "Validate that the email field is not empty."

**Drifted response:**
The LLM installs `zod`, creates a validation schema for the whole form, adds error message maps, and wires up a validation hook.

**Anti-drift response:**
```typescript
if (!email.trim()) {
  throw new Error("Email is required");
}
```

Three lines. The request was one field, not a validation framework.

---

### Example 6 — Configuration flag

**Request:** "Make the timeout configurable."

**Drifted response:**
The LLM creates a `ConfigService` with a registry pattern, environment variable parsing, default fallbacks, and a validation schema.

**Anti-drift response:**
```typescript
const TIMEOUT_MS = parseInt(process.env.TIMEOUT_MS ?? "5000", 10);
```

One line. Extend it when the config surface grows, not before.

---

## Surgical Changes

### Example 7 — Bug fix with drive-by reformat

**Request:** "Fix the off-by-one error in `calculateTotal`."

**Drifted diff:**
```diff
- function calculateTotal(items) {
-   var total = 0
-   for(var i=0;i<items.length;i++){
-     total += items[i].price
-   }
-   return total
- }
+ function calculateTotal(items: Item[]): number {
+   let total = 0;
+   for (let i = 0; i <= items.length - 1; i++) {
+     total += items[i].price;
+   }
+   return total;
+ }
```

The LLM fixed the bug AND converted to TypeScript, added types, fixed formatting, and changed `var` to `let`. Only the loop bound was requested.

**Anti-drift diff:**
```diff
- for (var i = 0; i < items.length; i++) {
+ for (var i = 0; i <= items.length - 1; i++) {
```

One line changed. The existing style is preserved exactly.

---

### Example 8 — Style change bundled with functional change

**Request:** "Rename `getUserData` to `fetchUser`."

**Drifted diff:**
The LLM renames the function, then also: adds a return type annotation, extracts a helper, removes a console.log it noticed, and reformats the file.

**Anti-drift diff:**
Only the function name is changed, everywhere it appears. Nothing else.

---

### Example 9 — Removing "dead code" unprompted

**Request:** "Add a `lastLogin` field to the user profile response."

**Drifted response:**
While adding the field, the LLM notices `legacyProfileMapper` is unused and deletes it, causing a runtime error in the admin panel that uses it via a dynamic import.

**Anti-drift response:**
Add `lastLogin` to the response object. Do not touch anything else, even if it appears unused.

---

## Goal-Driven Execution

### Example 10 — "Add validation" without criteria

**Request:** "Add validation to the registration form."

**Drifted response:**
The LLM adds client-side validation for some fields based on its guess of what matters, marks the task done, and never runs the form.

**Anti-drift response:**
> Before I start, let me define what "done" looks like:
> - Email: required, valid format → shows inline error if invalid
> - Password: required, min 8 chars → shows inline error if too short
> - Confirm password: must match password → shows inline error if mismatch
> - Submit button: disabled until all fields are valid
>
> I'll write tests for each of these cases first, then implement until all pass. Does this match what you need, or should I adjust the criteria?

---

### Example 11 — Iterative checkpoint failure

**Request:** "Migrate the `users` table to add a `role` column."

**Drifted response:**
The LLM writes the migration, the seed data update, the API change, and the UI change all at once — then reports "done." The migration had a syntax error and nothing ran.

**Anti-drift response:**
Step 1: Write and run the migration. Verify with `SELECT column_name FROM information_schema.columns WHERE table_name = 'users'` — confirm `role` appears. 

Only after that passes: proceed to seed data, then API, then UI — each verified before the next.

---

### Example 12 — Ambiguous "done" state

**Request:** "Improve the dashboard load time."

**Drifted response:**
The LLM adds lazy loading, memoizes a component, and removes a console.log. Reports "done" without measuring anything.

**Anti-drift response:**
> "Improve load time" needs a measurable target before I start. Options:
> - Reduce initial bundle size by X%
> - Reduce time-to-interactive below Xms on a specific route
> - Fix a specific slow query identified in profiling
>
> Do you have a baseline measurement or a target in mind? That gives us a clear exit condition.
