
  Returns json data about new user.

* **URL**

  /api/user/new

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params** <br />
   username:String, password:String, firstname:String, lastname:String
```json
{"username": "11111", "password": "11", "firstName": "Nara", "lastName":"Surawit"}
```

* **Example Request:**
```
POST /api/user/new
Content-type: application/json
Content-length: 99
Access-token: $TOKEN

{"username": "11111", "password": "11", "firstName": "Nara", "lastName":"Surawit"}
```

* **Success Response:**
```json
HTTP/1.1 200 OK

{
  "status": "success",
  "data": {
    "id": 21,
    "firstName": "Jobs",
    "lastName": "Surawit",
    "joiningDate": 1444755600000,
    "username": "11111",
    "password": "4fc82b26aecb47d2868c4efbe3581732a3e7cbcc6c2efb32062c08170a05eeb8",
    "authenticate": []
  }
}
```