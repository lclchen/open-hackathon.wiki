# Admin API

### Query all users

``` GET /api/admin/user/list?keyword=<string:keyword>&page=<int:page>&per_page=<int:per_page>```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
keyword|string|query|No|keyword of user's name, nickname or emails
page|int|query|No|the number of pages
per_page|int|query|No|number of items shown in each page

##### Response
Parameter|Type|Description
---|---|---
items|list|list of matched users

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
role|int|body|Yes|`1`admin, `2`judge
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
role|int|body|No|`1`admin, `2`judge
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


### List all registered users of a hackathon

``` GET /api/admin/registration/list```

##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
hackathon_name|string|header|Yes|hackathon_name

##### Response Sample
```json
[
    {
        "assets": [], 
        "create_time": 1458721344627, 
        "deleted": false, 
        "hackathon": "56e8c5eef9a2f30d9117e0fa", 
        "id": "56f25d70f9a2f3490b78eceb", 
        "like": true, 
        "remark": "test", 
        "role": 3, 
        "status": 3, 
        "update_time": 1458721344627, 
        "user": {
            "avatar_url": "http://q.qlogo.cn/...", 
            "create_time": 1458525394935, 
            "emails": [], 
            "id": "56ef556ef9a2f32cb2224f9d", 
            "is_super": false, 
            "login_times": 1, 
            "name": "\uffe1\u98db\u8e8d\u3005", 
            "nickname": "\uffe1\u98db\u8e8d\u3005", 
            "online": true, 
            "openid": "2AB1FFEBCB0E5C415AF4D15A199BD9E6", 
            "provider": "qq", 
            "update_time": 1458525394935
        }
    }
]
```

### Update a registered user of a hackathon

``` PUT /api/admin/registration```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
id|string|body|Yes|object_id of user_hackathon
status|int|body|Yes|`0`unaudit, `1`audit_pass, `2`audit_refuse, `3`auto_pass (see HACK_USER_STATUS)

##### Response Sample
```json
{
    "assets": [], 
    "create_time": 1458721344627, 
    "deleted": false, 
    "hackathon": "56e8c5eef9a2f30d9117e0fa", 
    "id": "56f25d70f9a2f3490b78eceb", 
    "like": true, 
    "remark": "test", 
    "role": 3, 
    "status": 2, 
    "update_time": 1458724910507, 
    "user": "56ef556ef9a2f32cb2224f9d"
}
```

### Delete an registered user from a hackathon

``` DELETE /api/admin/registration```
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

### Get detail of a hackathon

``` GET /api/admin/hackathon```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
hackathon_name|string|header|Yes|hackathon_name

##### Response Sample
```json
{
    "awards": [], 
    "azure_keys": [], 
    "banners": [], 
    "config": {}, 
    "create_time": 1458095525141, 
    "creator": "56e677a8b5f5e70ad5aabdf1", 
    "description": "<p>xiangqing</p>", 
    "display_name": "test1", 
    "event_end_time": 1480291200000, 
    "event_start_time": 1456790400000, 
    "id": "56e8c5eef9a2f30d9117e0fa", 
    "judge_end_time": 1482969600000, 
    "judge_start_time": 1456790400000, 
    "name": "test1", 
    "organizers": [], 
    "partners": [], 
    "registration_end_time": 1480291200000, 
    "registration_start_time": 1456790400000, 
    "ribbon": "guanggao", 
    "short_description": "jianjie", 
    "stat": {
        "register": 5
    }, 
    "status": 1, 
    "tags": [], 
    "templates": [], 
    "type": 1, 
    "update_time": 1458717371334, 
    "user": {
        "create_time": 1457944487732, 
        "emails": [], 
        "id": "56e677a8b5f5e70ad5aabdf1", 
        "is_admin": true, 
        "is_super": true, 
        "login_times": 14, 
        "name": "admin", 
        "nickname": "admin", 
        "online": false, 
        "update_time": 1457944487732
    }
}
```

### Create an organizer to a hackathon
``` POST /api/admin/hackathon/organizer```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
name|string|body|Yes|name of organizer
description|string|body|Yes|description
homepage|string|body|Yes|homepage
logo|string|body|Yes|logo
organization_type|int|body|Yes|`1`organization, `2`partner

