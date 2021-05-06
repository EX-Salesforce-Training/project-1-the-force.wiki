### API Name: Shuttle__c

| Label | Api Name | Data Type | Notes |
| ----- | -------- | --------- | ----- |
| Created By | CreatedById | Lookup(User)			
| Mining Site | Mining_Site_List__c | Picklist (Multi-Select)				
| Last Modified By | LastModifiedById | Lookup(User)			
| Mining Site | Mining_Site__c | Lookup(Mining Site)
| Mothership | Mothership__c | Master-Detail(Mothership)
| Shuttle Name | Name | Text(80)