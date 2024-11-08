# Controllers

### Auth

The AuthController contains the endpoints:

**SignIn**

SignIn takes in a SignInDto as seen below: 
![Screenshot 2024-11-08 092302](https://github.com/user-attachments/assets/a7cdbf38-bcc2-48bd-9838-dbea61ffcfb7)

To start a method to login the User with the SignInManager from Microsoft.Identitiy is called with SignInDto as an argumetnt.
Upon a succesful result from SignInManager a method to generate a JWT is called, again with the SignInDto as an argument.
Upon succesful token creation the token is then returned to the client with a 201 Created reposnse.

This JWT should be handled on the client (serverside) in order to create a cookie with claims so that User is logged in locally as well.

Any subsequent calls (not including SignUp, Sign and ForgotPassword) should include this JWT to make sure User can be validated in the API.