##### Response Sample
```json
{
    "code": 200, 
    "message": ""
}
```

### Update an organizer of a hackathon
``` PUT /api/admin/hackathon/organizer```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
id|string|body|Yes|uuid of organization (see class Organization in hmongo)
name|string|body|No|name of organizer
description|string|body|No|description
homepage|string|body|No|homepage
logo|string|body|No|logo
organization_type|int|body|No|`1`organization, `2`partner

##### Response Sample
```json
{
    "code": 200, 
    "message": ""
}
```

### Delete an organizer of a hackathon
``` DELETE /api/admin/hackathon/organizer```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
id|string|query|Yes|uuid of organization (see class Organization in hmongo)

##### Response Sample
```json
{
    "code": 200, 
    "message": ""
}
```

### Get awards' setting list of a hackathon

``` GET /api/admin/hackathon/award/list```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
hackathon_name|string|header|Yes|hackathon_name

##### Response Sample
```json
[
    {
        "award_url": "http://test.award", 
        "description": "award1", 
        "id": "496f1cd8-2330-4edd-81cb-94cfa70b764b", 
        "level": 10, 
        "name": "testaward1", 
        "quota": 1
    }, 
    {
        "award_url": "http://test.award", 
        "description": "award1", 
        "id": "9a2ca217-e777-49a8-afd8-a3eaa50ac0a4", 
        "level": 7, 
        "name": "testaward1", 
        "quota": 7
    }, 
    {
        "award_url": "http://test.award", 
        "description": "award1", 
        "id": "1f517a2d-39b6-40d0-a189-11106cc1ee39", 
        "level": 1, 
        "name": "testaward1", 
        "quota": 1
    }
]
```

### Create an award to a hackathon
``` POST /api/admin/hackathon/award```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
name|string|body|Yes|name of award
description|string|body|Yes|description
level|int|body|Yes|`1` to `10`
quota|int|body|Yes|quota
award_url|string|body|Yes|award_url

##### Response Sample
```json
{
    "code": 200, 
    "message": ""
}
```

### Update an award of a hackathon
``` PUT /api/admin/hackathon/award```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
id|string|body|Yes|uuid of award
name|string|body|No|name of organizer
description|string|body|No|description
level|int|body|No|`1` to `10`
quota|int|body|No|quota
award_url|string|body|No|award_url

##### Response Sample
```json
{
    "code": 200, 
    "message": ""
}
```

### Delete an award of a hackathon
``` DELETE /api/admin/hackathon/award```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
id|string|query|Yes|uuid of award

##### Response Sample
```json
{
    "code": 200, 
    "message": ""
}
```

### Get teams list of a hackathon

``` GET /api/admin/team/list```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
hackathon_name|string|header|Yes|hackathon_name

##### Response Sample
```json
[
    {
        "assets": {}, 
        "awards": [], 
        "create_time": 1458870016024, 
        "hackathon": "56e8c5eef9a2f30d9117e0fa", 
        "id": "56f49a68f9a2f34bc620283b", 
        "is_admin": true, 
        "is_frozen": true, 
        "is_leader": false, 
        "is_member": false, 
        "leader": {
            "avatar_url": "http://q.qlogo.cn...", 
            "create_time": 1458525394935, 
            "emails": [], 
            "id": "56ef556ef9a2f32cb2224f9d", 
            "is_super": false, 
            "login_times": 1, 
            "name": "\uffe1\u98db\u8e8d\u3005", 
            "nickname": "\uffe1\u98db\u8e8d\u3005", 
            "online": true, 
            "openid": "2AB1FFEBCB0E5C415AF4D15A199BD9E6", 
            "provider": "qq", 
            "update_time": 1458525394935
        }, 
        "logo": "http://q.qlogo.cn/qqapp/...", 
        "member_count": 1, 
        "members": [
            {
                "join_time": 1458870888852, 
                "status": 1, 
                "user": "56ef556ef9a2f32cb2224f9d"
            }
        ], 
        "name": "\uffe1\u98db\u8e8d\u3005", 
        "scores": [], 
        "templates": [], 
        "update_time": 1458870016024, 
        "works": []
    }
]
```