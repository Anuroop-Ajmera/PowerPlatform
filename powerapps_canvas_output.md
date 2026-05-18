# Power Apps Canvas Screen Output

## Screen1
- Control: `LabelCapabilities`
- Text: `Capabilities`
- Control: `Dropdown1`
- Items:
  - "A"
  - "B"
  - "C"
  - "D"
  - "E"
- Control: `LabelRequesterEmail`
- Text: `Requester Email`
- Control: `TextInputRequesterEmail`
- Mode: `SingleLine`
- Control: `Button1`
- Text: `Continue`
- OnSelect formula:
  ```powerapps
  If(
    Dropdown1.Selected.Value = "A",
    Navigate(Screen2, ScreenTransition.None, { _selectedCapability: Dropdown1.Selected.Value, _requesterEmail: TextInputRequesterEmail.Text }),
    Dropdown1.Selected.Value = "B",
    Navigate(Screen3, ScreenTransition.None, { _selectedCapability: Dropdown1.Selected.Value, _requesterEmail: TextInputRequesterEmail.Text }),
    Dropdown1.Selected.Value = "C",
    Navigate(Screen4, ScreenTransition.None, { _selectedCapability: Dropdown1.Selected.Value, _requesterEmail: TextInputRequesterEmail.Text })
  )
  ```

## Screen2
- Control: `Label1`
- Text: `Raise a Request`
- Control: `ButtonHome`
- Text: `Home`
- OnSelect formula:
  ```powerapps
  Navigate(Screen1, ScreenTransition.None)
  ```

## Screen3
- Control: `Label2`
- Text: `B Selected`
- Control: `ButtonHome2`
- Text: `Home`
- OnSelect formula:
  ```powerapps
  Navigate(Screen1, ScreenTransition.None)
  ```
-
-- Add a form flow to collect the last 7 columns from the `Custom_9Columns` table --

- Control: `FormScreen3` (Edit form)
- DataSource: `Custom_9Columns` (Dataverse table)
- Item: `Defaults(Custom_9Columns)`
- Mode: `New`
- Fields (add these to the form in this order):
  - `GHI` → `new_GHI`
  - `JKL` → `new_JKL`
  - `MNO` → `new_MNO`
  - `PQR` → `new_PQR`
  - `STU` → `new_STU`
  - `VWX` → `new_VWX` (Date and time control — include time)
  - `YZA` → `new_YZA` (Date and time control — include time)

- Control: `ButtonSave`
- Text: `Save`
- OnSelect formula:
  ```powerapps
  If(
    FormScreen3.Mode = FormMode.New,
    SubmitForm(FormScreen3);
    // after Submit, navigate to ScreenReview to review before final submit
    Navigate(ScreenReview, ScreenTransition.None,
      {
        _tempRecord: FormScreen3.LastSubmit,
        _source: "Screen3",
        _selectedCapability: _selectedCapability,
        _requesterEmail: _requesterEmail
      }
    ),
    SubmitForm(FormScreen3)
  )
  ```

Form events / recommended formulas:
- `FormScreen3.OnSuccess`:
  ```powerapps
  // keep minimal — navigation handled by ButtonSave
  Notify("Form validated", NotificationType.Information)
  ```
- `FormScreen3.OnFailure` (optional):
  ```powerapps
  Notify("Save failed: " & FormScreen3.Error, NotificationType.Error)
  ```

Implementation notes for `Screen3`:
- Add the Dataverse data source via `View` → `Data sources` → `+ Add data` → search for `Custom_9Columns`.
- Insert an Edit form (`Insert` → `Forms` → `Edit`) and set its `DataSource` to `Custom_9Columns` and `Item` to `Defaults(Custom_9Columns)` so the form creates a new record.
 - The `Save` button submits the form; after a successful submit the app navigates to `ScreenReview` and passes the created record via a context variable `_tempRecord` (uses `FormScreen3.LastSubmit`).


## Screen4
- Control: `Label3`
- Text: `C Selected`
- Control: `ButtonHome3`
- Text: `Home`
- OnSelect formula:
  ```powerapps
  Navigate(Screen1, ScreenTransition.None)
  ```

-- Add a form flow to collect the last 7 columns from the `Custom_9Columns` table --

- Control: `FormScreen4` (Edit form)
- DataSource: `Custom_9Columns` (Dataverse table)
- Item: `Defaults(Custom_9Columns)`
- Mode: `New`
- Fields (add these to the form in this order):
  - `GHI` → `new_GHI`
  - `JKL` → `new_JKL`
  - `MNO` → `new_MNO`
  - `PQR` → `new_PQR`
  - `STU` → `new_STU`
  - `VWX` → `new_VWX` (Date and time control — include time)
  - `YZA` → `new_YZA` (Date and time control — include time)

