# Application Architecture

## **Front-end**
Proposed Technologies
* **TypeScript**
* **React using Vite**
  * **MUI**
  * **Mantine**
* **Redux**
  * Single source of truth
  * A place to manage states across the entire application
  * **RTX query** for fetching
* **Axios**
  * Fetching Library
* **React Router**
  * Routing Library
* **React-toastify**
* **Storybook**
  * Component Testing
* **Jest**
  * Other testing if required


## **Back-end**
Framework : **LoopBack4**

Reasoning :
* Highly flexible and widely used
* Command Line Interface (CLI) generators (easy and standardised generation of code)
* Great documentation and explanations
* Great place to get started and helpful for learning other frameworks
* Very quick to create REST api with CRUD operationsd

Cons :
* Does have quite a bit of boilerplate code - minimised by CLI generators
* Contains some advanced features - E.g. DI. Auto-done by CLI generators, but other features (besides a simple CRUD REST api) such as auth may require more knowledge of how these work

### Back-end Project Structure
* Structure is standardised and generated using CLI generators
* https://loopback.io/doc/en/lb4/todo-tutorial-scaffolding.html
* Note that there might be extra files not listed here. The above link to the LoopBack4 Documentation explains the purpose of each file.
```
.
├── public
│   └── index.html
├── src
│   ├── __tests__
│   │   ├── README.md
│   │   └── acceptance
│   │       ├── home-page.acceptance.ts
│   │       ├── ping-controller.acceptance.ts
│   │       └── test-helper.ts
│   ├── controllers
│   │   ├── index.ts
│   │   ├── README.md
│   │   └── ping-controller.ts
│   ├── datasources
│   │   └── README.md
│   ├── models
│   │   └── README.md
│   ├── repositories
│   │   └── README.md
│   ├── application.ts
│   ├── index.ts
│   ├── migrate.ts
│   └── sequence.ts
├── node_modules
│   └── ***
├── LICENSE
├── README.md
├── package.json
├── tsconfig.json
├── .eslintrc.js
├── .prettierrc
└── .mocharc.json
```


