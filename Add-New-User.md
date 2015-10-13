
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

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** <br />
```json
{
  "status": "success",
  "data": [
    {
      "id": 1,
      "serialNumber": "KIS9987",
      "name": "JL bed",
      "price": 999.89,
      "description": "This is the best.",
      "dimensionDescription": "",
      "category": {
        "id": 1,
        "name": "sofabed"
      }
    },
    {
      "id": 2,
      "serialNumber": "KIS9989",
      "name": "Nara Bed",
      "price": 1090,
      "description": "-",
      "dimensionDescription": "-",
      "category": {
        "id": 1,
        "name": "sofabed"
      }
    }
  ]
}
```