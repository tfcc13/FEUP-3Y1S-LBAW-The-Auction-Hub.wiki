









# ER: Requirements Specification Component
The Auction Hub, a project designed to be the leading online auction platform for high-value luxury items built on a foundation of trust, authenticity and security. We offer an exclusive experience tailored for discerning customers, providing an easy-to-use platform for buying and selling exquisite goods with confidence.

## A1: The Auction Hub

The Auction Hub is a web-based platform designed to intermediate online auctions for high-value, exquisite items. Private users can buy and sell luxury goods such as fine art, rare collectibles, luxury watches, high-end fashion and couture, jewelry and gemstones.



There's been a demand increase for high-end items among affluent buyers, such as collectors, high-fashion enthusiasts and connoisseurs of luxury goods. These individuals seek reliable platforms where they can access and purchase this type of items that are often difficult to find in traditional retail markets. At the same time sellers also have a need for a trusted platform to reach their target audience and to conduct safe transactions.

Our application aims to bridge this gap by providing a user-friendly, web-based auction platform that allows live auctions to take place in real time. Users can browse, search, bid, create and follow active auctions, having the convenience of filtering by categories, price, sellers ratings, auction create and end dates. Additionally, the platform allows users to access their auction history, view statistics, and explore other user's profiles, creating a community of trust and credibility.

The users are divided in three groups:


- Authenticated Users - Are registered members of the platform with full access to the auction functionalities. They can search and follow existing auctions, view other users profiles to check their rating and ration between created auctions and sold items. They can take different roles, as sellers they become auction owners and can sell items with the ability to choose listing types and pricing models, they also have access to their auction history. As buyers users can bid on other people auctions and rate them after a purchase to contribute to the community's trustworthiness. 

- Administrators - Manage the platforms operations, ensuring things run smoothly. They are able to edit and delete, auctions, categories and users as well oversee reports. They are a specialization of authenticated user.

- Guests - Are unregistered users with limited access to the platform. They can browse and view active auctions but cannot access to sellers information or participate in bidding. Must register or login to buy, sell and view users profiles.

- Bidders - Bidders are users who actively participate in auctions by placing bids on items. They may be authenticated users or sellers acting as buyers in different auctions. After purchasing an item, they can rate sellers to help maintain community trust. A bidder must have an active account to participate in auctions

- Sellers - Sellers are users who own auctions and offer items for sale. They can set up new auctions, choose listing types and pricing models, and manage their auction history. A seller can also participate as a bidder in other auctions, but they are primarily focused on selling items.

- Google Oauth Users  - Users who authenticate and register using Google's OAuth API. This authentication method simplifies registration and login processes for users who prefer to link their platform accounts to their Google credentials. Google OAuth users are treated the same as Authenticated Users, with access to all auction functionalities once logged in.

- Stripe Users - Users who engage in transactions using Stripe as the payment method. Stripe handles payments for users who bid, purchase items, or deposit funds into their account for auction-related activities. The system will integrate Stripe for secure processing of financial transactions and deposit management.

---


## A2: Actors and User stories

This section outlines the actors and user stories, detailing the roles and interactions of users on the platform, along with the business requirements. It serves as a concise documentation of the project’s functional and operational specifications. 


### 1. Actors

System actors are represented in Fig.1 and described in Table.1.

![actors](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/er/actors.png)



<figcaption>Fig.1 - System Actors</figcaption>



| Identifier          | Description                                                                                                                                    |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| **User**            | A generic user who can browse, view active auctions, search for all auctions, and view user profiles.                                            |
| **Authenticated User**   | A user who has signed in can create, bid on, and view followed auctions, as well as report inappropriate auctions.                        |
| **Bidder**          | An authenticated user who can bid on auctions, view bidding history, and rate sellers after a completed auction.                                   |
| **Auction Owner**   | An authenticated user who can create, edit, manage, and cancel their own auctions, as well as receive payments directly after a sale.             |
| **Administrator**   | A user responsible for managing auctions, handling auction reports, canceling auctions, and overseeing categories.                                |
| **Stripe**       | A payment system that facilitates direct purchases by transferring money from a bidder to the auction owner when an auction item is bought.        |

<figcaption>Table.1 - System Actors</figcaption>


### 2. User Stories

### User (Generic)

