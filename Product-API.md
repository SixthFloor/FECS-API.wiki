**Find by Serial Number**
----
  Returns json data about a product.

* **URL**

  /api/product/:SerialNumber

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `SerialNumber=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** <br />
```json
{
  "status": "success",
  "data": {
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
}
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** 
```json
{
  "status": "fail",
  "message": "Not found product."
}
```