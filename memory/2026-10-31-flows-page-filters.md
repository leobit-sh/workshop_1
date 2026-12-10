# IPR-4071: Flows page search and filters

2026-10-31 · dev-c · updated 2026-12-10: done

The Onboarding Flows page (`onboarding-page.component`) has:

- a search box that filters by the new hire's name as you type;
- a Status filter (Created, Created — Unresolved, Completed). By default only active flows show (Created and Created — Unresolved);
- a Responsible HR filter (the flow's responsible person, from IPR-4031). By default it selects the signed-in user when they are a responsible person;
- both filters use the shared `app-multi-select-filter` (IPR-4009), like the HR filter on Employees and Promotions;
- search and filters combine and are kept in the URL (`searchTerm`, `status`, `responsible`). With no match the page says "No flows match your filters" instead of "No onboarding flows yet".

Filtering happens in the browser on the full list from `GET /api/onboarding/flows`, which isn't paged. Move it to the server only if the list gets too big for that.
