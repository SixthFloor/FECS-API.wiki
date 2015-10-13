
  Returns json data about products.

* **URL**

  /api/user/delete
* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

`username:String, password:String`
```json
  {"username":"11111","password":"11"}
```

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** <br />
```json
{
  "status": "success",
  "data": "11111 has removed"
}
```