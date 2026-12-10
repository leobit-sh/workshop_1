# CarriedFromPromotionId means two different things

2026-10-16 · dev-a · verified 2026-10-27 · updated 2026-12-10

`EmployeeActivityEntity.CarriedFromPromotionId` is set by two writers in `PromotionActivitiesService`, and the code comments only describe the first:

- **Carry-over clone.** `AddCarryOverAsync` copies surplus points onto the next promotion as a new row, always `Approved`.
- **Adopted pending activity.** `AdoptOrphanedAsync`, called when a promotion is created, moves the employee's `SelfReported` activities from a finished promotion to the new one and sets the flag to the old promotion's id. They show under "carried" on the promotion page (`PromotionMapper` maps `IsCarriedOver` from the flag). Activities that had no promotion are attached too, without the flag.

What follows:

- Reads that filter `CarriedFromPromotionId == null` (the employee's own list in `EmployeeActivitiesService` and `EmployeeActivityData`) also hide adopted activities from the employee.
- To exclude clones, check the status: a clone is never `SelfReported` or `Planned`. Don't block a write path on the flag alone; that blocks adopted activities by mistake.
- `RevertApprovalAsync` does block on the flag (`CarriedOverNotRevertible`), so an adopted activity that was approved later can't be reverted. That is the case above; not fixed yet.
- `DeleteAllForPromotionsAsync` deletes every activity of the promotions soft-deleted because the employee left, whatever its status or flag. Promotions are deleted nowhere else.
