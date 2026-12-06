# Customer_Rating-Complaint_Resolution
Collect ratings after each job and resolve complaints quickly.

A Salesforce CRM project for **HomeEase Services**, a home and field services company. It collects a customer rating after each job and helps the team resolve complaints quickly.

**Name:** Dharmika Velaga
**Platform:** Salesforce Developer Edition

## Problem
Customer ratings and complaints were not recorded in one place. Poor ratings were not sent to anyone, so unhappy customers waited longer for a reply, and managers could not see which complaints were most common.

## What the project does
- Records a customer rating (1 to 5) and the job reference for every job
- Classifies each complaint by type (Technician Late, Poor Workmanship, Billing Issue, Technician Behaviour, Damage to Property, Other)
- Rejects ratings outside 1 to 5 and requires Case Origin on every case
- Automatically sends low ratings to the **Complaint Resolution Queue** with **High** priority
- Shows complaints by type in a report and a dashboard

## How it works
1. An agent creates a Case (for example, "Job feedback #1") with a rating and complaint type.
2. Validation checks the rating and the Case Origin.
3. A flow named **Case Low Rating Escalation** runs when the case is saved. A low rating sets the priority to High and assigns the case to the queue.
4. The **Complaints By Type** report and the **Complaint Overview** dashboard update with the new data.

## What was built
| Item | Details |
|---|---|
| Object | Case, with custom fields Job Reference, Rating, Complaint Type and Resolution Notes |
| Queue | Complaint Resolution Queue |
| Validation | Rating must be a whole number from 1 to 5; Case Origin is required |
| Flow | Case Low Rating Escalation (record-triggered, Active) |
| Report | Complaints By Type |
| Dashboard | Complaint Overview |

## Testing
| Test | Result |
|---|---|
| Rating 5 gives Medium priority and the owner stays the user | Pass |
| Rating 1 gives High priority and the owner is the queue | Pass |
| Rating 7 is rejected with an error message | Pass |
| Empty Case Origin is rejected | Pass |
| Report shows 12 records and the dashboard displays the data | Pass |


## Future ideas
- Send customers a survey link after each job
- Email or SMS alerts for the queue
- A customer portal or mobile app

