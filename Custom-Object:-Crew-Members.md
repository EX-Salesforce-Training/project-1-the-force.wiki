### API Name: Crew__c

| Label | Api Name | Data Type | Notes |
| ----- | -------- | --------- | ----- |
| Created By | CreatedByID  | Lookup(user) |
| Last Modified By | LastModifiedById| 	Lookup(User) |
| Owner | OwnerID | Lookup(User,Group) |
| Crew Member ID# | Crew_Member_ID__c | Auto Number
| Crew Member Name | Name | Text(80)
| Designation | Designation__c | Picklist
| DNA Test | DNA_Test__c | Checkbox
| Squad | Crew_List__c  | Picklist |
| Rig | Rig__c | Lookup(Rig)