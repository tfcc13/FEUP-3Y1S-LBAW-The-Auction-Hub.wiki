# EAP: Architecture Specification and Prototype

The Auction Hub, a project designed to be the leading online auction platform for high-value luxury items built on a foundation of trust, authenticity and security. We offer an exclusive experience tailored for discerning customers, providing an easy-to-use platform for buying and selling exquisite goods with confidence.

## A7: Web Resources Specification

This artifact outlines the specifications for the upcoming web API vertical prototype of **The Auction Hub**. It provides a comprehensive overview of the required resources, detailing their attributes and corresponding JSON response structures. The API will support full CRUD (Create, Read, Update, Delete) operations for each resource, ensuring robust and flexible management of data.

### 1. Overview

This section provides a detailed breakdown of the modules that constitute the web application.

| Modules | Description |
| ------- | ----------- |
|**M01: Authentication**| Web resources associated with user authentication, including login, logout and registering.|
|**M02: Users**| 	Web resources for managing user data, such as accessing the home page, viewing and editing the profile, managing notifications, and viewing user-specific activity.|
|**M03: Auctions**| Web resources for auction-related actions, including creating auctions, placing bids, following auctions, updating auction details, and canceling auctions.|
|**M04: Search** | Web resources for search functionalities, including searching for users, auctions, and categories.|
|**M05: Search** | Web resources for administrator functionalities, including searching and managing for users, auctions and categories.|

### 2. Permissions

This section outlines the permissions required to access the features described in the preceding modules, detailing the specific access controls needed for each functionality.

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
|**GST** | Guest | Unauthenticated user with limited access.|
|**USR**| User | Authenticated user with privileges.|
|**OWN** | Owner | Authenticated user with ownership privileges over specific resources, such as auctions or profiles.|
|**ADM**| Administrator | User with elevated privileges for managing the platform.|


### 3. OpenAPI Specification

[Here](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24136/-/blob/main/docs/a7_openapi.yaml?ref_type=heads) you can check the open yaml file in the repository. 

