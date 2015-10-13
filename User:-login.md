
  Returns json data about user.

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
  "data": {
    "id": 23,
    "token": "==2c967c5d1206a3168f2c78466dd7a1c5453ff66d360cec24da1cb8f717d528b2.f1866ff7e442725b637bcba5420677b1d07fd07af88090a91e6cc4b8a49d674e",
    "expDate": 1444862302398
  }
}
```