- Control: `ButtonSave4`
- Text: `Save`
- OnSelect formula:
  ```powerapps
  If(
    FormScreen4.Mode = FormMode.New,
    SubmitForm(FormScreen4);
    // after Submit, navigate to ScreenReview to review before final submit
    Navigate(ScreenReview, ScreenTransition.None,
      {
        _tempRecord: FormScreen4.LastSubmit,
        _source: "Screen4",
        _selectedCapability: _selectedCapability,
        _requesterEmail: _requesterEmail
      }
    ),
    SubmitForm(FormScreen4)
  )
  ```

Form events / recommended formulas:
- `FormScreen4.OnSuccess`:
  ```powerapps
  Notify("Form validated", NotificationType.Information)
  ```
- `FormScreen4.OnFailure` (optional):
  ```powerapps
  Notify("Save failed: " & FormScreen4.Error, NotificationType.Error)
  ```

Implementation notes for `Screen4`:
- Add the Dataverse data source via `View` → `Data sources` → `+ Add data` → search for `Custom_9Columns`.
- Insert an Edit form (`Insert` → `Forms` → `Edit`) and set its `DataSource` to `Custom_9Columns` and `Item` to `Defaults(Custom_9Columns)` so the form creates a new record.
 - The `Save` button submits the form; after a successful submit the app navigates to `ScreenReview` and passes the created record via a context variable `_tempRecord` (uses `FormScreen4.LastSubmit`).

## ScreenReview (Combined review & final submit)
- Purpose: review a newly-created record (from `Screen3` or `Screen4`), allow going back to edit, and final Submit to persist/update the Dataverse record.
- Navigation: both `Screen3` and `Screen4` should navigate here after `SubmitForm(...)` with context:
  - `Navigate(ScreenReview, ScreenTransition.None, { _tempRecord: FormScreenX.LastSubmit, _source: "Screen3", _selectedCapability: _selectedCapability, _requesterEmail: _requesterEmail })` or
  - `Navigate(ScreenReview, ScreenTransition.None, { _tempRecord: FormScreenX.LastSubmit, _source: "Screen4", _selectedCapability: _selectedCapability, _requesterEmail: _requesterEmail })`

- Controls to add:
  - `DisplayFormReview` (Display form)
    - DataSource: `Custom_9Columns`
    - Item: `If(IsBlank(_tempRecord), First(Filter(Custom_9Columns, new_custom_9columnsid = /* provide id */)), _tempRecord)`
    - Fields: `new_Capability`, `new_RequesterEmail`, `new_GHI`, `new_JKL`, `new_MNO`, `new_PQR`, `new_STU`, `new_VWX`, `new_YZA`

  - `ButtonHome` — Text: `Home`
    - OnSelect: `Navigate(Screen1, ScreenTransition.None)`

  - `ButtonGoBack` — Text: `Go Back`
    - OnSelect formula:
      ```powerapps
      If(
        _source = "Screen3",
        Navigate(Screen3, ScreenTransition.None, { _editRecord: _tempRecord }),
        Navigate(Screen4, ScreenTransition.None, { _editRecord: _tempRecord })
      )
      ```

  - `ButtonSubmitFinal` — Text: `Submit`
    - OnSelect formula:
      ```powerapps
      // Patch the record, then show the in-app success/error modal
      Set(
        _patchedRecord,
        Patch(
          Custom_9Columns,
          LookUp(Custom_9Columns, new_custom_9columnsid = _tempRecord.new_custom_9columnsid),
          {
            new_Capability: _selectedCapability,
            new_RequesterEmail: _requesterEmail,
            new_GHI: DisplayFormReview.Updates.new_GHI,
            new_JKL: DisplayFormReview.Updates.new_JKL,
            new_MNO: DisplayFormReview.Updates.new_MNO,
            new_PQR: DisplayFormReview.Updates.new_PQR,
            new_STU: Value(DisplayFormReview.Updates.new_STU),
            new_VWX: DisplayFormReview.Updates.new_VWX,
            new_YZA: DisplayFormReview.Updates.new_YZA
          }
        )
      );

      If(
        CountRows(Errors(Custom_9Columns, _patchedRecord)) = 0,
        Set(_submitStatus, "Success"); Set(_submitRecord, _patchedRecord); Set(varShowResultModal, true); Notify("Saved", NotificationType.Success),
        Set(_submitStatus, "Error"); Set(varErrorMsg, First(Errors(Custom_9Columns, _patchedRecord)).Message); Set(varShowResultModal, true); Notify("Save failed", NotificationType.Error)
      )
      ```

