
  Returns json data about user detail.

* **URL**

  /api/user/:Username

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `Username=[String]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** <br />
```json
{
  "status": "success",
  "data": {
    "id": 0,
    "firstName": "Nara",
    "lastName": "Surawit",
    "joiningDate": 1444768977103,
    "username": "liiuiil",
    "password": "4fc82b26aecb47d2868c4efbe3581732a3e7cbcc6c2efb32062c08170a05eeb8",
    "authenticate": [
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
}

```