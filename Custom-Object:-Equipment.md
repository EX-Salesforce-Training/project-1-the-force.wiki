### API Name: Equipment__c

| Label | Api Name | Data Type | Notes |
| ----- | -------- | --------- | ----- |
| Created By | CreatedByID  | Lookup(user) |
| Last Modified By | LastModifiedById| 	Lookup(User) |
| Equipment Type | Equipment_Type__c | Picklist
| Quantity | Quantity__c | Number(18, 0)
| Rig | Rig__c | Master-Detail(Rig)
| Equipment # | Name | Auto Number