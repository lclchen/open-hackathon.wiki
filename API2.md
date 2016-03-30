### Query user likes

``` GET /api/user/hackathon/like?user_id=<int:user_id>```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
user_id|string|query|No|user_id to query his hackathon_like

##### Response Sample
```json
{
"items": [
		{
		"create_time": 1457944487732,
		"emails": [],
		"id": "56e677a8b5f5e70ad5aabdf1",
		"is_super": true,
		"login_times": 14,
		"name": "admin",
		"nickname": "admin",
		"online": false,
		"remark": null,
		"role": 1,
		"update_time": 1457944487732
		}
	],	
"page": 1,
"per_page": 20,
"total": 1
}
```
