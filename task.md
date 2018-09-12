The schema of task if defined as:  

Field       | Type     | Required to post
--- | --- | --- 
id          | int      | No (database will create this field)
type        | str      | Yes
name        | str      | Yes
description | str      | No
config      | dict     | Yes
status      | string   | No (managed by database)
priority    | int      | No (Greater value means higher priority)
life_span   | int      | No (Seconds)
max_tries   | int      | No 
submitted   | str      | No (managed by database)
last_updated| str      | No (managed by database)
comment     | list     | No
user        | str      | No

Example python codes for posting skeletonize task to database:  

```python
from neutuse import post_task

addr = 'http://127.0.0.1:5000'

task = {
'type': 'dvid',
'name': 'skeletonzie',
'config': {'input': url_for_body_in_dvid, 'force_update': True, 'bodyid':1}
}

post_task(addr, task)

```