```yaml
openapi: 3.0.0

info:
  version: '1.0'
  title: 'The Auction Hub Web API'
  description: 'Web Resources Specification (A7) for The Auction Hub'
  
servers:
- url: http://lbaw.fe.up.pt
  description: Production Server
  
externalDocs:
  description: Find more info here.
  url: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24136/-/wikis/eap
  
tags:
  - name: 'M01: Authentication'
  - name: 'M02: Users'
  - name: 'M03: Auctions'
  - name: 'M04: Search'


paths:
  /login:
    get:
      operationId: R101
      summary: 'R101: Login Form'
      description: 'Provide login form. Access: GST'
      tags:
        - 'M01: Authentication'
      responses:
        '200':
          description: 'Ok. Show login UI'
    post:
      operationId: R102
      summary: 'R102: Login Action'
      description: 'Processes the login form submission. Access: GST'
      tags:
        - 'M01: Authentication'
      
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                password:
                  type: string
              required:
                - email
                - password
      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to home page.'
                  value: '/home'
                302Error:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'
 
  /register:

      get:
        operationId: R103
        summary: 'R103 : Register Form'
        description: 'Register a new user. Access: GST'
        tags:
          - 'M01: Authentication'

        responses:
          '200':
            description: 'Ok. Lets Sign-up.'

      post:
        operationId: R104
        summary: 'R104 : Register Action'
        description: 'Processes the new user registration form submission. Access: VIS'
        tags:
          - 'M01: Authentication'

        requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  name:
                    type: string
                  username:
                    type: string
                  email:
                    type: string
                    format: email
                  birth_date:
                    type: string
                    format: date
                  password:
                    type: string
                    format: password
                  confirm_password:
                    type: string
                    format: password
                required:
                  - name  
                  - username
                  - email
                  - birth_date:;
                  - password
                  - confirm_password
        responses:
          '302':
            description: 'Redirect after processing the new user information.'
            headers:
              Location:
                schema:
                  type: string
                example:
                    302Success:
                      description: 'Successful registration. Redirect to home page.'
                      value: '/home'
                    302Failure:
                      description: 'Failed registration. Redirect again to register form.'
                      value: '/register'
  /:
    get:
      operationId: R201
      summary: 'R201: Home Page'
      description: 'Get the home page, Access: GST, USR, OWN, ADM '
      tags:
        - 'M02: Users'
      responses:
        '200':
          description: 'OK. Returns the home page'
  
  /home:
    get:
      operationId: R202
      summary: 'R202: Home Page'
      description: 'Get the home page, Access: GST, USR, OWN, ADM'
      tags:
        - 'M02: Users'
      responses:
        '200':
          description: 'OK. Returns the home page'
  
  /profile:
    get:
      operationId: R203
      summary: 'R203: View User Profile'
      description: 'View user profile, Access: USR'
      tags:
        - 'M02: Users'
      responses:
        '200':
          description: 'OK. Returns the user profile'
  
  /user/description:
    put:
      operationId: R204
      summary: 'R204: Update User Description'
      description: 'Update the user profile description.'
      tags:
        - 'M02: Users'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                description:
                  type: string
              required:
                - description
      responses:
        '200':
          description: 'Description updated successfully.'
        '400':
          description: 'Invalid description data.'
  
  /auctions/auction/{id}:
    get:
      operationId: R301
      summary: 'R301: View Auction Details'
      description: 'Retrieve details of a specific auction.'
      tags:
        - 'M03: Auctions'
      parameters:
        - in: path
          name: id
          required: true
          description: 'ID of the auction.'
          schema:
            type: integer
      responses:
        '200':
          description: 'Auction details.'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Auction'
        '404':
          description: 'Auction not found.'

  /auctions/create_auction:
      get:
        operationId: R302
        summary: 'R302: Show Create Auction Form'
        description: 'Display the form for creating a new auction.'
        tags:
          - 'M03: Auctions'
        responses:
          '200':
            description: 'Auction creation form.'

  /auctions/submit_auction:
      post:
        operationId: R303
        summary: 'R303: Submit Auction'
        description: 'Submit a new auction.'
        tags:
          - 'M03: Auctions'
        requestBody:
          required: true
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuctionCreateRequest'
        responses:
          '201':
            description: 'Auction created successfully.'
          '400':
            description: 'Invalid auction data.'



  /auctions/auction/{id}/bid:
    post:
      operationId: R304
      summary: 'R304: Place a Bid on an Auction'
      description: 'Place a bid on an ongoing auction.'
      tags:
        - 'M03: Auctions'
      parameters:
        - in: path
          name: id
          required: true
          description: 'ID of the auction to place a bid on.'
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                amount:
                  type: number
                  format: float
                  description: 'Amount to bid on the auction.'
              required:
                - amount
      responses:
        '201':
          description: 'Bid placed successfully.'
        '400':
          description: 'Invalid bid amount.'

  
  /auctions/auction/{id}/cancel_auction:
    post:
      operationId: R305
      summary: 'R305: Cancel Auction'
      description: 'Cancel an ongoing auction.'
      tags:
        - 'M03: Auctions'
      parameters:
        - in: path
          name: id
          required: true
          description: 'ID of the auction to cancel.'
          schema:
            type: integer
      responses:
        '200':
          description: 'Auction canceled successfully.'
        '404':
          description: 'Auction not found.'

  /auctions/auction/{id}/edit:
    get:
      operationId: R306
      summary: 'R306: Edit Auction'
      description: 'Display auction edit form.'
      tags:
        - 'M03: Auctions'
      parameters:
        - in: path
          name: id
          required: true
          description: 'ID of the auction to edit.'
          schema:
            type: integer
      responses:
        '200':
          description: 'Auction edit form.'

  /auctions/auction/{id}/delete:
    delete:
      operationId: R307
      summary: 'R307: Delete Auction'
      description: 'Delete a specific auction.'
      tags:
        - 'M03: Auctions'
      parameters:
        - in: path
          name: id
          required: true
          description: 'ID of the auction to delete.'
          schema:
            type: integer
      responses:
        '204':
          description: 'Auction deleted successfully.'
        '404':
          description: 'Auction not found.'
  
  /auctions/search/json:
    get:
      operationId: R401
      summary: 'R401: Search Auctions JSON'
      description: 'Search for auctions and return in JSON format.'
      tags:
        - 'M04: Search'
      responses:
        '200':
          description: 'List of auctions matching the search criteria in JSON.'
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Auction'

  /auctions/search:
    get:
      operationId: R402
      summary: 'R402: Search Auctions'
      description: 'Display search page for auctions.'
      tags:
        - 'M04: Search'
      responses:
        '200':
          description: 'Returns the auction search page.'

  

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
        email:
          type: string
        name:
          type: string
        description:
          type: string
        is_admin:
          type: boolean

    Auction:
      type: object
      properties:
        id:
          type: integer
        title:
          type: string
        description:
          type: string
        start_price:
          type: number
          format: float
        current_bid:
          type: number
          format: float
        start_date:
          type: string
          format: date-time
        end_date:
          type: string
          format: date-time
        status:
          type: string
          enum:
            - 'Ongoing'
            - 'Ended'
            - 'Cancelled'

    AuctionCreateRequest:
      type: object
      properties:
        title:
          type: string
        description:
          type: string
        start_price:
          type: number
          format: float
        start_date:
          type: string
          format: date-time
        end_date:
          type: string
          format: date-time

    AuctionUpdateRequest:
      type: object
      properties:
        title:
          type: string
        description:
          type: string
        start_price:
          type: number
          format: float
        start_date:
          type: string
          format: date-time
        end_date:
          type: string
          format: date-time
```