Notes:
- The combined screen simplifies state handling: use `_source` to know which screen to return to for edits.
- To allow editing when going back, set the form `Item` on the original form screen to `_editRecord` when present: e.g. `FormScreen3.Item = If(IsBlank(_editRecord), Defaults(Custom_9Columns), _editRecord)` and similarly for `FormScreen4`.
- If your app cannot pass complex record objects between screens, pass the record id and use `LookUp` on `Custom_9Columns` in `ScreenReview` to fetch the record.



## Modal (in-app) implementation (recommended)
 - Purpose: show a lightweight, centered modal dialog for success/error instead of navigating away. This keeps users in context and is less disruptive than a full-screen result.

 - Variables used:
   - `varShowResultModal` (boolean) — controls modal visibility
   - `_submitStatus` — "Success" or "Error"
   - `_submitRecord` — patched/created record on success
   - `varErrorMsg` — error message string on failure

 - Submit button (on `ScreenReview`) — Patch then show modal:
 ```powerapps
 Set(
   _patchedRecord,
   Patch(
     Custom_9Columns,
     LookUp(Custom_9Columns, new_custom_9columnsid = _tempRecord.new_custom_9columnsid),
     {
       new_Capability: _selectedCapability,
       new_RequesterEmail: _requesterEmail,
       new_Capability: _selectedCapability,
       new_RequesterEmail: _requesterEmail,
       new_GHI: DisplayFormReview.Updates.new_GHI,
       new_JKL: DisplayFormReview.Updates.new_JKL,
       new_MNO: DisplayFormReview.Updates.new_MNO,
       new_PQR: DisplayFormReview.Updates.new_PQR,
       new_STU: Value(DisplayFormReview.Updates.new_STU),
       new_VWX: DisplayFormReview.Updates.new_VWX,
       new_YZA: DisplayFormReview.Updates.new_YZA
     }
   )
 );

 If(
   CountRows(Errors(Custom_9Columns, _patchedRecord)) = 0,
   Set(_submitStatus, "Success"); Set(_submitRecord, _patchedRecord); Set(varShowResultModal, true); Notify("Saved", NotificationType.Success),
   Set(_submitStatus, "Error"); Set(varErrorMsg, First(Errors(Custom_9Columns, _patchedRecord)).Message); Set(varShowResultModal, true); Notify("Save failed", NotificationType.Error)
 )
```

 - Modal controls and properties:
   - Container / background rectangle: `Visible = varShowResultModal`, semi-opaque fill to dim the app behind.
   - Modal card (centered): `Visible = varShowResultModal`.
   - Icon: `Icon` property: `If(_submitStatus = "Success", Icon.Check, Icon.Cancel)`; `Color` green/red accordingly.
   - Message label: `Text = If(_submitStatus = "Success", "Submission successful", "Submission failed: " & varErrorMsg)`
   - Optional details area: show selected `_submitRecord` fields, e.g. `"Record ID: " & _submitRecord.new_custom_9columnsid`.

 - Modal buttons (inside card):
   - `Close` — `OnSelect`: `Set(varShowResultModal, false); Navigate(Screen1, ScreenTransition.None)`
   - `Retry` (visible when `_submitStatus = "Error"`) — `OnSelect`: `Set(varShowResultModal,false); If(_source = "Screen3", Navigate(Screen3, None, { _editRecord: _tempRecord }), Navigate(Screen4, None, { _editRecord: _tempRecord }))`
  

 - Auto-close (optional): add a `Timer` with properties:
   - `AutoStart = varShowResultModal`
   - `Duration = 3000` (3s)
   - `Repeat = false`
   - `OnTimerEnd = If(_submitStatus = "Success", Set(varShowResultModal,false); Navigate(Screen1, ScreenTransition.None))`

 - Reusable component suggestion: implement the modal as a canvas component `ResultModal` with input properties `Visible`, `Status`, `Message`, `Record` and output events for `Close` / `Retry` / `View` so you can reuse it across screens.

This modal approach provides a clear, immediate UX and keeps users in the app context while still allowing a full-screen review workflow if you prefer longer detail pages or approval workflows.

## ScreenAdminReview
- Purpose: list all pending records from `Custom_9Columns`, let an admin select one record, review its details in a modal, add comments, and Approve or Reject.

- Controls to add:
  - `GalleryPendingRecords` (Vertical gallery)
    - DataSource: `Custom_9Columns`
    - Items: `Filter(Custom_9Columns, new_Status.Value = "Pending")`
    - Fields: show summary fields such as `new_ABC`, `new_DEF`, `new_GHI`, `new_Status`.
    - OnSelect: `Set(_selectedAdminRecord, ThisItem); Set(varShowAdminModal, true)`

  - `LabelAdminTitle` — Text: `Admin Review`
  - `ButtonRefresh` — Text: `Refresh`
    - OnSelect: `Refresh(Custom_9Columns)`
  - `ButtonHomeAdmin` — Text: `Home`
    - OnSelect: `Navigate(Screen1, ScreenTransition.None)`