| Identifier | Name                        | Priority | Responsible     | Description                                                                              |
| ---------- | --------------------------- | -------- | --------------- | ---------------------------------------------------------------------------------------- |
| US-001     | View Active Auctions        | High     | Afonso Pereira  | As a user, I want to view a list of active auctions so I can browse available items.      |
| US-002     | Search Auctions by Keywords             | High     | Miguel Cabral   | As a user, I want to search for specific auctions using keywords to find relevant items.  |
| US-003     | Search Auctions by Text             | High     | Miguel Cabral   | As a user, I want to search for specific auctions using full text search to find relevant items.  |
| US-004     | View User Profiles          | High     | Vítor Pereira   | As a user, I want to view profiles of sellers or bidders to assess their reputation.      |
| US-005     | Login                | High     | Afonso Pereira  | As a user, I want to log in the platform securely.                        |
| US-006     | Registration                | High     | Miguel Cabral   | As a user, I want to register an account to participate in auctions.                     |
| US-007     | Browse Auctions by Category | Medium     | Tiago Carvalho  | As a user, I want to browse auctions by category to find items I’m interested in.         |
| US-008     | Recover Password            | Medium     | Tiago Carvalho  | As a user, I want to recover my password if I forget it.                                 |
| US-009     | Delete Account              | Medium   | Vítor Pereira   | As a user, I want to delete my account if I no longer wish to use the platform.           |
| US-010     | Login with Google Google Outh API | Medium   | Vítor Pereira   | As a user, I want to login with my Google credentials.           |


<figcaption>Table.2 - User user stories</figcaption>


### Authenticated User

| Identifier | Name                       | Priority | Responsible     | Description                                                                                                                          |
| ---------- | -------------------------- | -------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| AU-001     | Create Auction             | High     | Afonso Pereira  | As an authenticated user, I want to create a new auction to sell my items.                                                           |
| AU-002     | Bid on Auction             | High     | Miguel Cabral   | As an authenticated user, I want to place bids on auctions to purchase items.                                                        |
| AU-003     | View My Bidding History    | High     | Tiago Carvalho  | As an authenticated user, I want to view my past bids to track my auction activities.                                                |
| AU-004     | View My Auctions           | High     | Vítor Pereira   | As an authenticated user, I want to view the auctions I have created to track their progress.                                        |
| AU-005     | Logout               | High     | Afonso Pereira  | As an authenticated user, I want to log out of the platform securely.                        |
| AU-006     | Follow Auction             | Medium     | Miguel Cabral   | As an authenticated user, I want to follow auctions of interest to receive updates.                                                  |
| AU-007     | View Followed Auctions     | Medium     | Afonso Pereira  | As an authenticated user, I want to view auctions I am following to stay updated.                                                    |
| AU-008     | View Profile               | Medium     | Vítor Pereira   | As an authenticated user, I want to view my profile to check my account details.                                                     |
| AU-009     | Edit Profile               | Medium     | Afonso Pereira  | As an authenticated user, I want to edit my profile to update my personal information.                                               |
| AU-010     | Fund Account with Stripe | Medium  | Tiago Carvalho  | As an authenticated user, I want to fund  my account to bid on Auctions using Stripe.                                                    |
| AU-011     | Withdraw with Stripe | Medium  | Tiago Carvalho  | As an authenticated user, I want to withdraw money from my account using Stripe.                                                    |
| AU-012     | Support Profile Picture    | Medium   | Miguel Cabral   | As an authenticated user, I want to upload a profile picture to personalize my account.                                              |
| AU-013     | Notify Auction Ended       | Medium     | Vítor Pereira   | As an authenticated user, I want to be notified when an auction I am following has ended.                                     |
| AU-014     | Notify Auction Canceled    | Medium     | Afonso Pereira  | As an authenticated user, I want to be notified when an auction I am following is canceled.                                        |
| AU-015     | Notify Auction Ending Soon | Medium     | Tiago Carvalho  | As an authenticated user, I want to be notified when an auction I am following is about to end so I can make final decisions. |
| AU-016     | View Personal Notifications| Medium   | Tiago Carvalho  | As an authenticated user, I want to view personal notifications to stay informed.                                                    |
| AU-017     | View Favorite Auctions | Medium  | Miguel Cabral  | As an authenticated user, I want to view my favorite auctions to see products that i was/am very interested in.                                                    |
| AU-018     | Unban Appeal | Low  | Miguel Cabral  | As an authenticated user, if banned, I want to appeal for my unban so I can regain user privileges.                                                    |
| AU-019     | Report Auction             | Low      | Tiago Carvalho  | As an authenticated user, I want to report inappropriate auctions for platform review.                                               |

<figcaption>Table.3 - Authenticated User user stories</figcaption>

### Bidder

