Details about the repo:
1. This has code for Authorization and resource server.
2. Hit URL below then you will be redirected to login page
http://localhost:8080/oauth/authorize?client_id=clientapp&response_type=code&scope=read_profile_info
3. Enter username: test and pwd: 123456
4. After login, you will land on authorization page where you can give access to clients.
5. You will get authorization code in the URL like below.
http://localhost:8081/login?code=<AUTHORIZATION_CODE>
6. Access token request from postman:
     URL: http://localhost:8080/oauth/token
     Headers:
       Content-Type: application/x-www-form-urlencoded
       authorization: Basic Y2xpZW50YXBwOjEyMzQ1Ng==
       Form data - application/x-www-form-urlencoded:
       grant_type=authorization_code
       code=<AUTHORIZATION_CODE>
       redirect_uri=http://localhost:8081/login
7. Then you have to give client credentials
       username: clientapp and pwd: 123456
8. In the response you will get Access and Refresh token
9. Resource server endpoint request from postman:
     URL: http://localhost:8080/api/users/profile/<user_name>
     Headers: 
        authorization: Bearer <ACCESS_TOKEN>
10. In the resource server response you will see the customer object name and email details.

Note: 
1. GlobalExceptionHandler has been configured to handle any exceptions in the API.
2. Junits test cases have been written for CustomerController and CustomerService classes but could not able to test due to time and system constraint.
3. Tested the application in local but could not able to deploy API to docker due to restricted system access.
4. I have given access to daiciamuser@gmail.com.

Please let me know if any queries.
     