# PA: Product and Presentation

The Auction Hub, a project designed to be the leading online auction platform for high-value luxury items built on a foundation of trust, authenticity and security. We offer an exclusive experience tailored for discerning customers, providing an easy-to-use platform for buying and selling exquisite goods with confidence.

## A9: Product

The Auction Hub is the result of development from stages A1 to A7, built with the Laravel framework (PHP), Tailwind CSS, JavaScript, and PostgreSQL. It serves as a platform for buying and selling high-end products.

### 1. Installation

![Here](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24136/-/releases/PA) you can find our final version for the project. 
To test our website just run the following command.

```
docker login gitlab.up.pt:5050
docker run -d --name lbaw24136 -p 8001:80  gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24136

```

A container will be started with an image of our website connected to the production database.

### 2. Usage

#### 2.1. Administration Credentials

Here, [Administration URL](http://127.0.0.1:8001/admin/dashboard), you can access the admin dashboard, keep in mind you have to be logged in as an admin to access the page.

| Email | Password |
|----------|----------|
| admin@lbaw24.com | 12345678 |

#### 2.2. User Credentials

| Type | Username | Password |
|------|----------|----------|
| Regular account | lbaw@lbaw.com | 12345678 |


### 3. Application Help

Users can see our about us, the terms of service and privacy policy in our home page.

![about_us](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/about_us.png)

<figcaption>Fig.1 - About us.</figcaption>
<br>


![terms_of_service](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/terms_of_service.png)
<figcaption>Fig.2 - Terms of Service.</figcaption>
<br>


![privacy_policy](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/privacy_policy.png)

<figcaption>Fig.3 - Privacy Policy.</figcaption>
<br>


### 4. Input Validation

#### 4.1 Client Side Validation

We have some client side validation for user input in the following images.

When user is inputing an invalid IBAN the page shows a message indicating that. When user inserts a correct IBAN the message disappears.


![client_iban_valid](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/client_iban_valid.png)
<figcaption>Fig.4 - Client side IBAN validation.</figcaption>
<br>


![client_iban_valid2](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/client_iban_valid2.png)

<figcaption>Fig.5 - Client side IBAN help.</figcaption>
<br>

When user tries to deposit/withdraw an amount above 100000$ gets a message saying it's not allowed


When user tries to deposit/withdraw an amount above 100000$ gets a message saying it's not allowed through the client side.


![client_amount_valid](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/client_amount_valid.png)
<figcaption>Fig.6 - Client side amount validation.</figcaption>
<br> 

In create auction, when user tries to insert a start price above 12 digits or insert an image above 2 MB gets a client side message saying that it's not allowed.


![create_auction_valid](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/create_auction_valid.png)
<figcaption>Fig.7 - Client side create auction validation.</figcaption>
<br> 


#### 4.2 Server Side Validation

We have some server side validation for user input in the following images.

When user bids an auction where he is the current top bidder, server responds with a message refering that.


![server_side_bidd_valid](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/server_side_bidd_valid.png)
<figcaption>Fig.8 - Server side bid auction validation for current top bidder.</figcaption>
<br> 

When user bids an auction and he doesn't have enough balace, server responds with a message refering that.


![server_side_bid_valid2](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/server_side_bid_valid2.png)
<figcaption>Fig.9 - Server side bid auction validation for insufficient balance.</figcaption>
<br> 

When user tries to login with wrong credentials server responds with an error message.
![login_valid](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/login_valid.png)
<figcaption>Fig.10 - Server side login validation.</figcaption>
<br> 




### 5. Check Accessibility and Usability

The accessibility and usability of the web project were evaluated using the SAPO UX checklists. The detailed results of these tests are provided in the following files:

1. [Accessibility Test Results](uploads/913cb2936f3d34a6aa981ad1dd80b114/accessibility_checklist.pdf)
2. [Usability Test Results](uploads/4cad6c465cfb7063dcfbbfc02cc70aae/usability_checklist.pdf)

### 6. HTML & CSS Validation

Our project uses Tailwind CSS, a utility-first CSS framework. Traditional HTML and CSS validation tools like W3C’s validator are not compatible with Tailwind, so unfortunately we can't perform the usability tests.

### 7. Revisions to the Project

1. Eliminated triggers that could be easily be replaced with laravel functions (using policies to ensure an admin doesn't bid).
2. Changed "Resumed" state of Auctions to "Closed" to be more clear.
3. Added elements to the database needed to use Google Auth API.
4. Changed Notifications and MoneyManager to adapt the implementation the broadcast of notifications.
5. Fixed Trigger that was ensuring the newest high bid had to be bigger than the last.
6. Updated User Stories to be in line with the goals set for the project.

### 8. Implementation Details

#### 8.1. Libraries Used

Frameworks and libraries used:

- Laravel for server side management;
- LaravelChartJs for admin statistics;
- Tailwind CSS for frontend;
- Socialite for login with Google;
- Cron for task scheduling;


#### 8.2 User Stories

We've put the user stories grouped as the first time we've wrote them, so the only order in the following tables is by completion.   

As we had a member that quit we changed the user stories ownership to be owned by all that worked on them. (Vitor Pereira quit)

We have some user stories with less priority done instead of higher ones because we felt it would be more interesting adding them to the project. This serves as a lesson, since we should have given more thought when elaborating the user stories. 

###### User (Generic)

| Identifier | Name                        | Module   | Priority | Team Members    | State |
| ---------- | --------------------------- | -------- | -------- | -------------- | ----- |
| US-001     | View Active Auctions        | Module 1 | High     | **Afonso Pereira** | 100%  |
| US-002     | Search Auctions by Keywords | Module 4 | High     | **Miguel Cabral**  | 100%   |
| US-003     | Search Auctions by Text     | Module 4 | High     | **Miguel Cabral** | 100%   |
| US-005     | Login                       | Module 1 | High     | **Miguel Cabral** | 100%  |
| US-006     | Registration                | Module 1 | High     | **Miguel Cabral**,   | 100%   |
| US-007     | Browse Auctions by Category | Module 2 | Medium   | **Miguel Cabral**, **Afonso Pereira** | 100%   |
| US-009     | Delete Account              | Module 1 | Medium   | **Miguel Cabral**  | 100%   |
| US-010     | Login with Google           | Module 1 | Medium   | **Tiago Carvalho**  | 100%   |
| US-004     | View User Profiles          | Module 2 | High     | **Vítor Pereira**  | 0   |
| US-008     | Recover Password            | Module 1 | Medium   | **Tiago Carvalho** | 0%   |

###### Authenticated User

| Identifier | Name                    | Module   | Priority |  Team Members    | State |
| ---------- | ----------------------- | -------- | -------- | -------------- | ----- |
| AU-001     | Create Auction          | Module 3 | High     | **Tiago Carvalho** | 100%  |
| AU-002     | Bid on Auction          | Module 3 | High     | **Tiago Carvalho**  | 100%   |
| AU-003     | View My Bidding History | Module 2 | High     | **Afonso Pereira** | 100%   |
| AU-004     | View My Auctions        | Module 2 | High     | **Afonso Pereira**  | 100%  |
| AU-005     | Logout                  | Module 1 | High     | **Miguel Cabral** | 100%  |
| AU-006     | Follow Auction          | Module 3 | Medium   | **Afonso Pereira**  | 100%   |
| AU-007     | View Followed Auctions  | Module 3 | Medium   | **Miguel Cabral** | 100%   |
| AU-008     | View Profile            | Module 2 | Medium        | **Miguel Cabral**, **Afonso Pereira**  | 100%  |
| AU-009     | Edit Profile            | Module 2 | Medium        | **Miguel Cabral**, **Tiago Carvalho** | 100%  |
| AU-012     | Support Profile Picture | Module 2 | Medium        | **Tiago Carvalho**  | 100%  |
| AU-013     | Notify Auction Ended    | Module 3 | Medium        | **Tiago Carvalho** | 100%  |
| AU-016     | View Personal Notifications| Module 2 | Medium     | **Afonso Pereira**   | 100%  |
| AU-017     | View Favourite Auctions | Module 3 | Medium     | **Miguel Cabral**  | 100%  |
| AU-010     | Fund Account With Stripe| Module 2 | Medium      | **Tiago Carvalho**  | 70%   |
| AU-011     | Withdraw with Stripe    | Module 2 | Medium   | **Tiago Carvalho** | 70%   |
| AU-014     | Notify Auction Canceled | Module 3 | Medium   | **Vítor Pereira**   | 0%   |
| AU-015     | Notify Auction Ending Soon | Module 3 | Medium   | **Vítor Pereira**  | 0%   |
| AU-018     | Unban Appeal            | Module 2 | Low   | **Vítor Pereira**   | 0%   |
| AU-019     | Report Auction          | Module 3 | Low   | **Miguel Cabral**  | 0%   |

###### Bidder

| Identifier | Name                         | Module   | Priority | Team Members    | State |
| ---------- | ---------------------------- | -------- | -------- | -------------- | ----- |
| BD-001     | View Auction Bidding History | Module 3 | High     | **Miguel Cabral** ,  **Afonso Pereira** | 100%  |
| BD-002     | Place Open Bid               | Module 3 | High     | **Tiago Carvalho**   | 100%   |
| BD-004     | Notify Bid on Owned Auction  | Module 3 | Medium   | **Tiago Carvalho**,  **Afonso Pereira**  | 100%   |
| BD-005     | Notify Auction Ended         | Module 3 | Medium     | **Tiago Carvalho**,  **Afonso Pereira**   | 100%  |
| BD-007     | Notify Auction Winner        | Module 3 | Medium   | **Tiago Carvalho**  | 100%   |
| BD-009     | Notify Auction New Bid        | Module 3 | Medium   | **Tiago Carvalho**  | 100%   |
| BD-006     | Notify Auction Canceled        | Module 3 | Medium     | **Tiago Carvalho**,  **Afonso Pereira**   | 100%  |
| BD-003     | Rate Seller                  | Module 2 | Medium   | **Vítor Pereira**  | 0%   |
| BD-008     | Notify Auction Ending Soon  | Module 3 | Medium   | **Vítor Pereira**   | 0%   |
| BD-0010    | Place Closed Letter Bid  | Module 3 | Low   | **Vítor Pereira**   | 0%   |

###### Auction Owner

| Identifier | Name           | Module   | Priority | Team Members     | State |
| ---------- | -------------- | -------- | -------- | -------------- | ----- |
| AO-001     | Edit Auction   | Module 3 | High     | **Tiago Carvalho**  | 100%  |
| AO-002     | Cancel Auction | Module 3 | High     | **Tiago Carvalho** | 100%   |
| AO-003     | Delete Auction | Module 3 | High     | **Tiago Carvalho** | 100%   |
| AO-004     | Manage Auction Status  | Module 3 | Medium   | **Tiago Carvalho**  | 100%  |
| AO-005     | Receive Payment | Module 3 | Medium   | **Tiago Carvalho** | 100%   |
| AO-006     | Notify Bid On Auction | Module 3 | Medium   | **Tiago Carvalho**,  **Afonso Pereira** | 100%   |
| AO-007     | Notify Auction Ended| Module 3 | Medium   | **Tiago Carvalho**, **Afonso Pereira**  | 100%  |
| AO-008     | Notify Auction Canceled | Module 3 | Medium   | **Tiago Carvalho** | 0%   |
| AO-009     | Notify Auction Ending Soon | Module 3 | Medium   | **Tiago Carvalho** | 0%   |

###### Administrator

| Identifier | Name                     | Module   | Priority | Team Members    | State |
| ---------- | ------------------------ | -------- | -------- | -------------- | ----- |
| AD-001     | Manage Auctions          | Module 5 | Medium   | **Miguel Cabral**, **Afonso Pereira**   | 100%   |
| AD-002     | Administrator Accounts   | Module 5 | Medium   | **Miguel Cabral**,  **Afonso Pereira**  | 100%  |
| AD-003     | Administer User Accounts | Module 5 | Medium   | **Miguel Cabral**   | 100%   |
| AD-004     | Block and Unblock Users  | Module 5 | Medium   | **Miguel Cabral**  | 100%       |
| AD-005    | Delete User Account| Module 5 | Medium   | **Miguel Cabral**   | 100%   |
| AD-006     | Search Auctions   | Module 5 | Medium   | **Miguel Cabral**  | 100%   |
| AD-007     | Search Users | Module 5 | Medium   | **Miguel Cabral**   | 100%   |
| AD-008     | Manage Categories  | Module 5 | Medium   | **Miguel Cabral**  |     100%  |
| AD-009     | View Statistics  | Module 5 | Medium   | **Miguel Cabral**  |    100%   |
| AD-015     | Manage Auction Reports  | Module 5 | Low  | **Afonso Pereira** | 100%      |
| AD-011     | Flag Auctions        | Module 5 | Low   | **Vítor Pereira**  | 0%   |
| AD-012     | View Flagged Auctions   | Module 5 | Low   | **Vítor Pereira** | 0%   |
| AD-013     | Flag Users | Module 5 | Low   | **Vítor Pereira**  | 0%   |
| AD-014     | View Flagged Users  | Module 5 | **Vítor Pereira**   | **Vitor Pereira** | 0%     |


---

## A10: Presentation

In this artifact is shown the final product with a brief description and a video of some features.

### 1. Product presentation
AuctionHub is your premier destination for discovering and acquiring unique items through a seamless online auction experience. Whether you're a collector seeking rare artifacts or simply looking for great deals, AuctionHub offers a user-friendly platform to browse, bid, and win items from the comfort of your home.

Create an account, deposit funds and explore a wide range of auctions that pique your interest. Not ready to bid immediately? You can follow auctions to receive real-time notifications on new bids and stay informed.

For sellers, AuctionHub provides an efficient avenue to monetize items you no longer need. Submit an auction with detailed information about your product. Monitor bids as they come in, and upon a successful sale, the proceeds will be promptly available in your account for withdrawal.



### 2. Video presentation

[Here](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/lbaw24136.mp4) you can watch the video with some features.

![fproduct](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/pa/fproduct.png)
<figcaption>Fig.11 - Video Screenshot.</figcaption>
<br> 

---

## Revision history

Changes made to the first submission:


---

GROUP136, 22/12/2024

* Afonso Pereira up202107138@up.pt
* Miguel Cabral up2022004996@up.pt
* Tiago Carvalho up202103339@up.pt (editor)