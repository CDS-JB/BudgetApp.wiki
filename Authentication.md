The BudgetApp uses both client side and server side user authentication to ensure that users are only able to access views, and read/write their own personal data.

The following diagram illustrates the process of creating sessions on the front-end (client side) and back-end (server side) to carry out user authentication:

![BudgetApp Login Diagram](https://user-images.githubusercontent.com/48589485/98250404-47b7f080-1f6f-11eb-95fd-62470c3499e3.png)

### Client-Side Authentication

The client-side authentication uses the _[vue-session](https://github.com/victorsferreira/vue-session)_ package to authenticate users on the front-end. Pages that should not be accessible to users that have not signed in are locked behind the `$session` instance. The application checks that the $session instance exists before allowing users to visit the pages. If `$session` does not exist then they are redirected to the login screen. Similarly if the user attempts to access the login or registration screens when `$session` exists, then they will be redirected to the Home screen.

The `$session` instance is destroyed when the browser tab/window is closed

The following diagram illustrates the process of authentication on the application front-end:

![Client-Side Authentication](https://user-images.githubusercontent.com/48589485/100339291-989c9100-2fd1-11eb-8885-93b67c00a451.png)

To discourage users from attempting to access pages they shouldn't when not authenticated, the navigation bar is hidden until `$session` has been created.

This is a very basic implementation of front-end authentication. Further improvements to it could include:
* Storing a bearer token that will be passed to the backend to further verify requests
* Adding an expiration date & time to the $session to ensure that it is not maintained forever if the browser tab is not closed
* Giving users the option to prevent `$session` being deleted when the browser tab/window is closed, effectively being remembered

### Server-Side Authentication

The server-side authentication uses the _[express-session](https://github.com/expressjs/session)_ package for authenticating users on the back-end. A session is created when the user either signs-in or registers. The session records the user database id which is used for multiple server-side actions. Certain actions that require users to be authenticated, check to ensure that the session has been created, returning with a `401: Unauthorised` error if not. 

The following diagram shows the authentication process of a request on the server-side:

![Server-Side Authentication](https://user-images.githubusercontent.com/48589485/100346249-714ac180-2fdb-11eb-8107-4d1009e51a30.png)

This is a very basic implementation of back-end authentication. Further improvements to it could include:
* Verifying that the incoming request is carrying a valid bearer token that has not expired
* Verifying that the current session has not expired