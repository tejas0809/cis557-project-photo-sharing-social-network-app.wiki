# PixaGram

## Photo Sharing Social Media Web Application


## Security

### 1. Access Control
<ul>
<li>
To implement access control, we are using JWT(JSON Web Token).
When a user successfully logs in to the web app, server generates a JSON Web Token based on a secret word using email as a payload. This token is then passed to the client.

>You could refer the ['user.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/routes/user.js) file in the backend/routes folder of the project
</li>
<li>
We are storing this token in session storage. With every POST, PUT, DELETE request, the token stored in session storage is then passed to the server to authenticate the validity of the request. We are not checking for GET request, as the GET request is read only and function logic in GET request only reads the data from the database and does not manipulate/ change values in the database.

> You could refer the ['user-auth.interceptor.ts'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/profile-page/user-list/user-auth.interceptor.ts) and ['userauth.service.ts'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/profile-page/user-list/usersauth.service.ts) file in src/app/profile-page/user-list folder of the project

In this file we are basically defining a interceptor for the request in which we append the token in header of the request. Line number 93 in the ['app.module.ts'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/app.module.ts) file is calling the interceptor on each outgoing request from the frontend to the backend. 
</li>
<li>
We are also using route guards in the frontend to prevent the user from accessing a component in which logging in of the user is necessary in order to display that component.

>You could refer ['userauth.guard.ts'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/profile-page/user-list/userauth.guard.ts) and ['app-routing.module'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/app-routing.module.ts) file in the 'src/app/profile-page/user-list folder of the project

In this file we have declared a function to check whether the user has logged in or not. If not then we are redirecting the user to the login page.
This function acts as a route guard for a particular route which should be accessed only if the user is logged in the web app and protect the route from being accessed if the user is not logged in
</li>
</ul>

### 2. Input Validation
<ul>
<li>Input Validation is being performed in the frontend using Angular. In built libraries of Angular is used for performing validation.
</li>
<li>
We are using Reactive Form Module and NgForm Module for implementing forms and form validation.
For the Registration Part, we are checking whether the user entered a valid email. If the user does not enter a valid email, we are showing an error message to enter a valid email. 
For the Password field, we require user to enter a password of minimum 5 characters length and maximum 40 characters length. 
A date picker is used for selecting Date of Birth of the user which would not lead to a case where user enters input other than the date.
Email, Password, First Name, Last Name are required fields.

> You could refer file ['register.component.ts'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/register/register.component.ts) for implementation.
</li>
<li>
For the login, we are accepting email address and password. Both are required field.
For email input field, we are checking if the email is a valid email or not.
</li>

> You could refer file ['login.component.ts'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/login/login.component.ts) for implementation.
<li>
In the photo upload form, we are validating the image field in the frontend, so that the user only uploads an image file(.png, jpeg, jpg) and no other file of different extensions (.pdf, .html)

> You could refer file ['photo-upload.component.ts'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/profile-page/photo-upload/photo-upload.component.ts) and ['mime-type-validator.ts'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/profile-page/photo-upload/mime-type-validator.ts) for implementation.
</li>

<li>
In photo upload API call, we are first checking that the file given by the user is of MIME type that is it should be image file, if it is not a MIME type we send basically do not process the request.

> You could refer file ['user.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/routes/user.js) for implementation.
</li>
</ul>

### 3. Account Lockout Policy

Mamimum login attempts for the user would be 7 and if user exceeds this particular limit than the user cannot login for the particular session. Failed Login Attempts are stored in the frontend and once failed login attempts are exceeded the login functionality would not work for that particular session for the user.

> You could refer ['userauth.service.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/profile-page/user-list/usersauth.service.ts) file for implementation

### 4. Specific HTTP status code
Specific HTTP code is sent with the response by the server. If the API call was successful then we return a status code of 200. Unauthorized access to API would lead to 401 status code.

> You could refer ['user.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/routes/user.js), ['post.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/routes/post.js) and ['database.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/models/database.js) for implementation
### 5. Exceptions Handling
For a exception handling in backend side, 
We are checking for exceptions that occur after execution of SQL query such if the query result contains zero results.
Based on this we are sending appropriate response to the client. 
For eg. If the login attempt of the user fails then we are basically sending a 401 HTTP status code with an error message to the client.
For frontend side,
we are logging the exception that we get when a particular error occurs and in future we are planning to transform the message that appears on console to appear on a pop box alerting the user about the exception that has occured in a user friendly way. Frontend is implemented in such a way that exception occurred in the frontend does not lead to crashing of the web app

> You could refer ['user.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/routes/user.js), ['post.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/routes/post.js) and ['database.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/models/database.js) for implementation

> You could refer ['userauth-service.ts'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/src/app/profile-page/user-list/usersauth.service.ts) file in src/app/profile-page/user-list folder

### 6. Secured random token access
The JWT token used for session management in created through digital signature using a private key. In the frontend, we are storing this token in session storage. Angular, by default protects the tokens from cross site scripting attacks, so it is safe to store the token in the session storage of the browser. With every POST, PUT, DELETE request, the token stored in session storage is passed to the server to authenticate the validity of the request using the signatures that was passed as a response to the user when the user logs in for the first time.

>You could refer the ['user.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/routes/user.js), ['check-auth.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/middleware/check-auth.js) file for implementation

['check-auth.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/middleware/check-auth.js) file is basically checking for the authenticity of the request by using the signature that comes along with each token.

### 7. Prepared SQL statements with parameterized queries
Prepared SQL statements are being used everywhere to interact with the MySQL database in the backend in order to avoid any SQL injection attacks and for faster execution of queries. 
> You could refer ['user.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/routes/user.js) and ['post.js'](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/backend/routes/post.js) for implementation