- Admin modal controls and behavior:
  - Background rectangle: `Visible = varShowAdminModal`, semi-transparent fill.
  - Modal card: `Visible = varShowAdminModal`.
  - `LabelAdminModalTitle`: Text: `"Review request: " & _selectedAdminRecord.new_ABC`.
  - `DisplayFormAdmin` or labels to show record details:
    - DataSource: `Custom_9Columns`
    - Item: `_selectedAdminRecord`
    - Fields: `new_ABC`, `new_DEF`, `new_GHI`, `new_JKL`, `new_MNO`, `new_PQR`, `new_STU`, `new_VWX`, `new_YZA`, `new_ApprovalStatus`, `new_Comments`, `new_Status`
  - `TextInputAdminComments` — for admin comments
    - Default: `""`
    - HintText: `Enter review comments here...`

  - `ButtonApprove` — Text: `Approve`
    - OnSelect formula:
      ```powerapps
      Patch(
        Custom_9Columns,
        _selectedAdminRecord,
        {
          new_ApprovalStatus: { Value: "Approved" },
          new_Comments: TextInputAdminComments.Text
        }
      );
      // Send approval email to development team via Power Automate
      Set(
        _approveEmailResult,
        AdminDecisionEmailFlow.Run(
          _selectedAdminRecord.new_custom_9columnsid,
          _selectedAdminRecord.new_UserEmail,
          TextInputAdminComments.Text,
          "Approved"
        )
      );
      Set(varShowAdminModal, false);
      Refresh(Custom_9Columns);
      Notify("Request approved", NotificationType.Success)
      ```

  - `ButtonReject` — Text: `Reject`
    - OnSelect formula:
      ```powerapps
      Patch(
        Custom_9Columns,
        _selectedAdminRecord,
        {
          new_ApprovalStatus: { Value: "Rejected" },
          new_Comments: TextInputAdminComments.Text
        }
      );
      // Send rejection email to requestor via Power Automate
      Set(
        _rejectEmailResult,
        AdminDecisionEmailFlow.Run(
          _selectedAdminRecord.new_custom_9columnsid,
          _selectedAdminRecord.new_UserEmail,
          TextInputAdminComments.Text,
          "Rejected"
        )
      );
      Set(varShowAdminModal, false);
      Refresh(Custom_9Columns);
      Notify("Request rejected", NotificationType.Error)
      ```

  - `ButtonCancelAdmin` — Text: `Cancel`
    - OnSelect: `Set(varShowAdminModal, false)`

- Recommended admin screen logic:
  - Use `_selectedAdminRecord` to store the currently clicked pending item.
  - Keep `varShowAdminModal` false until a record is clicked.
  - After Approve or Reject, refresh `Custom_9Columns`. If status is managed elsewhere and not updated by this app, the record may still appear in the pending gallery until that source changes it.
  - If you want the admin to review one record at a time, limit selection to a single gallery item and open the modal with details.

- Optional: add a `LabelPendingCount` with `Text = "Pending requests: " & CountRows(Filter(Custom_9Columns, new_Status.Value = "Pending"))`.

## Power Automate: Admin decision email notifications
- Purpose: send notification emails when an admin approves or rejects a pending request.
- Create a Power Automate flow with a Power Apps trigger.
- Flow inputs:
  - `RecordId` (text)
  - `RequestorEmail` (text)
  - `AdminComments` (text)
  - `Decision` (text, values `Approved` or `Rejected`)

- Flow actions:
  1. (Optional) Get record from `Custom_9Columns` using `RecordId` if you need additional fields.
  2. Condition: if `Decision` equals `Approved`:
     - send email to development team
     - subject: `Request Approved: {RecordId}`
     - body: include request details and `AdminComments`
  3. Else (Rejected):
     - send email to requestor using `RequestorEmail`
     - subject: `Request Rejected: {RecordId}`
     - body: include rejection reason from `AdminComments`

- Power Apps integration:
  - Add the flow as a data source in Power Apps under `Action` → `Power Automate`.
  - Use the flow in the admin buttons as shown above.
  - If the record object uses a different email field name, replace `new_UserEmail` with the correct field.

- Example flow call in `ButtonApprove.OnSelect` / `ButtonReject.OnSelect`:
  ```powerapps
  AdminDecisionEmailFlow.Run(
    _selectedAdminRecord.new_custom_9columnsid,
    _selectedAdminRecord.new_UserEmail,
    TextInputAdminComments.Text,
    "Approved"
  )
  ```
*Note:* If your approval email should go to a team distribution list instead of `RequestorEmail`, configure that in the flow for the `Approved` branch.