| Identifier | Name                         | Priority | Responsible     | Description                                                                                                                                  |
| ---------- | ---------------------------- | -------- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| BD-001     | View Auction Bidding History | High     | Vítor Pereira   | As a bidder, I want to view the bidding history of an auction to assess competition.                                                         |
| BD-002     | Place Open Bid               | High     | Miguel Cabral   | As a bidder, I want to place an open bid where my bid amount is visible to other participants, to encourage competitive bidding.             |
| BD-003     | Rate Seller                  | Medium     | Afonso Pereira  | As a bidder, I want to rate the seller after completing a transaction to provide feedback.                                                   |
| BD-004     | Notify Bid on Owned Auction  | Medium     | Vítor Pereira   | As a bidder, I want to be notified when a new bid is placed on an auction I own to keep track of its activity.                               |
| BD-005     | Notify Auction Ended       | Medium     | Vítor Pereira   | As a bidder, I want to be notified when an auction I am participating in has ended.                                     |
| BD-006     | Notify Auction Canceled    | Medium     | Afonso Pereira  | As a bidder, I want to be notified when an auction I am involved in is canceled.                                        |
| BD-007     | Notify Auction Winner      | Medium     | Miguel Cabral   | As a bidder, I want to be notified when I win an auction.                                                               |
| BD-008     | Notify Auction Ending Soon | Medium     | Tiago Carvalho  | As a bidder, I want to be notified when an auction I am participating in is about to end so I can make final decisions. |
| BD-009     | Notify Auction New Bid | Medium     | Tiago Carvalho  | As a bidder, I want to be notified when an auction I am participating in has a new bid so I can take a decision. |
| BD-010     | Place Closed Letter Bid      | Low   | Tiago Carvalho  | As a bidder, I want to place a closed letter bid where my bid amount is hidden from others until the auction ends, to keep my offer private. |


<figcaption>Table.4 - Bidder user stories</figcaption>

### Auction Owner

| Identifier | Name                        | Priority | Responsible     | Description                                                                                                           |
| ---------- | --------------------------- | -------- | --------------- | --------------------------------------------------------------------------------------------------------------------- |
| AO-001     | Edit Auction                | High     | Miguel Cabral   | As an auction owner, I want to edit my auction details to make corrections or updates.                                |
| AO-002     | Cancel Auction              | High     | Tiago Carvalho  | As an auction owner, I want to cancel an auction if the item is no longer available.                                  |
| AO-003     | Delete Auction       | High   | Tiago Carvalho   | As an auction owner, I want to delete an auction if i made a mistake when creating it. |
| AO-004     | Manage Auction Status       | Medium   | Vítor Pereira   | As an auction owner, I want to manage the status of my auction (e.g., close early) to maintain control over my sales. |
| AO-005     | Receive Payment             | Medium     | Afonso Pereira  | As an auction owner, I want to receive payments after a successful auction to finalize the sale.                      |
| AO-006     | Notify Bid on Owned Auction | Medium     | Miguel Cabral   | As an auction owner, I want to be notified when a new bid is placed on my auction.                                    |
| AO-007     | Notify Auction Ended        | Medium     | Tiago Carvalho  | As an auction owner, I want to be notified when my auction has ended to review the final bids or actions.             |
| AO-008     | Notify Auction Canceled     | Medium     | Vítor Pereira   | As an auction owner, I want to be notified when an auction I own has been canceled.                                   |
| AO-009     | Notify Auction Ending Soon  | Medium     | Afonso Pereira  | As an auction owner, I want to be notified when an auction I created is about to end so I can prepare to review bids. |



<figcaption>Table.5 - Auction Owner user stories</figcaption>

### Administrator

