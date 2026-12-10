# API conventions for read endpoints

These rules come from two tickets, "[Onboarding types] List the flows created from a type" and
"[Knowledge evaluations] List overdue evaluations", whose decisions override `CLAUDE.md`. They also follow
the existing code. Follow them in new endpoints, and use the checklist at the end when writing a ticket.

## 1. Dates

| What the value is | Type | JSON | Examples |
|---|---|---|---|
| A moment in time | `DateTime`, UTC | `"2026-11-19T08:30:00Z"` | `CreatedAt`, `SentAt`, `ApprovedAt` |
| A calendar day | `DateOnly` | `"2026-11-19"` | `StartDate`, `DueDate`, `EvaluationDate`, `AccomplishedOn` |

A calendar day must not be sent as a UTC timestamp: once the client converts it to local time, it can show
as the day before. The client shows a `DateOnly` exactly as it arrives.

## 2. "Today"

The server runs in UTC, so its "today" can differ from HR's. An endpoint that compares with today (overdue,
due today, upcoming) takes the caller's local date:

```csharp
public async Task<ActionResult<List<XDto>>> GetOverdue([FromQuery, BindRequired] DateOnly today)
```

- `today` is required: a request without it gets 400, and the server never falls back to its own date.
- The client sends it as `yyyy-MM-dd`: `datePipe.transform(new Date(), 'yyyy-MM-dd')`.
- The onboarding tasks list is older than this rule: its `Today` is optional and falls back to the server's
  UTC date. Don't copy that.

## 3. Lists

- **Lists that keep growing** (promotions, employees, onboarding tasks): take a filter model derived from
  `BaseFilterModel` and return `PagedResult<T>`.
- **Small or bounded lists** (a type's flows, overdue evaluations, settings, options): return a plain
  array, with no paging.
- Always give a fixed order, and add `Id` as the last sort key so that rows with equal values come back in the
  same order every time.
- An empty result is `[]`, not 404.

## 4. Lists under a parent (`/things/{id}/children`)

- An unknown parent `id` returns 404: check `AnyAsync(p => p.Id == id)` first and return
  `Result.Fail(new NotFoundError(ResourceName, id))`.
- A parent that exists but has no children returns `[]`.

## 5. Access

- Name the policy in the ticket, or name an existing endpoint and say "same access as".
- If the action needs a stricter policy than its controller, put
  `[Authorize(Policy = nameof(Policies.X))]` on the action. Example: `OnboardingAdmin` on top of the
  controller's `OnboardingWrite`.

## Ticket checklist

A ticket for a new read endpoint states:

1. Method and route.
2. The fields returned, and for each date whether it is a moment or a calendar day.
3. The sort order.
4. Paged or a plain array, and roughly how many rows to expect.
5. What an empty result returns, and what an unknown id returns.
6. Whether "today" is involved. If it is, the endpoint takes the caller's `today` (section 2).
7. Access: the policy, or "same as <endpoint>".
8. Tests needed or not, and that build and format must pass.
