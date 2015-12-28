##Get thread list:
**URL:**	https://www.facebook.com/ajax/mercury/threadlist_info.php <br />
**Method:**	POST <br />
**Data:**

| Parameter	| Value 		| Type	|
| ---		| --- 			| ---	|
| __a		| 1			| str	|
| __req		| `<request number>`	| str	|
| __rev		| `<revision number>`	| str	|
| __user	| `<user ID>`		| str	|
| fb_dtsg	| `<facebook digest>`	| str	|
| ttstamp	| `<ttstamp>`		| str	|
|		|			|	|
| client	| mercury		| str	|
| inbox[offset]	| `<offset>`		| int	|
| inbox[limit]	| `<amount>`		| int	|