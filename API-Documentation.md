# BASE_URL = http://localhost:3000/

## Get all Campaigns

* **URL**: `BASE_URL + /api/v1/campaigns`

* **Method:** `GET`

* **Success Response:**
  	* **Code:** `200`
  	* **Content:**
  	```
  	{
	        "success": true,
	        "message": "All campaigns fetched successfully",
	        "data": [
		        {
			        "id": 1,
			        "name": "Campaign 1",
			        "target_amount": "100000.0",
	        		"raised_percentage": 0.0,
		        	"investment_multiple": "10000.0",
			        "sector": "Medicine",
		        	"country": "Bangladesh",
		        	"created_at": "2022-04-02T16:05:05.002Z",
		        	"image": "/seedrs-demo/storage/hr/md/hrmdg44ckfkzyviz0rsunay1nkxg"
		        },
		        {
			        "id": 2,
			        "name": "Campaign 2",
			        "target_amount": "150000.0",
	        		"raised_percentage": 0.0,
		        	"investment_multiple": "10000.0",
			        "sector": "Medicine",
	        		"country": "India",
		        	"created_at": "2022-04-02T16:05:05.031Z",
		        	"image": "/seedrs-demo/storage/c4/jk/c4jkz1s2nxii9pa70ti9u12johe8"
		        },
                        ......
                  ]
  	  }
  	  ```
## Get one Campaign details

* **URL**: `BASE_URL + /api/v1/campaigns/:id`

* **Method:** `GET`

* **Success Response:**
  	* **Code:** `200`
  	* **Content:**
  	```
  	{
		"success": true,
		"message": "Campaign details fetched successfully",
		"data": {
			"id": 1,
			"name": "Campaign 1",
			"target_amount": "150000.0",
			"raised_percentage": 0.0,
			"investment_multiple": "10000.0",
			"sector": "Medicine",
			"country": "Bangladesh",
			"created_at": "2022-04-03T03:59:59.829Z",
			"image": "/seedrs-demo/storage/9u/qi/9uqin15g97ts802gzu48muo4ut0i"
		}
	}
  	```

## Create an Investments

* **URL**: `BASE_URL + /api/v1/investments`

* **Method:** `POST`

* **Params:**

| Field Name       | Type     | Required / Optional |
| ---------------- | -------- | ------------------- |
| user_name        | string   | Required            |
| email            | string   | Required            |
| address          | string   | Required            |
| amount_invested  | float    | Required            |
| campaign_id      | integer  | Required            |

* **Success Response:**
  	* **Code:** `200`
  	* **Content:**
  	```
  	{
		"success": true,
		"message": "Investment created successfully",
		"data": {
			"id": 1,
			"user_name": "Investor 1",
			"email": "investor_1@email.com",
			"address": "Investor Address",
			"amount_invested": "50000.0",
			"created_at": "2022-04-03T04:11:33.469Z",
			"campaign": {
				"id": 2,
				"name": "Campaign 2",
				"target_amount": "300000.0",
				"raised_percentage": 16.666666666666664,
				"investment_multiple": "10000.0",
				"sector": "Medicine",
				"country": "India",
				"created_at": "2022-04-03T04:11:31.601Z",
				"image": "/seedrs-demo/storage/lv/18/lv18xpkqhkwpbiyd019ww35fjrlz"
			}
		}
	}
  	```
* **Error Response:**
  	* **Code:** `422`
  	* **Content:**
  	```
        {
	        "success": false,
	        "message": "Unable to create investment due to <error>",
	        "data": {}
        }
        ```
## Get all Investments

* **URL**: `BASE_URL + /api/v1/investments`

* **Method:** `GET`

* **Success Response:**
  	* **Code:** `200`
  	* **Content:**
  	```
  	{
	        "success": true,
        	"message": "All investments fetched successfully",
	        "data": [
		        {
			        "id": 2,
			        "user_name": "Investor 1",
			        "email": "investor_1@email.com",
			        "address": "Investor Address",
			        "amount_invested": "50000.0",
			        "created_at": "2022-04-03T04:13:38.717Z",
			        "campaign": {
				        "id": 2,
				        "name": "Campaign 2",
				        "target_amount": "100000.0",
				        "raised_percentage": 50.0,
				        "investment_multiple": "10000.0",
				        "sector": "Medicine",
				        "country": "India",
				        "created_at": "2022-04-03T04:13:37.343Z",
				        "image": "/seedrs-demo/storage/rh/ga/rhga9l8e1wtydy9ufsdyu4oc31s0"
			        }
		        }
	        ]
	}
  	```
## Get one investments details

* **URL**: `BASE_URL + /api/v1/investments/:id`

* **Method:** `GET`

* **Success Response:**
  	* **Code:** `200`
  	* **Content:**
  	```
  	{
	        "success": true,
	        "message": "Investment details fetched successfully",
	        "data": {
		        "id": 2,
		        "user_name": "Investor 1",
		        "email": "investor_1@email.com",
		        "address": "Investor Address",
		        "amount_invested": "50000.0",
		        "created_at": "2022-04-03T04:13:38.717Z",
		        "campaign": {
		        	"id": 2,
			        "name": "Campaign 2",
		        	"target_amount": "100000.0",
		        	"raised_percentage": 50.0,
		        	"investment_multiple": "10000.0",
		        	"sector": "Medicine",
		        	"country": "India",
		        	"created_at": "2022-04-03T04:13:37.343Z",
		        	"image": "/seedrs-demo/storage/rh/ga/rhga9l8e1wtydy9ufsdyu4oc31s0"
		        }
	        }
	}
  	```