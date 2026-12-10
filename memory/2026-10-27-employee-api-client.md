# Employee API client caches the employee list

2026-10-27 · dev-b · updated 2026-12-10

`EmployeeApiClient.GetAllAsync` returns the whole employee list and caches it in `IMemoryCache`:

- key `employee-api:all`, lifetime `EmployeeApi:CacheExpirationMinutes` (60 in every environment);
- a second copy under `employee-api:all:stale`, kept 12 hours. If a fetch fails and the stale copy exists, it is served with a warning in the log. With no copy at all, the exception goes to the caller;
- a static semaphore stops concurrent refreshes; `GetByIdAsync` reads from the same list and returns `null` instead of throwing.

So an Employee API outage shorter than 12 hours doesn't reach users; a longer one shows up as errors. And calling `GetAllAsync` several times in one request is cheap: don't pass an already fetched list through services just to save a call.

`OnboardingFlowData` catches a directory failure: `ResolveEmployeeNames` returns no names and `LoadWarningContext` shows flows without warnings.
