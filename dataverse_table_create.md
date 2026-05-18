# Dataverse table: Custom_9Columns

Purpose: Table with 9 columns (6 text, 1 number, 2 date/time with timestamp).

Columns (Display Name → Schema name → Type / settings):
- ABC → new_ABC → Single Line of Text (Max Length: 100)
- DEF → new_DEF → Single Line of Text (Max Length: 100)
- GHI → new_GHI → Single Line of Text (Max Length: 100)
- JKL → new_JKL → Single Line of Text (Max Length: 100)
- MNO → new_MNO → Single Line of Text (Max Length: 100)
- PQR → new_PQR → Single Line of Text (Max Length: 100)
- Capability → new_Capability → Single Line of Text (Max Length: 100)
- Requester Email → new_RequesterEmail → Single Line of Text (Max Length: 100)
- STU → new_STU → Decimal Number (Precision: 2) — change to Whole Number or Floating as needed
- VWX → new_VWX → Date and Time (Behavior: UserLocal) — includes time component
- YZA → new_YZA → Date and Time (Behavior: UserLocal) — includes time component
- Approval Status → new_ApprovalStatus → Choice (e.g. Approved, Rejected) or Single Line of Text if you want freeform status
- Comments → new_Comments → Multiple Lines of Text
- Status → new_Status → Choice (Pending, WIP, Closed) — set the default value to Pending

Create this table in the Maker portal (quick steps):
1. Open Power Apps Maker portal: https://make.powerapps.com and sign into the environment where you want the table.
2. In the left nav choose Dataverse → Tables → + New table.
3. Set Display name to `Custom_9Columns` and Plural name as you prefer. Keep the Primary Name field (default) or change if desired.
4. After creating the table, open it and go to the Columns tab.
5. Use + Add column to add each column from the list above. For text columns choose Text → Single line of text and set the max length. For STU choose Number → Decimal Number (or choose Whole Number if you prefer integers) and set precision. For VWX and YZA choose Date and time and enable the time component (Date and time behavior: UserLocal or Time-Zone Independent as required).
6. Save each column, then publish the table (there is a Save table / Publish action).
7. (Optional) Configure views, forms and permissions as needed for your app or users.

Notes & recommendations:
- Use the `new_` prefix for schema names so they are unique in the environment; replace `new_` with your organization prefix if you have one.
- If `STU` will only contain integers, choose `Whole Number` for smaller storage and simpler validation.
- For date/time that must be consistent regardless of user timezone, choose `Time-Zone Independent` behavior; otherwise use `UserLocal`.

If you want, I can generate a PowerShell / Web API script to create this table programmatically — tell me if you prefer `PowerShell (XRM Tooling)`, `Dataverse Web API` or `Power Platform CLI` and I'll add it.
