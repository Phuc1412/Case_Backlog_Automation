1. Case Assignment flow:
- Trigger: Assigned case email sent to reviewer arrives
- Flow:
    . Convert email HTML to text
    . Collect Ticket ID
    . Collect assigned user
    . List all current backlog records
    . Filter matching Case ID from email and backlog sheet
    . Logic for adding non-exsisting Case ID: If the ID is non-exsist, add record. Else do nothing

2. Case Aging and Reminder flow:
- Trigger: Scheduled task per day
- Flow: 
    . List all current backlog records
    . Loop checking and couting case age per day
    . Send out reminder over email after 7 days from the last review

3. Case Review flow:
- Trigger: Review form submitted
- Flow:
    . Get response details
    . List all current backlog records
    . Filter matching Case ID from submitted form and backlog sheet
    . Logic if there is an exsisitng Case ID: update the exsisting record. Otherwise, add new record

4. Case Close and Archive flow:
- Trigger: Closing email sent to reviewer arrives
- Flow:
    . Convert email HTML to text
    . Collect Ticket ID
    . List all current backlog records
    . Filter matching Case ID from email and backlog sheet
    . Logic for removing closed Case ID: If the ID is esxist, remove from backlog and move to archive. Else do noting

5. Sync Excel DB to MS list report
- Trigger: Scheduled task per 4hrs
- Flow:
    . Get all Report items
    . List all current backlog records
    . First loop: Reference each Excel DB ID with Report ID, if Excel ID match Report ID, update the exsisting record, otherwise, create new record
    . Get all Report items again only after the first loop completed
    . Second loop: Reference each Report ID with Excel DB ID, if If Report ID missmatch with Excel DB ID, delete the record, otherwise, do nothing