# "Today" in server filters comes from the browser

2026-10-28 · dev-c · updated 2026-12-10

When the server filters or counts by a date relative to today (Overdue, Due today, Starting soon), the client sends its local date as `today=yyyy-MM-dd` and the endpoint takes it as `[FromQuery, BindRequired] DateOnly today`. A request without it gets 400; the server never falls back to its own date. See rule 12 in `CLAUDE.md` and `docs/api-conventions.md`, section 2.

Why: the status pills on each row are computed in the browser from the local date. With the server's UTC date, between about 00:00 and 03:00 Kyiv time the Overdue tab and its counts disagree with the pills.

Rejected: server UTC, like the rest of the server. Simpler, but visibly wrong for a few hours a day.

Changed 2026-12-10: the first use, the onboarding Tasks page (`OnboardingTaskFilterModel.Today`), falls back to `DateOnly.FromDateTime(DateTime.UtcNow)` when the parameter is missing. The ticket "[Knowledge evaluations] List overdue evaluations" made `today` required, because that fallback is the server's date again. The Tasks page still has the fallback; don't copy it.
