# How to use the API
## Table of Contents

### ➤ How to connect user to the API


```http
POST /api/V1/connect 
Host: https://api-perf-n-zen.vercel.app/
Content-Type: application/json

{
    "Mail_adress": "test@test.fr",
    "Password": "test"
}
Response: 200 
{
	"newPerson": {
		"ID_person": 1,
		"First_name": "test",
		"Last_name": "Test",
		"Mail_adress": "test@test.fr",
		"Password": "test",
		"ID_compagny": 1
	},
	"accessToken": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
	"refreshToken": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
}
```

### ➤ How to use questionnaires

```http
GET /api/V1/question HTTP/1.1
Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
Host: https://api-perf-n-zen.vercel.app/
Content-Type: application/json
Response : 200 [
	{
		"ID_question": 1,
		"Title_question": "Comment estimez vous votre sommeil ?",
		"ID_theme": 2
	},
	{
		"ID_question": 2,
		"Title_question": "Comment estimez vous votre humeur du jour ?",
		"ID_theme": 1
	},
	{
		"ID_question": 3,
		"Title_question": "Comment estimez vous votre motivation à venir au travail ?",
		"ID_theme": 3
	}
]
```


