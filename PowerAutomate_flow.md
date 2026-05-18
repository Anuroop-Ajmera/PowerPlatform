# Power Automate Flow: Admin Decision Email Notifications

This guide describes the Power Automate flow to send notification emails when an admin approves or rejects a pending `Custom_9Columns` record.

## Flow name suggestion
- `AdminDecisionEmailFlow`

## Trigger
- Power Apps trigger

## Flow inputs
Add these parameters to the Power Apps trigger:
- `RecordId` (Text)
- `RequestorEmail` (Text)
- `AdminComments` (Text)
- `Decision` (Text)

## Actions
1. **Get record details**
   - Action: `Dataverse - Get a row by ID`
   - Table name: `Custom_9Columns`
   - Row ID: `RecordId`
   - Use this action to retrieve the full request record fields for the approval/rejection email body.

2. **Condition**
   - Expression: `Decision` equals `Approved`

### If yes (Approved)
Add these actions:
- `Send an email (V2)` or `Office 365 Outlook - Send an email`.
- To: `RequestorEmail; abcd@gmail.com` (or use your team distribution list plus the requester email).
- Subject:
  - `Request Approved: @{triggerBody()?['RecordId']}`
- Body:
  ```html
  <p>The following request has been approved:</p>
  <ul>
    <li><strong>Record ID:</strong> @{triggerBody()?['RecordId']}</li>
    <li><strong>Capability:</strong> @{outputs('Get_a_row_by_ID')?['body/new_Capability']}</li>
    <li><strong>Requester Email:</strong> @{outputs('Get_a_row_by_ID')?['body/new_RequesterEmail']}</li>
    <li><strong>GHI:</strong> @{outputs('Get_a_row_by_ID')?['body/new_GHI']}</li>
    <li><strong>JKL:</strong> @{outputs('Get_a_row_by_ID')?['body/new_JKL']}</li>
    <li><strong>MNO:</strong> @{outputs('Get_a_row_by_ID')?['body/new_MNO']}</li>
    <li><strong>PQR:</strong> @{outputs('Get_a_row_by_ID')?['body/new_PQR']}</li>
    <li><strong>STU:</strong> @{outputs('Get_a_row_by_ID')?['body/new_STU']}</li>
    <li><strong>VWX:</strong> @{outputs('Get_a_row_by_ID')?['body/new_VWX']}</li>
    <li><strong>YZA:</strong> @{outputs('Get_a_row_by_ID')?['body/new_YZA']}</li>
    <li><strong>Admin Comments:</strong> @{triggerBody()?['AdminComments']}</li>
  </ul>
  <p>Review the record in Dataverse or the app as needed.</p>
  ```

### If no (Rejected)
Add these actions:
- `Send an email (V2)` or `Office 365 Outlook - Send an email`.
- To: `RequestorEmail; abcd@gmail.com`
- Subject:
  - `Request Rejected: @{triggerBody()?['RecordId']}`
- Body:
  ```html
  <p>Your request has been rejected.</p>
  <ul>
    <li><strong>Record ID:</strong> @{triggerBody()?['RecordId']}</li>
    <li><strong>Capability:</strong> @{outputs('Get_a_row_by_ID')?['body/new_Capability']}</li>
    <li><strong>Requester Email:</strong> @{outputs('Get_a_row_by_ID')?['body/new_RequesterEmail']}</li>
    <li><strong>GHI:</strong> @{outputs('Get_a_row_by_ID')?['body/new_GHI']}</li>
    <li><strong>JKL:</strong> @{outputs('Get_a_row_by_ID')?['body/new_JKL']}</li>
    <li><strong>MNO:</strong> @{outputs('Get_a_row_by_ID')?['body/new_MNO']}</li>
    <li><strong>PQR:</strong> @{outputs('Get_a_row_by_ID')?['body/new_PQR']}</li>
    <li><strong>STU:</strong> @{outputs('Get_a_row_by_ID')?['body/new_STU']}</li>
    <li><strong>VWX:</strong> @{outputs('Get_a_row_by_ID')?['body/new_VWX']}</li>
    <li><strong>YZA:</strong> @{outputs('Get_a_row_by_ID')?['body/new_YZA']}</li>
    <li><strong>Reason:</strong> @{triggerBody()?['AdminComments']}</li>
  </ul>
  <p>Please contact the admin team if you need assistance.</p>
  ```

## Power Apps integration
1. In Power Apps, open the app and select `Action` → `Power Automate`.
2. Add `AdminDecisionEmailFlow` as a data source.
3. Use the flow in the admin modal buttons.

### Example `ButtonApprove.OnSelect`
```powerapps
Patch(
  Custom_9Columns,
  _selectedAdminRecord,
  {
    new_ApprovalStatus: { Value: "Approved" },
    new_Comments: TextInputAdminComments.Text
  }
);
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

### Example `ButtonReject.OnSelect`
```powerapps
Patch(
  Custom_9Columns,
  _selectedAdminRecord,
  {
    new_ApprovalStatus: { Value: "Rejected" },
    new_Comments: TextInputAdminComments.Text
  }
);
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

## Notes
- If the requestor email is stored in a different field, replace `new_UserEmail` with the correct field name.
- If the development team uses a distribution list, use that list in the Approved branch.
- If the flow needs more data than the trigger provides, use the optional Dataverse `Get a row by ID` action.
- For better error handling, inspect the flow return value in Power Apps and show a notification if the email call fails.
