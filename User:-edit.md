
  Returns json data about products.

* **URL**

  /api/category:CategoryName

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params** <br />
   username:String, password:String, firstname:String, lastname:String

 ```json
{"username": "11111", "password": "11", "firstName": "Jobs", "lastName":"Surawit"}
```
* **Success Response:**

  * **Code:** 200 <br />
    **Content:** <br />
```json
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