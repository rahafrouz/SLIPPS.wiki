## APIs description
All api urls start with $API_ROOT, in the format: `${API_ROOT}/${url}?param=${param_value}`

### Search APIs
#### 1. Simple search
A single search by keyword only (e.g search box in homepage)
* Request: _search?kw=your_keyword_
* Response: json
```json
{
  "took": 24,
  "timed_out": false,
  "_shards": {
    "total": 5,
    "successful": 5,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": 1,
    "max_score": 0.98382175,
    "hits":[
      {
        "_index":"slipps",
	"_type":"event",
	"_id":"1",
	"_score":0.98382175,
	"_source": {
	  "why_relevant": "ANSWER_B_WHY_RELEVANT 1",
	  "country": { "name": "Finland", "code": "FI" },
	  "@timestamp": "2018-04-02T18:54:16.815Z",
	  "keywords": [
	    {
		"kw_pkey": 1,
		"language_code": "en",
		"category": "basic",
		"kw_id": 1,
		"content": "Key word in English 1"
	    },
	    {
		"kw_pkey": 2,
		"language_code": "en",
		"category": "basic",
		"kw_id": 2,
		"content": "Key word in English 2"
	    }
	  ],
	  "@version": "1",
	  "description": "ANSWER_A_EVENT_DESCRIPTION 1",
	  "language": { "name": "English", "code": "en" },
	  "id": 1,
	  "short_desc": "1 - This is a short version of description to display..."
	}
      }
    ]
  }
}

```
#### 2. Advanced search
GET: "/api/advanced-search?"
* Filter request format
```python
 &country = country_code
 &language = lang_code
 &category = category_param
 &daterange = from_year, to_year
 &keywords_and = kw1,kw2
 &keywords_or = kw3,kw4
 &per_page=10
 &page=1
```
* Examples:
```javascript
// 1. with country
http://localhost:8000/api/advanced-search?country=fi
// 2. with language and country
http://localhost:8000/api/advanced-search?country=fi&language=en
// 3. with from_year only
http://localhost:8000/api/advanced-search?daterange=2018,
// 4. with to_year only
http://localhost:8000/api/advanced-search?daterange=,2018
// 5. with from_year and to_year only
http://localhost:8000/api/advanced-search?daterange=2017,2018
```
* **_NOTE_** Only include in the url if parameter has value.

### Authentication APIs
<Here I use localhost as example api_root>

1. Register account: `POST http://localhost:8000/api/users/register`

2. Update account data: `PUT http://localhost:8000/api/users/{user_id}/`

* **_NOTE_** Don't include email in update, we don't support email changed now.

3. Activate user
To verify email and activate user.
TBD.

4. Change password: `POST http://localhost:8000/api/users/{user_id}/set_password/`
TBD.

5. Forget and reset password:
TBD.

6. Delete/Deactivate account
TBD. 

7. Login
```json
POST 'http://localhost:8000/api/auth/login/'
Response:
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo5LCJ1c2VybmFtZSI6ImFuQG1haWwudm4iLCJleHAiOjE1MjM3ODQzMTcsImVtYWlsIjoiYW5AbWFpbC52biJ9.ED3cI06jS2sR2REyDIw7JHM7Rik8DFf8KAIIepKbvLs",
    "user": {
        "pk": 9,
        "username": "an@mail.vn",
        "email": "an@mail.vn",
        "first_name": "a new",
        "last_name": "b c"
    }
}
```
* **_NOTE_** We use JWT as token authentication mechanism.
Authenticated request need to include "Authorization" header
```html
Authorization: JWT <token>
```
8. _Logout_(Authenticated)
POST `http://localhost:8000/api/auth/logout/`

### Event APIs
1. Get event detail

`GET localhost:8000/api/event/1?format=json`

```json
{
    "event": {
        "id": 1,
        "title": "ANSWER_A_EVENT_DESCRIPTION 1...",
        "short_desc": "1 - This is a short version of description to display...",
        "created_at": "2018-03-25T08:10:38.341564Z",
        "description": "",
        "why_relevant": "ANSWER_B_WHY_RELEVANT 1",
        "country": {
            "id": 75,
            "code": "FI",
            "name": "Finland",
            "created_at": "2018-03-24T16:10:38.341564Z",
            "deleted_at": null
        },
        "language": {
            "id": 40,
            "code_2": "en",
            "code_3": "eng",
            "name": "English",
            "created_at": "2018-03-24T15:36:05.216331Z",
            "deleted_at": null
        },
        "event_details": []
    }
}
```

* **_NOTE_** For anonymous user, event_details and description is excluded

### Document APIs
1. Upload CSV

`POST localhost:8000/api/users/upload/<filename>`

2. Download PDF
TBD.

