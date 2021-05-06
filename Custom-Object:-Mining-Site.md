### API Name: Mining_Site__c

| Label | Api Name | Data Type | Notes |
| ----- | -------- | --------- | ----- |
| Created By | CreatedByID  | Lookup(user) |
| Last Modified By | LastModifiedById| 	Lookup(User) |
| Owner | OwnerId | Lookup(User,Group) |
| Inventory | Inventory__c | Lookup(Inventory)	|
| Mining Site Name | Name | Text(80)
| Mothership | Mothership__c | Lookup(Mothership)
| Shuttle | Shuttle__c | Lookup(Shuttle)