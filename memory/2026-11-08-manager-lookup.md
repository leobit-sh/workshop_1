# Manager emails: who gets resolved

2026-11-08 · dev-a · corrected 2026-12-10

Since IPR-4126, `EmailService` finds the HR manager and the project manager by id: `IEmployeeLookup.GetByIdAsync(employee.HrManagerId / ManagerId)`.

- `IEmployeeLookup.GetByIdAsync` returns active employees only, so a manager who has left isn't resolved and gets no email. The first version of this note said the opposite.
- Former employees resolve through `GetNamesByIdsAsync` and `GetActiveFlagsByIdAsync`, which read the full Employee API list so names in history screens still show. Use those for display, and `GetByIdAsync` to find someone to contact.
- `GetEmailsByFullNamesAsync` and `FindSingleEmailByName` are gone.
- Namesakes: the Employee API leaves the manager id empty when the name is ambiguous, so LeoHR has no "exactly one match" check of its own.
- An unresolved role is dropped with a warning (`Email {TemplateId} for employee {EmployeeId} is sent without {Role}: no active person found`). If no To recipient is left, the send fails with a `BusinessRuleError` (400).

Why: with name matching, a renamed manager or a namesake made emails go out without them.

See also the 11-05 note, "Managers are found by Employee API id, not by name".
