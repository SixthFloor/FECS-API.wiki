
  Returns json data about user.

* **URL**

  /api/authentication/:Username

* **Method:**

  `GET`
  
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
  "data": [
    {
      "id": 10,
      "token": "==5243b6e8354efa770202460105b516e991736e4253c11e46a6682be36dc334b8.bae5b3ee7add23881d2a135ea6b78c7776101bc81b27c7bde92ec780316773be",
      "expDate": 1444755600000
    },
    {
      "id": 11,
      "token": "==387363b4d2ec9044644deac037c4fbf23bda5d197b26408aaa07881b32d410bd.b7ae080cee13c135bbf81314b227f96b3f31fa8c5b968f4eb20fb364ba166fb5",
      "expDate": 1444755600000
    }
  ]
}


```