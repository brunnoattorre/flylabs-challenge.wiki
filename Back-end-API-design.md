* **URL**

  api/register

* **Method:**
  
  `POST`

* **Data Params**

  {'username':'test', 'password':'test', 'email' : 'test@test.com'}

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ result : success }`
 
* **Error Response:**

  * **Code:** 409 CONFLICT <br />
    **Content:** `{ error : User is already registered }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : Not valid paramaters }`
* **URL**

  api/login

* **Method:**
  
  `POST`

* **Data Params**

  {'username':'test', 'password':'test'}

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ token : dae11edqwdq31213!2312 }`
 
* **Error Response:**

  * **Code:** 401 Unauthorized <br />
    **Content:** `{ error : wrong params }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : Not valid paramaters }`

* **URL**

  api/group

* **Method:**
  
  `POST`

* **Data Params**

  {'username':'test', 'password':'test', 'email' : 'test@test.com'}

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ result : success }`
 
* **Error Response:**

  * **Code:** 409 CONFLICT <br />
    **Content:** `{ error : User is already registered }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : Not valid paramaters }`
