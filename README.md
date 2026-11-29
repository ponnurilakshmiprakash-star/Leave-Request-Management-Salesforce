# Leave Request Management System (Salesforce)

A leave request app built on the Salesforce Platform in a Trailhead Playground (Developer Edition) org. Applicants submit leave requests, each request moves through a status (Pending, Approved or Rejected), a validation rule enforces the leave policy, and a report summarises all requests.

Built declaratively with point-and-click tools (Object Manager, Flow Builder, Report Builder). No Apex code.

## What I built

| Component | Name | What it does |
|---|---|---|
| Custom object | `Leave_Request__c` | Stores one record per leave request |
| Field | Applicant Name (`Applicant_Name__c`, Text 100) | Who is requesting leave |
| Field | Leave Type (`Leave_Type__c`, Picklist) | Type of leave, for example Sick |
| Field | Number of Days (`Number_of_Days__c`, Number) | Length of the leave |
| Field | Status (`Status__c`, Picklist) | Pending, Approved or Rejected |
| Field | Duration Category (`Duration_Category__c`, Text 50) | Short, Medium or Long |
| Validation rule | `Prevent_Approval_More_Than_5_Days` | Blocks setting Status to Approved for requests longer than 5 days. Error shown on the Status field: *"Leave requests exceeding 5 days cannot be approved"* |
| Flow | Set Leave Request Pending (autolaunched, active) | Puts leave requests into the Pending status |
| Report | Leave Requests Report | Groups requests by Status, with a donut chart, subtotals and a grand total of leave days |

## Screenshots

### Custom object fields
![Fields and relationships of the Leave Request object](screenshots/01-fields-and-relationships.png)

### Validation rule
![Prevent_Approval_More_Than_5_Days validation rule](screenshots/02-validation-rule.png)

### Flow
![Set Leave Request Pending flow in the Flows list](screenshots/03-flow.png)

### Report: requests by status
![Leave Requests Report donut chart](screenshots/04-report-chart.png)

![Leave Requests Report table grouped by status](screenshots/05-report-table.png)

### A leave request record
![Leave Request record detail page](screenshots/06-leave-request-record.png)

## Testing

I created sample requests covering every status:

| Applicant | Leave type | Days | Duration category | Status |
|---|---|---|---|---|
| Test Student | Sick | 3 | Medium | Pending |
| Test Student | Sick | 2 | Short | Approved |
| Test Student | Sick | 6 | Long | Rejected |

The 6-day request is over the 5-day limit, so the validation rule prevents it from being approved.

## What I learned

- Modelling a business process with a custom object, custom fields and picklists
- Enforcing a company policy with a validation rule instead of relying on users
- Automating a routine update with Flow
- Summarising data with a grouped report and chart