| Identifier | Name                   | Priority | Responsible     | Description                                                                                     |
| ---------- | ---------------------- | -------- | --------------- | ----------------------------------------------------------------------------------------------- |
| AD-001     | Manage Auctions        | Medium     | Miguel Cabral   | As an administrator, I want to manage all auctions to ensure compliance with platform policies. |
| AD-002     | Administrator Accounts | Medium     | Afonso Pereira  | As an administrator, I want to create and manage administrator accounts to maintain platform control.  |
| AD-003     | Administer User Accounts| Medium     | Miguel Cabral   | As an administrator, I want to search, view, edit, and create user accounts to manage the user base.  |
| AD-004     | Block and Unblock User Accounts | Medium | Tiago Carvalho  | As an administrator, I want to block and unblock user accounts to maintain platform security.         |
| AD-005     | Delete User Account    | Medium     | David Pereira   | As an administrator, I want to delete user accounts to remove inactive or problematic users.         |
| AD-006     | Search Auctions      | Medium   | Miguel Cabral   | As an administrator, I want to search auctions so I can easily find specific auctions.      |
| AD-007     | Search Users      | Medium   | Afonso Pereira   | As an administrator, I want to search users so I can easily find specific users.      |
| AD-008     | Manage Categories      | Medium   | David Pereira   | As an administrator, I want to manage auction categories to organize listings effectively.      |
| AD-009     | Flag Auctions     | Low   | Tiago Carvalho   | As an administrator, I want to flag specific auctions so I can monitor them for potential issues or violations.       |
| AD-010     | View Flagged Auctions     | Low   | Miguel Cabral   | As an administrator, I want to view all flagged auctions in one place so I can easily access and manage them.      |
| AD-011     | Flag Users     | Low   | Vitor Pereira  | As an administrator, I want to flag specific users so I can keep track of their activity and ensure compliance.      |
| AD-012     | View Flagged Users    | Low   | Afonso Pereira  | As an administrator, I want to view all flagged users centrally so I can quickly access their profiles and manage actions.      |
| AD-013     | Manage Auction Reports | Low     | Tiago Carvalho  | As an administrator, I want to handle auction reports to resolve disputes or violations.        |

<figcaption>Table.6 - Administrator user stories</figcaption>

### 3. Supplementary Requirements


#### 3.1. Business rules
| *Code*   | *Description*                                                                                       |
|------------|-------------------------------------------------------------------------------------------------------|
|BR.101    |Administrator accounts are independent of the user accounts, i.e. they cannot create or participate in auctions.|
|BR.102    |An auction can only be canceled if there are no bids.|
|BR.103    |A user cannot bid if his bid is the current highest.
|BR.104    |When a bid is made in the last 15 minutes of the auction, the auction deadline is extended by 30| minutes.
|BR.105    |A bid must have the minimum duration of 24 hours and a maximum of 30 days.|
|BR.106    |Violation of any rules will result in a account suspension or even termination.|
|BR.107    |There is a Transaction fee but it may vary according to the type of auction and price of the item.|
|BR.108     |All auctions a user wishes to do, must pass a thorough verification of the user and of the item.|
|BR.109     |There are item's that are not allowed to be sold in our platform, any attempt in selling one of the following items will result in a permanent ban and possibility of legal problems: illegal items (stolen, counterfeit items, prohibited by law...), Non collectable weapons, Drugs, Human parts, Hazardous Materials, Endangered species, Adult Content, Intellectual property, Gambling items, Financial Instrument items, Services, Government ID's, Medical devices, Racist or any type of Hate Materials, Digital Goods, Prepaid Cards|
| BR.110     |  Users must be at least 18 years old to register, bid, or sell on the platform.                         |
| BR.111     |  Items listed for auction must have a minimum value of $1,000.                                          |
| BR.112     |  Each user is limited to one account; multiple accounts are not allowed to prevent manipulation.        |
| BR.113     |  Auctions must have a minimum duration of 24 hours and a maximum duration of 30 days.                   |
| BR.114     |  Only supported payment methods through integrated gateways (e.g., PayPal, Stripe) are allowed.         |
| BR.115     |  Users are restricted from canceling a bid once it has been placed, except under specific, predefined conditions (e.g., technical error). |
| BR.116     |  Guests cannot have access to user profiles nor bid in auctions. |
| BR.117     |  Upon account deletion, shared user data (ratings and participated auctions data ) is kept in an anonymous format. |



<figcaption>Table.7 - Business rules.</figcaption>

#### 3.2. Technical requirements

- **TR.101 - Availability :** An auction platform must be available at all times, as users need constant access to bid on items and monitor auctions. Downtime can cause frustration, lost bids, and decreased trust in the platform, ultimately leading to financial losses.

- **TR.103 - Compatibility (Docker containerization):** Ensuring that the platform can run across different environments using Docker provides seamless deployment and scalability. This makes the site flexible, easier to manage, and ensures that there are no compatibility issues, which is critical as the platform grows.

- **TR.107 - Payment Gateway:** A secure and reliable payment gateway is essential for processing transactions safely. Auctions involve real money, so integrating trusted gateways like PayPal or Stripe ensures that users' financial data is protected, fostering trust and preventing security breaches.


