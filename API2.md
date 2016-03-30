### Query user likes

``` GET /api/user/hackathon/like?user_id=<int:user_id>```
##### Request
Parameter|Type|Scope|Required|Description
---|---|---|---|---
user_id|string|query|No|user_id to query his hackathon_like

##### Response Sample
```json
[
    {
        "assets": {}, 
        "create_time": 1458095525141, 
        "deleted": false, 
        "hackathon": "56e8c5eef9a2f30d9117e0fa", 
        "hackathon_info": {
            "awards": [
                {
                    "award_url": "http://test.award", 
                    "description": "award1", 
                    "id": "1f517a2d-39b6-40d0-a189-11106cc1ee39", 
                    "level": 1, 
                    "name": "testaward1", 
                    "quota": 1
                }
            ], 
            "azure_keys": [], 
            "banners": [], 
            "config": {
                "login_provider": 0
            }, 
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
            "organizers": [
                {
                    "description": "no", 
                    "homepage": "http://a.com", 
                    "id": "8b5ae9a0-187b-4444-8907-0d35a621285c", 
                    "logo": "http://a.com", 
                    "name": "test"
                }
            ], 
            "partners": [
                {
                    "description": "nob", 
                    "homepage": "http://b.com", 
                    "id": "d4e4d139-d679-4f2b-affe-c6294897071b", 
                    "logo": "http://b.com", 
                    "name": "test2"
                }
            ], 
            "registration_end_time": 1480291200000, 
            "registration_start_time": 1456790400000, 
            "ribbon": "guanggao", 
            "short_description": "jianjie", 
            "status": 1, 
            "tags": [], 
            "templates": [], 
            "type": 1, 
            "update_time": 1458878348008
        }, 
        "id": "56e8c5eef9a2f30d9117e0fb", 
        "like": true, 
        "remarks": "creator", 
        "role": 1, 
        "status": 3, 
        "update_time": 1458095525141, 
        "user": "56e677a8b5f5e70ad5aabdf1"
    }
]
```

### Current user like current hackathon

``` POST /api/user/hackathon/like```

##### Response Sample
```json
{
    "code": 200, 
    "message": ""
}

```

### Current user unlike current hackathon

``` DELETE /api/user/hackathon/like```

##### Response Sample
```json
{
    "code": 200, 
    "message": ""
}

```