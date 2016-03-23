# Admin API

### Query all users

``` GET /api/admin/user/list?keyword=<string:keyword>&page=<int:page>     &per_page=<int:per_page>```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
keyword|string|query|Yes|id of the template
page|int|query|No|the number of page
per_page|int|query|No|number of items shows in each page

##### Response
Parameter|Type|Description
---|---|---
items|list|list of matched users

##### Response Sample
```json
{
"items": [
		{
		"create_time": 1457944487732
		"emails": [0]
		"id": "56e677a8b5f5e70ad5aabdf1"
		"is_super": true
		"login_times": 14
		"name": "admin"
		"nickname": "admin"
		"online": false
		"remark": null
		"role": 1
		"update_time": 1457944487732
		}
	]	
"page": 1
"per_page": 20
"total": 1
}
```

### List all admins of a hackathon

``` GET /api/admin/hackathon/adminstrator/list```

##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
hackathon_name|string|header|Yes|hackathon_name

##### Response Sample
```json
[
    {
        "assets": {}, 
        "create_time": 1458095525141, 
        "deleted": false, 
        "hackathon": "56e8c5eef9a2f30d9117e0fa", 
        "id": "56e8c5eef9a2f30d9117e0fb", 
        "like": true, 
        "remarks": "creator", 
        "role": 1, 
        "role_type": 1, 
        "status": 3, 
        "update_time": 1458095525141, 
        "user": "56e677a8b5f5e70ad5aabdf1", 
        "user_info": {
            "create_time": 1457944487732, 
            "emails": [], 
            "id": "56e677a8b5f5e70ad5aabdf1", 
            "is_super": true, 
            "login_times": 14, 
            "name": "admin", 
            "nickname": "admin", 
            "online": false, 
            "update_time": 1457944487732
        }
    }
]
```

### Add an admin to a hackathon

``` POST /api/admin/hackathon/adminstrator```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
id|string|body|Yes|object_id of the user
role|string|body|Yes|`1`admin, `2`judge
remark|string|body|Yes|remark

##### Response Sample
```json
{
    "code": 200, 
    "message": ""
}
```

### Update an admin of a hackathon

``` PUT /api/admin/hackathon/adminstrator```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
id|string|body|Yes|object_id of user_hackathon
role|string|body|No|`1`admin, `2`judge
remark|string|body|No|remark

##### Response Sample
```json
{
    "code": 200, 
    "message": "update hackathon admin successfully"
}
```

### Delete an admin of a hackathon

``` DELETE /api/admin/hackathon/adminstrator```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
id|string|query|Yes|object_id of user_hackathon

##### Response Sample
```json
{
    "code": 200, 
    "message": ""
}
```