---

## A8: Vertical prototype

The Vertical Prototype implements most high-priority features outlined in the requirements documents, though not all were addressed due to a team member's dropout. It includes visualization pages (Home Page, Auction, User Profile), search functionalities, and key auction features such as creation, editing, cancellation, deletion, and bidding.

### 1. Implemented Features

#### 1.1. Implemented User Stories


### User(Generic)
| User Story reference | Name | Priority | Responsible | Description |
|----------------------|------|----------|-------------|-------------|
| US-002 | Search Auctions by Keywords | High | Miguel Cabral | As a user, I want to search for specific auctions using keywords to find relevant items. |
| US-003 | Search Auctions by Text | High | Miguel Cabral |As a user, I want to search for specific auctions using full text search to find relevant items. |
| US-005 | Login | High | Miguel Cabral | As a user, I want to log in the platform securely. |
| US-006 | Register | High | Miguel Cabral | As a user, I want to register an account to participate in auctions. |

### Authenticated User
| User Story reference | Name | Priority | Responsible | Description |
|----------------------|------|----------|-------------|-------------|
| AU-001 | Create Auction | High | Tiago Carvalho | As an authenticated user, I want to create a new auction to sell my items. |
| AU-002 | Bid on Auction| High | Tiago Carvalho |As an authenticated user, I want to place bids on auctions to purchase items. |
| AU-005 | Logout| High | Miguel Cabral |As an authenticated user, I want to log out of the platform securely.|
| AU-008 | Logout| High | Miguel Cabral |As an authenticated user, I want to view my profile to check my account details.|

### Bidder
| User Story reference | Name | Priority | Responsible | Description |
|----------------------|------|----------|-------------|-------------|
| BD-001 | View Auction Bidding History | High | Tiago Carvalho | As a bidder, I want to view the bidding history of an auction to assess competition. |
| BD-002 | Place Open Bid | High | Tiago Carvalho | As a bidder, I want to place an open bid where my bid amount is visible to other participants, to encourage competitive bidding. |

### Auction Owner
| User Story reference | Name | Priority | Responsible | Description |
|----------------------|------|----------|-------------|-------------|
| AO-001 | Edit Auction | High | Tiago Carvalho | As an auction owner, I want to edit my auction details to make corrections or updates. |
| AO-002 | Cancel Auction | High | Tiago Carvalho | As an auction owner, I want to cancel an auction if the item is no longer available. |
| AO-003     | Delete Auction       | High   | Tiago Carvalho   | As an auction owner, I want to delete an auction if i made a mistake when creating it. |



#### 1.2. Implemented Web Resources


Module M01: Authentication

| Web Resource Reference | URL |
|------------------------|-----|
| R101: Login Form | URL to access the web resource |
| R102: Login Action | URL to access the web resource |
| R103 : Register Form | URL to access the web resource |
| R105 : Register Action | URL to access the web resource |


Module M02: Users

| Web Resource Reference | URL |
|------------------------|-----|
| R201: Home Page | URL to access the web resource |
| R202: Home Page | URL to access the web resource |
| R203: View User Profile | URL to access the web resource |
| R204: Update User Description | URL to access the web resource |


Module M03: Auctions
| Web Resource Reference | URL |
|------------------------|-----|
| R301: View Auction Details | URL to access the web resource |
| R302: Show Create Auction Form | URL to access the web resource |
| R303: Submit Auction | URL to access the web resource |
| R304: Place a Bid on an Auction | URL to access the web resource |
| R305: Cancel Auction | URL to access the web resource |
| R306: Edit Auction| URL to access the web resource |
| R307: Delete Auction| URL to access the web resource |



Module M04: Search
| Web Resource Reference | URL |
|------------------------|-----|
| R401: Search Auctions JSON | URL to access the web resource |
| R402: Search Auctions | URL to access the web resource |



### 2. Prototype

Credentials:
- User email: lbaw@lbaw.com
- User password: 12345678

Source code available [here](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24136).

---

## Revision history

Changes made to the first submission:
Added Admin Module at 22/12/2024 (Tiago Carvalho)


---

GROUP136, 28/11/2024

* Afonso Pereira up202107138@up.pt
* Miguel Cabral up2022004996@up.pt
* Tiago Carvalho up202103339@up.pt (editor)