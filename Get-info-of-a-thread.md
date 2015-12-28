##Get info of a thread:
**URL:**	https://www.facebook.com/ajax/mercury/thread_info.php <br />
**Method:**	POST <br />
**Data:**

| Parameter					| Value 		| Type	|
| ---						| --- 			| ---	|
| __a						| 1			| str	|
| __req						| `<request number>`	| str	|
| __rev						| `<revision number>`	| str	|
| __user					| `<user ID>`		| str	|
| fb_dtsg					| `<facebook digest>`	| str	|
| ttstamp					| `<ttstamp>`		| str	|
|						|			|	|
| messages[user_ids][`<user ID>`][offset]	| `<offset>`		| int	|
| messages[user_ids][`<user ID>`][limit]	| `<amount>`		| int	|
| messages[user_ids][`<user ID>`][timestamp]	| `<timestamp>`		| str	|