| *Code*   | *Name*              | *Description*                                                                                      |
|------------|-----------------------|------------------------------------------------------------------------------------------------------|
| **TR.101**     | **Availability**           | **The platform must be available 24 hours every day, with +90% uptime.**                                |
| TR.102     | Responsive Design      | The design must be responsive, using frameworks like Bootstrap or Tailwind CSS to support all devices.|
| **TR.103**     | **Compatibility**          | **The platform must be containerized using Docker for cross-platform compatibility and easier deployment.**|
| TR.104     | Scalable DB            | The platform must use a scalable database solution, such as PostgreSQL, to handle growing data needs. |
| TR.105     | Real-time Bidding      | The platform must support real-time bidding using WebSockets or Server-Sent Events (SSE).             |
| TR.106     | API                    | A RESTful API must be provided to allow integration with external services like shipping or analytics. |
| **TR.107**     | **Payment Gateway**        | **The platform must integrate with secure payment gateways (e.g., PayPal, Stripe) to process transactions.**|
| TR.108     | Usability              | The platform must be user-friendly, ensuring an intuitive interface and easy navigation.              |
| TR.109     | Notification System    | The platform must support email and push notifications for bidding updates, auction status, and messages.|

<figcaption>Table.8 - Technical requirements.</figcaption>

#### 3.3. Restrictions

| *Code*   | *Name*                        | *Description*                                                                                       |
|------------|---------------------------------|-------------------------------------------------------------------------------------------------------|
| RS.301     | Deadline           | Application database has to use PostgreSQL         |
| RS.302     | Database         | Application must be delivered before semester ends.         |
| RS.303     | Payment Processor         | The application must allow PayPal as a payment process service .         |
| RS.304     | Data Storage Duration           | User data cannot be stored for a more than 5 years, upon that data is deleted.         |

<figcaption>Table.9 - Restrictions.</figcaption>

---


## A3: Information Architecture

This artifact provides a visual representation of the structure and organization of The Auction Hub platform. It aids in identifying and defining user requirements, while also offering a preview of the product interface.

The artifact includes both the sitemap and wire frames, offering a clear overview of the platform's navigation and layout.

### 1. Sitemap

The following sitemap provides a visual representation of the structure and navigation flow within The Auction Hub platform.

![sitemap_4_](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/er/sitemap.jpg)
<figcaption>Fig.2 - Application sitemap.</figcaption>

### 2. Wireframes

The following wireframes illustrate a representation of some of the most important pages of the application,

#### UI11: Landing Page

![New_Landing_Page](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/er/new_landing_page.jpg)

<figcaption>Fig.3 - Landing page wire frame</figcaption>

<br>

1. Search bar for current auctions.
2. Auctions categories.
3. Highlighted auctions in a carousel style display.
4. Description of the highlighted auction with access to it.



#### UI12: User Profile Page

![The_Auction_Hub_Other_User_profile](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/er/the_auction_hub_other_user_profile.jpg)

<figcaption>Fig.4 - User profile wire frame</figcaption>
<br>


1. Provides easy access to different sections of the platform for seamless user navigation.
2. The Auction Hub logo with link to home page.
3. Allows users to report other users directly from the interface.
4. Displays a list of ongoing auctions for the current user.
5. Grants access to the user’s past auction activity.
6. Offers insights into the user’s auction statistics, including items sold, bought, and other metrics.
7. Bottom navigation bar includes some helpful links.

#### UI13:Auction Page 

![Auction_Page](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/er/auction_page.jpg)
<figcaption>Fig.5 - Auction page wire frame</figcaption>
<br>

1. Buttons to bid or follow the current auction.
2. Auction owner info with access to the the auction owner profile.
3. Photo view selection.
4. Grants access to the user’s past auction activity.
5. Displays a list of ongoing auctions for the current user.


#### UI14: User Auctions

![My_Auctions_Page](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/er/my_auctions_page.jpg)


<figcaption>Fig.6 - User auction page wire frame</figcaption>
<br>

1. User most recent current auctions display.
2. Edit and delete buttons of an current auction

---


## Revision history

Changes made to the first submission:
1. Updated actors with specific auth API
2. Added user stories to Administrator and Authenticated User.
3. Updated site map.
4. Updated access groups.
5. Updated user stories :
    - changed user stories priorities;
    - added user stories for API's;
    - separated search auctions user stories (browse, FTS, simple);
    - deleted a duplicated create auction.

***

GROUP1306, 10/10/2024

* Afonso Pereira up202107138@up.pt 
* Miguel Cabral up2022004996@up.pt 
* Tiago Carvalho up202103339@up.pt (editor)
* Vitor Pereira up202207715@up.pt