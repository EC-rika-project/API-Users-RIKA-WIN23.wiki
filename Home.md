## Welcome to the API-Users-RIKA-WIN23 wiki!

**This is a rest API built with Microsoft Identity with the intent of serving client applications with services relating to users being able to register and login to account as well as providing functionality for safely retrieving data from the different user tables.**

***

## Security

The API utilizes a number of different security measures to prevent unauthorized access as well as increasing data integrity by determining who can edit different users data.
* **APIKey**: Makes sure only request that supply the correct API key via authorization headers can access the endpoints.
* **SecurityKey**: When creating new users the this ensures that only clients who submit a symmetric key to the one stored in the API, can create new users. The key is unique for each client app.
* **JWT**: Upon having succesfully created a user account, the user can sign in and receive a Json Web Token. This will be used in the client app to create claims and gaining access to routes in the client that are restricted via UseAuhorization. It also needs to be sent to the API for subsequent request to validate the claims and ensure only the correct users gain access to data.

## [Controllers](https://github.com/EC-rika-project/API-Users-RIKA-WIN23/wiki/Controllers)

In its current state the API contains multiple controllers serving the client with user data from different tables. The list below represents eachcontroller, and within them are different endpoints.

* [AuthController](https://github.com/EC-rika-project/API-Users-RIKA-WIN23/wiki/Controllers#auth)
* AccountController
* AddressController
* ProfileController

## Swagger
The API uses swagger as an easy way to test functionality. There are however limits to what can be tested with swagger. Because of the security measures mentioned above only the endpoints HttpPostAsync({apiurl}/api/Account) and HttpPostAsync({apiurl}/api/Auth). these represent, in order, the SignUp and SignIn endpoints. When testing other functionality programs such as postman are recommended.