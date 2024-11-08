# Controllers

### Auth

The AuthController contains the endpoints:

**SignIn**

SignIn takes in a SignInDto as seen below: 
![Screenshot 2024-11-08 092302](https://github.com/user-attachments/assets/a7cdbf38-bcc2-48bd-9838-dbea61ffcfb7)

1. Upon having ModelState validated, a method is called with SignInDto as an argument to Sign the submitted email in with the SignInManager from Microsoft.Identitiy.
2. Upon a succesful result from SignInManager a method to generate a JWT is called, again with the SignInDto as an argument.
3. Upon succesful token creation the token is then returned to the client with a 201 Created response.

This JWT should be handled on the client (serverside) in order to create a cookie with claims so that User is logged in locally as well.

Any subsequent calls (not including SignUp, SignIn and ForgotPassword) should include this JWT to make sure User can be validated in the API.