## High-level Architecture :
![image](https://github.com/UoaWDCC/fsae-jobs-board/assets/130985271/b1682324-17da-48b6-99c9-abae62458e7c)

| Front-end Layers  | Responsibility |
| ------------- | ------------- |
| **RTK Query**  | HTTP Calls to back-end  |
| **Redux**  | Single source of truth (State management)  |
| **React Component/Pages**  | Contains the react components (Components, Pages and Styling)  |

| Back-end Layers  | Responsibility |
| ------------- | ------------- |
| **Controllers**  | Handles HTTP endpoint logic  |
| **Repositories**  | Handles CRUD operations as well as other data manipulation to be sent/received from DB  |
| **Datasource**  | Represents DB connection source  |
| **Services**  | Encapsulates any business logic/operations  |
| **Middleware**  | Middleware layer with logics such as logging, authentication, authorisation, etc  |
| **DB**  | The database server (In-memory, MongoDB, MySQL, etc)  |


## Authentication / Authorization
For authentication/authorization, I suggest using the technologies mentioned in the LoopBack documentation. This reduces the complexity as the documentation is all provided alongside examples.
* Diverging from AUth0 due to the lack of documentation with LoopBack4 & Auth0
  * https://stackoverflow.com/questions/56622534/is-there-any-way-to-integrate-auth0-to-loopback-4

Starting point : https://loopback.io/doc/en/lb4/Authentication-overview.html
* Authentication is a process of verifying user/entity to the system, which enables identified/validated access to the protected routes ("Who are you?")
* Authorization is the process of deciding if a user can perform an action on a protected resource ("Knowing you, what are your rights/permissions?")

From the documentation, it is highly recommended to understand the JWT todo example. This gives an understanding of how authentication works in LoopBack.
* https://github.com/loopbackio/loopback-next/tree/master/examples/todo-jwt

From there, I suggest we use JS Passport for our authentication middleware. This library simplifies our authentication as we do not need to write the authentication strategies ourselves. This middleware supports hundreds of strategies.
* https://www.passportjs.org/packages/ (All the strategies that are supported)
* https://loopback.io/doc/en/lb4/Authentication-passport.html (How to use passport with loopback)
* https://github.com/loopbackio/loopback-next/tree/master/examples/passport-login (passport loopback example)

Once we have verified the user, we need to focus on authorization. E.g. Students will have different permissions compared to sponsors. We need to define rights/privileges.  
* https://loopback.io/doc/en/lb4/Authorization-overview.html  (Overview)
* https://loopback.io/doc/en/lb4/RBAC-with-authorization.html (Role based access control)

Note: There are plenty of other links in the documentation that I also suggest reading. These are only some of them, have a look around >:D 


## Session Management
The most common session management used in Web API's are token based session management. A common widely used token is JSON Web Tokens (JWT Tokens).
If we are using Oauth Service (Google or Microsoft), these services will provide the access token.
This can be implemented in the LoopBack4 framework following this tutorial :
* https://loopback.io/doc/en/lb4/Authentication-tutorial.html

**JSON Web Tokens :**
* Carries information related to identity and claims of user
* A claim is a piece of information about a user
* JWT tokens are signed by the server to detect tampering frontend, preventing modifications of identity/claims
* JWT Tokens are embedded in headers of HTTP requests
* JWT Tokens contain three parts 
  * Header: Contain JWT algorithm and type
  * Payload: Contain identity/claim information
  * Signature: Signed Hash to detect tampering

**Authorization :**
* With LoopBack4, we can use Role based access control to determine roles. These roles can be incorperated with JWT tokens to determine what your role is. A following example is linked
https://loopback.io/doc/en/lb4/migration-auth-access-control-example.html

**Login :**
* Upon successful login, a JWT token is created by the server and returned to the client
* Using external Oauth services like Google, will return a valid access token after the Oauth process is valid and complete

**Logout :**
* In most scenarios, once JWT tokens are issued, they are valid until they expire
* To logout, we can delete the token from the client localstorage
* If we wish to be really secure, we can create an endpoint to invalidate/revoke access tokens. External Oauth services like Google contain these endpoints. However this might be unnecessary.

**Session timeout :**
* Session timeouts are important to reduce the likelihood of token hijacking where a valid access token is used on behalf of someone else
* The timeout session will be handled by the external Oauth services

**Client JWT token storage :**
* JWT tokens are usually stored in cookies/localstorage
* The user does not need to login every time they access the webpage


## User Role and Access Levels
| Page  | Student | Alumni  | Sponsor | Administrator  | Public |
| ----- | ------- | ------- | ------- | -------------- | ------ |
| Landing Screen  | X | X | X | X | X |
| Student Signup  | - | - | - | X | X |
| Sponsor Signup  | - | - | - | X | X |
| Alumni Signup  | - | - | - | X | X |
|     |
| Student Profile  | X | X | X | X | - |
| Sponsor Profile  | X | X | X | X | - |
| Alumni Profile  | X | X | X | X | - |
|     |
| Student Profile Board  | - | - | X | X | - |
| Job Board  | X | X | X | X | - |
| Job Ad Desc  | X | X | X | X | - |
|     |
| Admin Dashboard  | - | - | - | X | - |


***

# UML Sequence Diagram
![image](https://github.com/UoaWDCC/fsae-jobs-board/assets/130985271/67c78205-e743-44c6-9168-81a0e316a89c)

Link to the Diagram: https://app.diagrams.net/#G12tjEdDwFJbMe2BvL6ioYJoVsw2O0voGX#%7B%22pageId%22%3A%22qUg-_qivASDQXejja_5J%22%7D

Refering to the diagram above on how the OAuth mechanism works - If email ID is not registered locally, automatically create a new user class and return it.

Problem: A new account will be missing extra information we want (PhoneNo, first/last name, etc)

Solution: The default new account will have a field `initialized==false`. This way front-end can detect this account has not been initialized and force a setup page.

* Signing up via an external Social Media app
  1. Click on `Login` from the header menu, the user will see various buttons under `Other login options`
      * Facebook
      * Google
      * Twitter
  2. When the user click on any login option, the page is redirected to that social app's login page. On successful login with the social app, the `View account` page is loaded.
  3. If the email ID registered in the social media app does not match any email IDs registered locally, then a new user is signed up. `View account` page will display the external profile used to login under the `linked accounts` section.
  4. Click on `Logout` to log out of user session.

NOTE: Planned OAuth providers are Google and Microsoft


***


# Design Patterns
