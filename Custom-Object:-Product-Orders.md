### API Name: Product_Orders__c

| Label | Api Name | Data Type | Notes |
| ----- | -------- | --------- | ----- |
| Created By | CreatedByID  | Lookup(user) |
| Last Modified By | LastModifiedById| 	Lookup(User) |
| Account | Account__c | Master-Detail(Account) |
| Inventory Type | Inventory_Type__c | Formula (Text) |
| Inventory | Inventory__c | Master-Detail(Inventory) |
| Inventory Weight | Inventory_Weight__c | Formula (Number) |
| Purchase Order Number | Name | Auto Number |
| Rejected | Rejected__c | Checkbox |
| Status | Status__c | Picklist |

| Controlling Field | Dependent Field |
| ---------------- | ------------- |
| Rejected | Status 