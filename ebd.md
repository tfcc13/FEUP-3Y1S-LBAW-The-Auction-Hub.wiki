# EBD: Database Specification Component

The Auction Hub, a project designed to be the leading online auction platform for high-value luxury items built on a foundation of trust, authenticity and security. We offer an exclusive experience tailored for discerning customers, providing an easy-to-use platform for buying and selling exquisite goods with confidence.

---

## A4: Conceptual Data Model


The goal of this artifact is to describe the conceptual model of the database and its corresponding business logic. This ensures that the database structure aligns with the functional requirements of the system.

### 1. Class Diagram

The UML diagram in Figure 1 illustrates the primary entities of The Auction Hub, detailing their relationships, attributes domains, and cardinality.  This model serves as the structural basis for The Auction Hub database design and organization.

![lbaw_data](https://github.com/tfcc13/FEUP-3Y1S-LBAW-The-Auction-Hub/blob/main/docs/images/ebd/lbaw_data.jpg)
<figcaption>Fig.1 - Conceptual Model UML Diagram.</figcaption>
<br>

### 2. Additional Business Rules

| *Code*   | *Description*                                                                                       |
|------------|-------------------------------------------------------------------------------------------------------|
|BR.118    | A User cannot bid on its own auctions. |
|BR.119    | A User cannot follow an already followed auction. |
|BR.120    | A User cannot follow his owned auctions. |
|BR.121    | A User cannot bid on his owned auctions. |
|BR.122    | A User only bids if theirs enough balance in his account. |
|BR.123    | A User cannot follow his owned auctions. |
|BR.124    | A User can only report auctions once per auction. |
|BR.125    | A User cannot add duplicated auctions (i.e. same title and description). |
|BR.126    | User wins an auction if his bid is the highest when the auction ends. |
|BR.127    |A banned User cannot follow auctions or bid. |



---

## A5: Relational Schema, Validation, and Schema Refinement


This section outlines the conversion of the conceptual model into a relational schema, including validation of the relational model, ensuring it meets normalization standards (such as BCNF).

### 1. Relational Schema

The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys, and other integrity rules such as `UNIQUE`, `DEFAULT`, `NOT NULL`, and `CHECK`.   
The schemas are represented in compact notation.

#### Relation Reference Table


| Relation Reference | Relation Compact Notation |
|--------------------|--------------------------|
| R01                | User(<u>id</u>, email **UK NN**, username **UK NN**, name **NN**, password, birth_date **NN CK(birth_date < TODAY - INTV '18 Y')**, credit_balance **DF 0 NN**, admin **DF F**, state **DF 'Active'**, rating **DF N CK(rating BTW 1 AND 5 OR rating IS N)**) |
| R02                | Address(street **NN**, city **NN**, district **NN**, zip_code **NN**, country **NN**, user_id -> User) |
| R03                | UserImage(<u>id</u>, path **NN**, user_id -> User)  |
| R04                | Auction(<u>id</u>, title **NN**, description **DF N**, start_price **CK(start_price>1000)**, current_bid **DF N**, start_date **DF NOW NN**, end_date **DF N CK(end_date>start_date)**, state **DF Ongoing**, user_id -> User, category_id -> Category) |
| R05                | AuctionImage(<u>id</u>, path **NN**, <u>auction_id</u> -> Auction)  |
| R06                | Follows(<u>user_id</u>->User, <u>auction_id</u> -> Auction) |
| R07                | Category(<u>id</u>, name **UK NN**) |
| R08                | AuctionWinner(user_id -> User, auction_id -> Auction, rating **DF N CK((rating >= 1 AND rating <= 5) OR rating IS N)**)  |
| R09                | Bid(<u>id</u>, amount **NN CK(amount>1000)**, bid_date **DF NOW**, user_id -> User, auction_id -> Auction)  |
| R10                | Notification(<u>id</u>, content **NULL**, date **DF NOW NN**, view_status **DF F**,  user_id -> User, <u>bid_id<u> -> Bid, <u>report_id</u> -> Report, <u>auction_id<u> -> Auction **CK** ((user_id **IS NOT N**)::int + (bid_id **IS NOT N**)::int + (report_id **IS NOT N**)::int + (auction_id **IS NOT N**)::int = 1))  |
| R11                | Report(<u>user_id</u> -> User, <u> auction_id </u> -> Auction, description **NN**, view_status **DF F**, date **DF TODAY**, state **DF 'Pending'** )  |
| R12                | MoneyManager(<u>id</u>, amount **NN CK(amount > 0)**, operation_date **DF NOW**, state **DF PENDING**, type, <u>user_id</u> -> User, <u> user_recipient_id </u> -> User, **CK** (type **IN** ('Deposit';'Withdraw') **AND** user_recipient_id **IS N**) **OR** (type == 'Transaction' **AND** user_recipient_id **IS NOT N**))  |

Legend:
- UK -> UNIQUE KEY
- NN -> NOT NULL
- CK -> CHECK
- DF -> DEFAULT
- F -> FALSE
- N -> NULL
- BTW - BETWEEN

### 2. Domains

Additional domains for attributes can also be specified in compact form, using the following notation:

| Domain Name | Domain Specification |
|-------------|----------------------|
| Today     | DATE DEFAULT CURRENT_DATE |
| INTV '18 Y | INTERVAL '18 years' |
| NOW | TIMESTAMP DEFAULT NOW() |
| User State    | ENUM ('Active', 'Deleted', 'Banned') |
| Auction State    | ENUM ('Ongoing', 'Resumed', 'Canceled') |
| Report State    | ENUM ('Pending', 'Received', 'Dismissed') |
| Money Type    | ENUM ('Deposit', 'Withdraw', 'Transaction') |
| Money State   | ENUM ('Pending', 'Approved', 'Denied') |


### 3. Schema Validation

Identification of functional dependencies and the normalization of the relational schema.

#### Functional Dependencies and Normalization

| TABLE R01                  | User                |
|----------------------------|---------------------|
|**Keys**:                   | {id}, {email}, {username}, {id,email}, {id,username} {id,email, username}       |
|**Functional Dependencies**:|                     |
|FD0101                      | id -> {email, username, name, password, birth_date, credit_balance, admin, state,rating } |
|FD0102                      | email -> {id, username, name, password, birth_date, credit_balance, admin, state,rating} |
|FD0103                      | username -> {id, email, name, password, birth_date, credit_balance, admin, state,rating} |
| **Normal Form**            | BCNF because the left side of every functional dependency is a superkey.             |

| TABLE R02                  | Address                |
|----------------------------|---------------------|
|**Keys**:                   | {id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | id -> {street, city, district, zip_code, country } |
| **Normal Form**            | BCNF because the left side of every functional dependency is a superkey.              |

| TABLE R03                  | UserImage                |
|----------------------------|---------------------|
|**Keys**:                   | {id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | id -> {user_id, path} |
| **Normal Form**            | BCNF because the left side of every functional dependency is a superkey.              |



| TABLE R04                  | Auction                |
|----------------------------|---------------------|
|**Keys**:                   | {id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | id -> {title, description, start_price, start_date, end_date, state} |
| **Normal Form**            | BCNF because the left side of every functional dependency is a superkey.              |

| TABLE R05                  | AuctionImage                |
|----------------------------|---------------------|
|**Keys**:                   | {id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | id -> {auction_id, path} |
| **Normal Form**            | BCNF because the left side of every functional dependency is a superkey.              |

| TABLE R06                  | Follows                |
|----------------------------|---------------------|
|**Keys**:                   | {user_id, auction_id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | {user_id, auction_id} -> {} |
| **Normal Form**            | BCNF because the functional dependency is trivial.              |

| TABLE R07                  | Category                |
|----------------------------|---------------------|
|**Keys**:                   | {id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | id -> {name} |
| **Normal Form**            | BCNF because the left side of every functional dependency is a superkey.              |


| TABLE R08                  | AuctionWinner                |
|----------------------------|---------------------|
|**Keys**:                   | {user_id, auction_id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | {user_id, auction_id} -> {rating} |
| **Normal Form**            | BCNF because the left side of every functional dependency is a superkey.                |

| TABLE R09                  | Bid                |
|----------------------------|---------------------|
|**Keys**:                   | {id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | id -> {amount, bid_state} |
| **Normal Form**            | BCNF because the left side of every functional dependency is a superkey.              |

| TABLE R10                  | Notification                |
|----------------------------|---------------------|
|**Keys**:                   | {id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | id -> {content, date, type, start_date, view_status} |
| **Normal Form**            | BCNF because the left side of every functional dependency is a superkey.              |

| TABLE R11                  | Report                |
|----------------------------|---------------------|
|**Keys**:                   | {user_id, auction_id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | {user_id, auction_id}  -> {description, view_status, state} |
| **Normal Form**            | BCNF because the left side of every functional dependency is a superkey.               |

| TABLE R12                  | MoneyManager                |
|----------------------------|---------------------|
|**Keys**:                   | {id}      |
|**Functional Dependencies**:|                     |
|FD0101                      | id > {amount, operation_date, state, type} |
| **Normal Form**            |         BCNF because the left side of every functional dependency is a superkey.       |

---

## A6: Indexes, Triggers, Transactions, and Database Population

This artifact presents the physical schema of the database and outlines strategies for optimizing performance and ensuring data integrity. It includes the identification and characterization of indexes to enhance query performance, the support of data integrity through triggers, and the definition of user-defined functions to automate actions in response to specific events.

It also provides an overview of the database's workload and includes a comprehensive SQL script for creating the database, defining integrity constraints, indexes, and triggers. A separated script is also provided to populate the database with initial data, preparing the system for testing and setup.

### 1. Database Workload

A thorough understanding of the application's workload and performance goals is essential for designing an efficient and scalable database. The estimation of the number of tuples in each relation, as well as projections for their growth over time helps in anticipating how tables will evolve and how frequently they will be accessed.

The following table outlines the predicted growth for each table, providing a clear view of expected data expansion.

| Relation Reference | Relation Name | Order of Magnitude | Estimated Growth |
|--------------------|---------------|--------------------|------------------|
| R01                | User        | 20k             | 10 / day           |
| R02                | Address        | 20k               | 10 / day           |
| R03                | UserImage        | 20k               | 10 / day           |
| R04                | Auction        | 1.5k               | 5 / day           |
| R05                | AuctionImage        | 10k               | 50 / day           |
| R06                | Follows       | 30k               | 20 / day           |
| R07                | Category        | 5              | 0           |
| R08                | AuctionWinner        | 1.5k               |5 / day  |
| R09                | Bid        | 15k               | 50 / day           |
| R10                | Notifications        | 60k               | 50 / day           |
| R11                | Report        | 50               | 1 / day           |
| R12                | MoneyManager        | 100k               | 100 / day           |




### 2. Proposed Indices

#### 2.1 Performance Indices

Performance indices for the most important tables to to improve queries to the database.

| **Index**       | IDX01                                  |
|-----------------|----------------------------------------|
| **Relation**    | users                                  |
| **Attribute**   | username                               |
| **Type**        | Hash                                   |
| **Cardinality** | High                                   |
| **Clustering**  | No                                     |
| **Justification**| The 'users' table is one of the largest in the database, and the username field is frequently queried. To optimize performance, an index has been created on this column. Given that exact matches are typically required for username lookups, a Hash index was selected for its efficiency in handling such queries. |

```sql
 CREATE INDEX idx_search_username ON users USING HASH (username); 
``` 

| **Index**       | IDX02                                  |
|-----------------|----------------------------------------|
| **Relation**    | notification                                  |
| **Attribute**   | user_id, view_status, type, notification_date                              |
| **Type**        | B-tree                                   |
| **Cardinality** | High                                   |
| **Clustering**  | No                                     |
| **Justification**| The 'notification' table is large and frequently queried by user_id, view_status, and type, with a sorting requirement on notification_date in descending order. To optimize performance for such queries, a B-tree index has been created on these columns, enabling fast lookups and sorting. Given the variety of search and sorting patterns, a B-tree index is appropriate for handling such operations efficiently. |

```sql
 CREATE INDEX idx_user_view_status_date ON notification (user_id, view_status, type, notification_date DESC); 
``` 

| **Index**       | IDX03                                  |
|-----------------|----------------------------------------|
| **Relation**    | auction                                  |
| **Attribute**   | end_date                               |
| **Type**        | B-Tree                                   |
| **Cardinality** | Medium                                   |
| **Clustering**  | Yes                                     |
| **Justification**| Since users typically view auctions that are about to end and frequently query them by their end date, creating a performance index is advantageous. Clustering is used because auctions may close before their scheduled end time, and the overhead is minimal, as auctions do not end with high frequency. |

```sql
CREATE INDEX idx_auction_end_date ON auction (end_date);
CLUSTER auction USING idx_auction_end_date;
```

#### 2.2 Full-text Search Indices
To efficiently handle user queries, full-text search indices are essential. Users often search for auctions by name, description, and category, as well as for other users by username and name. Implementing full-text search indices will optimize the performance of these types of queries.

| Index         | IDX04                                  |
|---------------|----------------------------------------|
| Relation      | user   |     
| Attribute     | name, username   |
| Type          | GIN              |
| Cardinality   | High |
| Clustering    | No                |
| Justification | Since users frequently search by name and username, a fts is ideal for improving query performance. The GIN  type is selected because it is highly effective for indexing user names which is usually static data.   |

```sql
ALTER TABLE users
ADD COLUMN ts_vectors TSVECTOR;

CREATE FUNCTION username_fts_search() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.ts_vectors = (
            setweight(to_tsvector('english', COALESCE(NEW.username, '')), 'A') ||
            setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'B')
        );
    END IF;

    IF TG_OP = 'UPDATE' THEN
        IF NEW.username <> OLD.username OR NEW.name <> OLD.name THEN
            NEW.ts_vectors = (
                setweight(to_tsvector('english', COALESCE(NEW.username, '')), 'A') ||
                setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'B')
            );
        END IF;
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER username_fts_search_trigger
BEFORE INSERT OR UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION username_fts_search();


CREATE INDEX idx_users_ts_vectors ON users USING GIN(ts_vectors);
```            

| Index         | IDX05                                  |
|---------------|----------------------------------------|
| Relation      | auction   |     
| Attribute     | title, description |
| Type          | GIN              |
| Cardinality   | Medium |
| Clustering    | No                |
| Justification | Since users often search auctions by title and description, a fts index is ideal for enhancing query performance. The GIN type is chosen because these attributes are not frequently updated, making it an efficient and stable indexing solution for handling large text searches.    |  


```sql
ALTER TABLE auction
ADD COLUMN ts_vectors TSVECTOR;

CREATE FUNCTION auction_fts_search() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.ts_vectors = (
            setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
            setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B')
        );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF NEW.title <> OLD.title OR NEW.description <> OLD.description THEN
            NEW.ts_vectors = (
                setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
                setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B')
            );
        END IF;
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER auction_fts_search_trigger
BEFORE INSERT OR UPDATE ON auction
FOR EACH ROW
EXECUTE FUNCTION auction_fts_search();

CREATE INDEX idx_auction_ts_vectors ON auction USING GIN(ts_vectors);

```                      

| Index         | IDX06                                  |
|---------------|----------------------------------------|
| Relation      | category   |     
| Attribute     | name |
| Type          | GIN              |
| Cardinality   | medium |
| Clustering    | No                |
| Justification | Since users often search auctions by category, a fts index is ideal for enhancing query performance. The GIN type is chosen because these attributes are not frequently updated, making it an efficient and stable indexing solution for handling large text searches.    |  

```sql
ALTER TABLE category
ADD COLUMN ts_vectors TSVECTOR;


CREATE FUNCTION category_fts_search() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.ts_vectors = setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'A');
    END IF;

    IF TG_OP = 'UPDATE' THEN
        IF NEW.name <> OLD.name THEN
            NEW.ts_vectors = setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'A');
        END IF;
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER category_fts_search_trigger
BEFORE INSERT OR UPDATE ON category
FOR EACH ROW
EXECUTE FUNCTION category_fts_search();


CREATE INDEX idx_category_ts_vectors ON category USING GIN(ts_vectors);
```

### 3. Triggers

riggers are crucial for enforcing complex data integrity rules, particularly the business rules outlined previously, which cannot be achieved through basic constraints alone. Each trigger is designed to activate under defined conditions, performing essential checks and executing custom code to ensure data accuracy and consistency. Moreover, triggers are instrumental in keeping full-text indexes current and dependable, enhancing the efficiency and reliability of the database.

| Trigger    | TRIGGER01   | 
|----------------|-----------------|
| Description | Ensures that the bid amount is always higher than the current bid for an auction.|

```sql
CREATE FUNCTION ensure_valid_bid() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.amount <= (SELECT current_bid FROM auction WHERE id = NEW.auction_id) THEN
        RAISE EXCEPTION 'Bid must be higher than the current bid';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER ensure_valid_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION ensure_valid_bid();

```

| Trigger    | TRIGGER02   | 
|----------------|-----------------|
| Description | Checks if a user has sufficient funds in their account before placing a bid.|

```sql
CREATE FUNCTION check_user_balance_before_bid() RETURNS TRIGGER AS $$
DECLARE
    user_balance DECIMAL(12, 2);
BEGIN
    SELECT credit_balance INTO user_balance
    FROM users
    WHERE id = NEW.user_id;

    IF user_balance < NEW.amount THEN
        RAISE EXCEPTION 'Insufficient balance: User does not have enough funds to place this bid';
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER check_user_balance_before_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION check_user_balance_before_bid();
```

|Trigger    | TRIGGER03   | 
|----------------|-----------------|
| Description | Prevents the top bidder from placing another bid on the same auction. |



```sql
CREATE FUNCTION prevent_top_bidder_from_bidding_again() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.user_id = (SELECT user_id FROM bid WHERE auction_id = NEW.auction_id ORDER BY amount DESC LIMIT 1) THEN
        RAISE EXCEPTION 'Top bidder cannot place another bid';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER prevent_top_bidder_from_bidding_again_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION prevent_top_bidder_from_bidding_again();
```

| Trigger   | TRIGGER04   | 
|----------------|-----------------|
| Description | Extends the auction's end date by 30 minutes if a bid is placed within 15 minutes of the current end time. This ensures that auctions remain open longer when active bids are placed near the end. |



```sql
REATE FUNCTION extend_auction_on_new_bid() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.bid_date > (SELECT end_date - INTERVAL '15 minutes' FROM auction WHERE id = NEW.auction_id) THEN
        UPDATE auction 
        SET end_date = end_date + INTERVAL '30 minutes' 
        WHERE id = NEW.auction_id;
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER extend_auction_on_new_bid_trigger
AFTER INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION extend_auction_on_new_bid();
```

| Trigger    | TRIGGER05   | 
|----------------|-----------------|
| Description | Prevents users who are banned from placing bids. |



```sql
CREATE FUNCTION prevent_banned_user_bid() RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT state FROM users WHERE id = NEW.user_id) = 'Banned' THEN
        RAISE EXCEPTION 'Banned users cannot place bids';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER prevent_banned_user_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION prevent_banned_user_bid();

```

| Trigger    | TRIGGER06   | 
|----------------|-----------------|
| Description | Ensures that auctions cannot be edited or canceled after a bid has been placed. |



```sql
CREATE FUNCTION prevent_auction_edit_after_bid() RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM bid WHERE auction_id = NEW.id) THEN
        RAISE EXCEPTION 'Auction cannot be edited or canceled after a bid has been placed';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER prevent_auction_edit_after_bid_trigger
BEFORE UPDATE ON auction
FOR EACH ROW
EXECUTE FUNCTION prevent_auction_edit_after_bid();
```

| Trigger    | TRIGGER07   | 
|----------------|-----------------|
| Description | Prevents auction owners from bidding on their own auctions.  |



```sql
CREATE FUNCTION prevent_owner_bid() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.user_id = (SELECT owner_id FROM auction WHERE id = NEW.auction_id) THEN
        RAISE EXCEPTION 'Auction owners cannot bid on their own auctions';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER prevent_owner_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION prevent_owner_bid();
```

| Trigger    | TRIGGER08   | 
|----------------|-----------------|
| Description | Prevents auction owners from following their own auctions. |



```sql
CREATE FUNCTION prevent_owner_follow() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.user_id = (SELECT owner_id FROM auction WHERE id = NEW.auction_id) THEN
        RAISE EXCEPTION 'Auction owners cannot follow their own auctions';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;



CREATE TRIGGER prevent_owner_follow_trigger
BEFORE INSERT ON follows_auction
FOR EACH ROW
EXECUTE FUNCTION prevent_owner_follow();
```

| Trigger   | TRIGGER09   | 
|----------------|-----------------|
| Description | Ensures that new bids are placed after the most recent bid timestamp for the auction. |



```sql
CREATE FUNCTION ensure_bid_after_curr_bid() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.bid_date <= (SELECT MAX(bid_date) FROM bid WHERE auction_id = NEW.auction_id) THEN
        RAISE EXCEPTION 'New bid must be after the current bid timestamp';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER ensure_bid_after_curr_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION ensure_bid_after_curr_bid();
```

| Trigger    | TRIGGER10   | 
|----------------|-----------------|
| Description | Prevents auction owners from reporting their own auctions.  |



```sql
CREATE FUNCTION prevent_owner_report() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.user_id = (SELECT owner_id FROM auction WHERE id = NEW.auction_id) THEN
        RAISE EXCEPTION 'Auction owners cannot report on their own auctions';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER prevent_owner_report_trigger
BEFORE INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION prevent_owner_report();
```

| Trigger    | TRIGGER11   | 
|----------------|-----------------|
| Description | Ensures that when an auction's end date has passed, the auction winner is recorded. The winner is determined by the highest bid amount, and the user's ID is inserted into the `auction_winner` table. |





```sql
CREATE FUNCTION ensure_auction_winner() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.end_date <= CURRENT_TIMESTAMP THEN
        INSERT INTO auction_winner (auction_id, user_id)
        SELECT NEW.id, user_id FROM bid
        WHERE auction_id = NEW.id
        ORDER BY amount DESC LIMIT 1;
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER ensure_auction_winner_trigger
AFTER UPDATE ON auction
FOR EACH ROW
EXECUTE FUNCTION ensure_auction_winner();
```

| Trigger    | TRIGGER12   | 
|----------------|-----------------|
| Description | Ensures that users are at least 18 years old when registering. |



```sql
CREATE FUNCTION ensure_age_for_registration() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.birth_date > CURRENT_DATE - INTERVAL '18 years' THEN
        RAISE EXCEPTION 'User must be at least 18 years old to register';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER ensure_age_for_registration_trigger
BEFORE INSERT ON users
FOR EACH ROW
EXECUTE FUNCTION ensure_age_for_registration();
```

| Trigger    | TRIGGER13   | 
|----------------|-----------------|
| Description | Sends notifications to auction owners whenever their auction's state changes (e.g., from active to closed). This keeps the auction owners informed about important updates related to their auctions. |



```sql
CREATE FUNCTION auction_notification() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'UPDATE' AND NEW.state IS DISTINCT FROM OLD.state THEN
        INSERT INTO notification (content, user_id, auction_id, type)
        VALUES (
            'The auction "' || NEW.title || '" has changed state to ' || NEW.state,
            NEW.owner_id,       
            NEW.id,
            'AuctionUpdate'
        );
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;
```

| Trigger    | TRIGGER14   | 
|----------------|-----------------|
| Description | Notifies the auction owner when their auction has been reported. A notification is created with details about the report, alerting the owner about potential issues with the auction. |



```sql
CREATE FUNCTION notify_auction_report() RETURNS TRIGGER AS $$
DECLARE
    auction_owner INT;
BEGIN
    SELECT owner_id INTO auction_owner
    FROM auction
    WHERE id = NEW.auction_id;

    INSERT INTO notification (content, notification_date, type, view_status, user_id, report_user_id, auction_id)
    VALUES (
        'Your auction has been reported: ' || NEW.description,
        CURRENT_TIMESTAMP,
        'AuctionUpdate',
        FALSE,
        auction_owner,         
        NEW.user_id,           
        NEW.auction_id         
    );

    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER auction_report_notification_trigger
AFTER INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION notify_auction_report();
```

| Trigger    | TRIGGER15   | 
|----------------|-----------------|
| Description | Notifies the auction owner whenever they receive a new rating from the winner of their auction. This helps the auction owner stay updated on their performance and ratings. |


```sql
CREATE FUNCTION notify_owner_on_rating() RETURNS TRIGGER AS $$
DECLARE
    auction_owner INT;
BEGIN
    SELECT owner_id INTO auction_owner
    FROM auction
    WHERE id = NEW.auction_id;

    INSERT INTO notification (content, notification_date, type, view_status, user_id, auction_id)
    VALUES (
        'You have received a new rating from the winner of your auction.',
        CURRENT_TIMESTAMP,
        'RatingUpdate',  
        FALSE,
        auction_owner,
        NEW.auction_id
    );

    RETURN NEW;
END
$$ LANGUAGE plpgsql;
CREATE TRIGGER notify_owner_on_rating_trigger
AFTER INSERT OR UPDATE OF rating ON auction_winner
FOR EACH ROW
WHEN (NEW.rating IS NOT NULL)  
EXECUTE FUNCTION notify_owner_on_rating();

```

| Trigger    | TRIGGER16   | 
|----------------|-----------------|
| Description | Updates the auction owner's average rating whenever a new rating is added or updated for an auction. The owner's rating is recalculated based on all the ratings they have received. |



```sql
CREATE FUNCTION update_owner_rating() RETURNS TRIGGER AS $$
DECLARE
    curr_owner_id INT;
    new_avg_rating FLOAT;
BEGIN

    SELECT owner_id INTO curr_owner_id
    FROM auction
    WHERE id = NEW.auction_id;


    SELECT ROUND(AVG(rating),1) INTO new_avg_rating
    FROM auction_winner
    WHERE auction_id IN (SELECT id FROM auction WHERE owner_id = curr_owner_id) 
          AND rating IS NOT NULL;


    UPDATE users
    SET rating = new_avg_rating
    WHERE id = curr_owner_id;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER update_owner_rating_trigger
AFTER INSERT OR UPDATE OF rating ON auction_winner
FOR EACH ROW
WHEN (NEW.rating IS NOT NULL) 
EXECUTE FUNCTION update_owner_rating();

```

| Trigger    | TRIGGER17   | 
|----------------|-----------------|
| Description | Prevents admin users from placing bids or creating auctions.  |



```sql
CREATE FUNCTION prevent_admin_actions() RETURNS TRIGGER AS $$
DECLARE
    user_is_admin BOOLEAN;
BEGIN
    SELECT is_admin INTO user_is_admin
    FROM users
    WHERE id = NEW.id;

    IF user_is_admin THEN
        IF TG_TABLE_NAME = 'bid' THEN
            RAISE EXCEPTION 'Admin users are not allowed to place bids';
        ELSIF TG_TABLE_NAME = 'auction' THEN
            RAISE EXCEPTION 'Admin users are not allowed to create auctions';
        END IF;
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER prevent_admin_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION prevent_admin_actions();

CREATE TRIGGER prevent_admin_auction_creation_trigger
BEFORE INSERT ON auction
FOR EACH ROW
EXECUTE FUNCTION prevent_admin_actions();

```

| Trigger    | TRIGGER18   | 
|----------------|-----------------|
| Description | Updates user balances at the end of an auction, transferring the winning bid amount from the winner to the auction owner. This ensures that the financial transactions are properly reflected in the users' accounts. |



```sql
CREATE FUNCTION update_balances_on_auction_end() RETURNS TRIGGER AS $$
DECLARE
    winner_balance DECIMAL(12, 2);
    owner_balance DECIMAL(12, 2);
    bid_amount DECIMAL(12, 2);
BEGIN
    IF NEW.state = 'Resumed' THEN
        SELECT amount INTO bid_amount
        FROM bid
        WHERE auction_id = NEW.id
        ORDER BY bid_date DESC
        LIMIT 1;

        SELECT credit_balance INTO winner_balance
        FROM users
        WHERE id = (SELECT user_id FROM bid WHERE auction_id = NEW.id ORDER BY bid_date DESC LIMIT 1);
        
        SELECT credit_balance INTO owner_balance
        FROM users
        WHERE id = NEW.owner_id;

        UPDATE users SET credit_balance = winner_balance - bid_amount
        WHERE id = (SELECT user_id FROM bid WHERE auction_id = NEW.id ORDER BY bid_date DESC LIMIT 1);

        UPDATE users SET credit_balance = owner_balance + bid_amount
        WHERE id = NEW.owner_id;


    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER auction_end_balance_update_trigger
AFTER UPDATE ON auction
FOR EACH ROW
WHEN (NEW.state = 'Resumed')
EXECUTE FUNCTION update_balances_on_auction_end();

```

| Trigger    | TRIGGER19   | 
|----------------|-----------------|
| Description | Anonymizes a user's data when their account is deleted. This includes changing their personal information and updating related data, such as the user's address, to "anonymous" values. This ensures privacy when users are deleted from the system. |


```sql
CREATE OR REPLACE FUNCTION anonymize_user_and_address() RETURNS TRIGGER AS
$$
BEGIN

  IF NEW.state = 'Deleted' THEN

    NEW.username := 'anonymous' || OLD.id;
    NEW.name := 'Anonymous';
    NEW.email := 'anonymous' || OLD.id || '@theauctionhub.com';
    NEW.password := 'anonymous';
    NEW.birth_date := '1900-01-01';
    NEW.credit_balance := 0.00;
    NEW.rating := NULL;
    
    UPDATE address 
    SET 
      street = 'Anonymous Street',
      city = 'Anytown',
      district = 'Any District',
      zip_code = '00000',
      country = 'Unknown'
    WHERE user_id = OLD.id;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER anonymize_user_and_address_trigger
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION anonymize_user_and_address();
```


### 4. Transactions

Transactions needed to assure the integrity of the data.

**NOTE:** Transaction code not in the init.sql file because it would give error messages when loading in pgadmin.

| SQL Reference | TRS01 | 
|---------------|------------------|
| Justification | When inserting a new user, their basic information and associated address must be added together. If any of these steps fail, the other steps should not proceed, ensuring consistency between users and their associated addresses. The isolation level is set to READ COMMITTED to avoid reading uncommitted data.|
| Isolation Level | READ COMMITTED |
                                |


``sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;


INSERT INTO users (email, username, name, password, birth_date, credit_balance, is_admin, state, rating) 
VALUES ('new.user@example.com', 'newuser', 'New User', 'hashedpassword', '2000-01-01', 100, FALSE, 'Active', 4);


INSERT INTO address (street, city, district, zip_code, country, user_id) 
VALUES ('100 New St', 'New City', 'New District', '12345', 'New Country', 21);

COMMIT;
``

| SQL Reference | TRS02 | 
|---------------|------------------|
| Justification |When placing a bid, both the bid record and the auction's current bid value must be updated. If either action fails, the other must be reverted to ensure the auction accurately reflects the highest bid. The isolation level is set to SERIALIZABLE to avoid conflicting bids during the process.|
| Isolation Level | SERIALIZABLE |

```sql

BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

INSERT INTO bid (amount, bid_time, user_id, auction_id) VALUES (:amount, NOW(), :bid_time, :auction_id);

UPDATE auction SET current_bid = :amount WHERE id = :auction_id;

COMMIT;
```

| SQL Reference | TRS03 | 
|---------------|------------------|
| Justification | When an auction ends, its state must be updated to "Resumed" and the winning bid amount should be credited to the auction owner's balance. Additionally, the auction needs to have a recorded winner. If any step fails, all steps must be rolled back to maintain a consistent state. The isolation level is SERIALIZABLE to ensure consistency in the auction process and users’ balances.|
| Isolation Level | SERIALIZABLE |

```sql


BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;


UPDATE auction SET state = 'Resumed' WHERE id = :id;


INSERT INTO auction_winner (user_id, auction_id, rating)
  VALUES(
    (SELECT user_id FROM Bid WHERE auction_id = :id ORDER BY amount DESC LIMIT 1),
    :id,
    NULL
  );

UPDATE users SET credit_balance= credit_balance + (SELECT price
FROM auction WHERE id= :id)
WHERE id = (SELECT owner_id FROM auction  WHERE id = :id);

END TRANSACTION;

```

| SQL Reference | TRS04 | 
|---------------|------------------|
| Justification | When placing a bid, the new bid must be higher than the current highest bid for the auction. This ensures auction integrity. Both the bid record and the auction’s current bid value must be updated atomically. The isolation level is SERIALIZABLE to avoid race conditions and conflicting bids during the process. If any step fails (e.g., the bid is not higher), the entire transaction is rolled back. |
| Isolation Level | SERIALIZABLE |

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

DO $$ 
BEGIN
    IF EXISTS (
        SELECT 1 
        FROM auction 
        WHERE id = :id 
        AND current_bid >= :current_bid
    ) THEN
        RAISE EXCEPTION 'Bid must be higher than the current highest bid';
    END IF;
END $$;

INSERT INTO bid (amount, bid_time, user_id, auction_id) VALUES (:amount, NOW(), :user_id, :auction_id);


UPDATE auction SET current_bid = :amount WHERE id = :auction_id;

COMMIT;
```

| SQL Reference | TRS05 | 
|---------------|------------------|
| Justification | When a user is deleted (their state is set to Deleted), personal information should be anonymized to comply with data privacy policies. This includes anonymizing sensitive fields in both the users and address tables. If any part of this process fails, all changes must be rolled back. The isolation level is SERIALIZABLE to ensure consistency and prevent concurrent updates. |
| Isolation Level | SERIALIZABLE |

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

UPDATE users 
SET state = 'Deleted' 
WHERE id = :id;

UPDATE users
SET 
    username := 'anonymous' || OLD.id;
    name := 'Anonymous';
    email := 'anonymous' || OLD.id || '@theauctionhub.com';
    password := 'anonymous';
    birth_date := '1900-01-01';
    credit_balance := 0.00;
    rating := NULL;
WHERE id = :id;

UPDATE address
SET 
      street = 'Anonymous Street',
      city = 'Anytown',
      district = 'Any District',
      zip_code = '00000',
      country = 'Unknown'
WHERE user_id = :user_id;

COMMIT;

```

---

## Annex A. SQL Code

[Here](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24136/-/blob/main/database/init.sql#L1-809) you can see the SQL schema file in the repository.            

### A.1 Database Schema

```sql
DROP SCHEMA IF EXISTS lbaw24136 CASCADE;
CREATE SCHEMA IF NOT EXISTS lbaw24136;
SET search_path TO lbaw24136;

-- Drop Types if they exist
DROP TYPE IF EXISTS auction_state CASCADE;
DROP TYPE IF EXISTS user_state CASCADE;
DROP TYPE IF EXISTS notification_type CASCADE;
DROP TYPE IF EXISTS money_state CASCADE;
DROP TYPE IF EXISTS money_type CASCADE;
DROP TYPE IF EXISTS report_state CASCADE;

-- Drop Tables if they exist
DROP TABLE IF EXISTS report CASCADE;
DROP TABLE IF EXISTS user_image CASCADE;
DROP TABLE IF EXISTS auction_image CASCADE;
DROP TABLE IF EXISTS money_manager CASCADE;
DROP TABLE IF EXISTS notification CASCADE;
DROP TABLE IF EXISTS auction_winner CASCADE;
DROP TABLE IF EXISTS bid CASCADE;
DROP TABLE IF EXISTS auction_category CASCADE;
DROP TABLE IF EXISTS category CASCADE;
DROP TABLE IF EXISTS auction CASCADE;
DROP TABLE IF EXISTS address CASCADE;
DROP TABLE IF EXISTS users CASCADE;

-- Drop Indexes if they exist

DROP INDEX IF EXISTS  idx_auction_end_date;
DROP INDEX IF EXISTS  idx_auction_state;
DROP INDEX IF EXISTS  idx_auction_ts_vectors;
DROP INDEX IF EXISTS  idx_category_ts_vectors;
DROP INDEX IF EXISTS  idx_search_username;
DROP INDEX IF EXISTS  idx_user_view_status_date;
DROP INDEX IF EXISTS  idx_users_ts_vectors;

-- Drop Functions if they exist

DROP FUNCTION IF EXISTS category_fts_search;
DROP FUNCTION IF EXISTS username_fts_search;
DROP FUNCTION IF EXISTS auction_fts_search;
DROP FUNCTION IF EXISTS ensure_valid_bid;
DROP FUNCTION IF EXISTS check_user_balance_before_bid_trigger;
DROP FUNCTION IF EXISTS prevent_top_bidder_from_bidding_again;
DROP FUNCTION IF EXISTS extend_auction_on_new_bid;
DROP FUNCTION IF EXISTS prevent_banned_user_bid;
DROP FUNCTION IF EXISTS prevent_auction_edit_after_bid;
DROP FUNCTION IF EXISTS prevent_owner_follow;
DROP FUNCTION IF EXISTS ensure_bid_after_curr_bid;
DROP FUNCTION IF EXISTS prevent_owner_report;
DROP FUNCTION IF EXISTS ensure_auction_winner;
DROP FUNCTION IF EXISTS ensure_age_for_registration;
DROP FUNCTION IF EXISTS auction_notification;
DROP FUNCTION IF EXISTS notify_auction_report;
DROP FUNCTION IF EXISTS notify_owner_on_rating;
DROP FUNCTION IF EXISTS update_owner_rating;
DROP FUNCTION IF EXISTS prevent_admin_actions;
DROP FUNCTION IF EXISTS update_balances_on_auction_end;
DROP FUNCTION IF EXISTS anonymize_user_and_address;


-- Drop Triggers if they exist

DROP TRIGGER IF EXISTS username_fts_search_trigger ON users;
DROP TRIGGER IF EXISTS auction_fts_search_trigger ON auction;
DROP TRIGGER IF EXISTS category_fts_search_trigger ON category;
DROP TRIGGER IF EXISTS ensure_valid_bid_trigger ON bid;
DROP TRIGGER IF EXISTS check_user_balance_before_bid_trigger ON bid;
DROP TRIGGER IF EXISTS prevent_top_bidder_from_bidding_again_trigger ON bid;
DROP TRIGGER IF EXISTS extend_auction_on_new_bid_trigger ON auction;
DROP TRIGGER IF EXISTS prevent_banned_user_bid_trigger ON bid;
DROP TRIGGER IF EXISTS prevent_auction_edit_after_bid_trigger ON auction;
DROP TRIGGER IF EXISTS prevent_owner_bid_trigger ON bid;
DROP TRIGGER IF EXISTS prevent_owner_follow_trigger ON follow;
DROP TRIGGER IF EXISTS ensure_bid_after_curr_bid_trigger ON bid;
DROP TRIGGER IF EXISTS prevent_owner_report_trigger ON report;
DROP TRIGGER IF EXISTS ensure_auction_winner_trigger ON auction;
DROP TRIGGER IF EXISTS ensure_age_for_registration_trigger ON users;
DROP TRIGGER IF EXISTS auction_notification_trigger ON auction;
DROP TRIGGER IF EXISTS auction_report_notification_trigger ON auction;
DROP TRIGGER IF EXISTS notify_owner_on_rating_trigger ON rating;
DROP TRIGGER IF EXISTS update_owner_rating_trigger ON auction;
DROP TRIGGER IF EXISTS prevent_admin_bid_trigger ON bid;
DROP TRIGGER IF EXISTS prevent_admin_auction_creation_trigger ON auction;
DROP TRIGGER IF EXISTS auction_end_balance_update_trigger ON auction;
DROP TRIGGER IF EXISTS anonymize_user_and_address_trigger ON users;




/***************** TYPES ******************** */


-- AuctionState Enum
CREATE TYPE auction_state AS ENUM ('Ongoing', 'Resumed', 'Canceled');

-- UserState Enum
CREATE TYPE user_state AS ENUM ('Active', 'Deleted', 'Banned');

-- NotificationType Enum
CREATE TYPE notification_type AS ENUM ('BidUpdate', 'AuctionUpdate', 'UserUpdate', 'RatingUpdate');

-- MoneyState Enum
CREATE TYPE money_state AS ENUM ('Pending', 'Approved', 'Denied');

-- MoneyType Enum
CREATE TYPE money_type AS ENUM ('Deposit', 'Withdraw', 'Transaction');

-- ReportState Enum
CREATE TYPE report_state AS ENUM ('Pending', 'Reviewed', 'Dismissed');


/***************** TABLES ******************** */


-- Users Table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    password VARCHAR(255) NOT NULL,
    birth_date DATE NOT NULL CHECK (birth_date < CURRENT_DATE - INTERVAL '18 years'),
    credit_balance DECIMAL(12, 2) DEFAULT 0.00 NOT NULL,
    is_admin BOOLEAN DEFAULT FALSE,
    state user_state NOT NULL DEFAULT 'Active',
    rating FLOAT CHECK (rating >= 1 AND rating <= 5) DEFAULT NULL
);

-- Address Table
CREATE TABLE address (
    id SERIAL PRIMARY KEY,
    street VARCHAR(255) NOT NULL,
    city VARCHAR(255) NOT NULL,
    district VARCHAR(255) NOT NULL,
    zip_code VARCHAR(20) NOT NULL,
    country VARCHAR(255) NOT NULL,
    user_id INT UNIQUE REFERENCES users(id) ON DELETE CASCADE
);

-- Categories Table
CREATE TABLE category (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) UNIQUE NOT NULL
);


-- Auctions Table
CREATE TABLE auction (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT DEFAULT NULL,
    start_price FLOAT CHECK (start_price >= 1000) NOT NULL,
    current_bid FLOAT DEFAULT NULL,
    start_date TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    end_date TIMESTAMP DEFAULT NULL CHECK (end_date IS NULL OR end_date > start_date),
    state auction_state NOT NULL DEFAULT 'Ongoing',
    owner_id INT REFERENCES users(id) ON DELETE CASCADE,
    category_id INT REFERENCES category(id) ON DELETE SET NULL, 
    UNIQUE (title, owner_id)
);

-- User Images Table
CREATE TABLE user_image (
    id SERIAL PRIMARY KEY,
    path VARCHAR(255) DEFAULT '/images/default_profile_pic.jpg',
    user_id INT UNIQUE REFERENCES users(id) ON DELETE CASCADE,  
    UNIQUE (path)  
);


-- Auction Images Table
CREATE TABLE auction_image (
    id SERIAL PRIMARY KEY,
    path VARCHAR(255) NOT NULL,
    auction_id INT REFERENCES auction(id) ON DELETE CASCADE,
    UNIQUE (path, auction_id)
);


CREATE TABLE follows_auction (
    user_id INT REFERENCES users(id) ON DELETE CASCADE,     
    auction_id INT REFERENCES auction(id) ON DELETE CASCADE, 
    PRIMARY KEY (user_id, auction_id)                         
);



-- Bids Table
CREATE TABLE bid (
    id SERIAL PRIMARY KEY,
    auction_id INT REFERENCES auction(id) ON DELETE CASCADE,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    amount FLOAT CHECK (amount > 1000) NOT NULL,
    bid_date TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Reports Table
CREATE TABLE report (
    user_id INT REFERENCES users(id) ON UPDATE CASCADE NOT NULL,
    auction_id INT REFERENCES auction(id) ON UPDATE CASCADE NOT NULL,
    description TEXT NOT NULL,
    view_status BOOLEAN DEFAULT FALSE NOT NULL,
    state report_state NOT NULL DEFAULT 'Pending',
    PRIMARY KEY (user_id, auction_id)
);



-- AuctionWinner Table
CREATE TABLE auction_winner (
    auction_id INT REFERENCES auction(id) ON UPDATE CASCADE NOT NULL,
    user_id INT REFERENCES users(id) ON UPDATE CASCADE NOT NULL,
    rating INT CHECK (rating BETWEEN 1 AND 5 OR NULL) DEFAULT NULL,
    PRIMARY KEY (auction_id, user_id)
);

-- Notifications Table
CREATE TABLE notification (
    id SERIAL PRIMARY KEY,
    content TEXT DEFAULT NULL,
    notification_date TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    type notification_type NOT NULL,
    view_status BOOLEAN DEFAULT FALSE NOT NULL,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    bid_id INT REFERENCES bid(id) ON DELETE CASCADE,
    report_user_id INT,
    auction_id INT,
    CONSTRAINT fk_report FOREIGN KEY (report_user_id, auction_id) REFERENCES report(user_id, auction_id) ON DELETE CASCADE,
    CONSTRAINT only_one_reference CHECK (
        ((bid_id IS NOT NULL)::int + 
         (report_user_id IS NOT NULL AND auction_id IS NOT NULL)::int + 
         (auction_id IS NOT NULL AND bid_id IS NULL AND report_user_id IS NULL)::int) = 1
    )
);

-- MoneyManager Table
CREATE TABLE money_manager (
    id SERIAL PRIMARY KEY,
    amount FLOAT CHECK (amount > 0) NOT NULL,
    operation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    state money_state NOT NULL DEFAULT 'Pending',
    type money_type NOT NULL,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    recipient_user_id INT REFERENCES users(id) ON DELETE SET NULL,
    CONSTRAINT valid_type_and_recipient CHECK (
        (type IN ('Deposit', 'Withdraw') AND  recipient_user_id IS NULL) OR 
        (type = 'Transaction' AND  recipient_user_id IS NOT NULL)
    )
);


/***************** INDEXES ******************** */

/* IDX01 */
CREATE INDEX idx_search_username on users USING HASH (username);

/* IDX02 */
CREATE INDEX idx_user_view_status_date ON notification (user_id, view_status, type, notification_date DESC); -- BTREE


/* IDX03 */
CREATE INDEX idx_auction_end_date ON auction (end_date);
CLUSTER auction USING idx_auction_end_date;


/* IDX04 - FTS - User fulltext search */

ALTER TABLE users
ADD COLUMN ts_vectors TSVECTOR;

CREATE FUNCTION username_fts_search() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.ts_vectors = (
            setweight(to_tsvector('english', COALESCE(NEW.username, '')), 'A') ||
            setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'B')
        );
    END IF;

    IF TG_OP = 'UPDATE' THEN
        IF NEW.username <> OLD.username OR NEW.name <> OLD.name THEN
            NEW.ts_vectors = (
                setweight(to_tsvector('english', COALESCE(NEW.username, '')), 'A') ||
                setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'B')
            );
        END IF;
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER username_fts_search_trigger
BEFORE INSERT OR UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION username_fts_search();


CREATE INDEX idx_users_ts_vectors ON users USING GIN(ts_vectors);


/* IDX05 - FTS - Auction fulltext search */

ALTER TABLE auction
ADD COLUMN ts_vectors TSVECTOR;

CREATE FUNCTION auction_fts_search() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.ts_vectors = (
            setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
            setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B')
        );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF NEW.title <> OLD.title OR NEW.description <> OLD.description THEN
            NEW.ts_vectors = (
                setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
                setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B')
            );
        END IF;
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER auction_fts_search_trigger
BEFORE INSERT OR UPDATE ON auction
FOR EACH ROW
EXECUTE FUNCTION auction_fts_search();

CREATE INDEX idx_auction_ts_vectors ON auction USING GIN(ts_vectors);


/* IDX06 - FTS  - Category fulltext search */
ALTER TABLE category
ADD COLUMN ts_vectors TSVECTOR;


CREATE FUNCTION category_fts_search() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.ts_vectors = setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'A');
    END IF;

    IF TG_OP = 'UPDATE' THEN
        IF NEW.name <> OLD.name THEN
            NEW.ts_vectors = setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'A');
        END IF;
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER category_fts_search_trigger
BEFORE INSERT OR UPDATE ON category
FOR EACH ROW
EXECUTE FUNCTION category_fts_search();


CREATE INDEX idx_category_ts_vectors ON category USING GIN(ts_vectors);



/***************** TRIGGERS ******************** */


-- TRIGGER01
CREATE FUNCTION ensure_valid_bid() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.amount <= (SELECT current_bid FROM auction WHERE id = NEW.auction_id) THEN
        RAISE EXCEPTION 'Bid must be higher than the current bid';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER ensure_valid_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION ensure_valid_bid();


-- TRIGGER02
CREATE FUNCTION check_user_balance_before_bid() RETURNS TRIGGER AS $$
DECLARE
    user_balance DECIMAL(12, 2);
BEGIN
    SELECT credit_balance INTO user_balance
    FROM users
    WHERE id = NEW.user_id;

    IF user_balance < NEW.amount THEN
        RAISE EXCEPTION 'Insufficient balance: User does not have enough funds to place this bid';
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER check_user_balance_before_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION check_user_balance_before_bid();


-- TRIGGER03
CREATE FUNCTION prevent_top_bidder_from_bidding_again() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.user_id = (SELECT user_id FROM bid WHERE auction_id = NEW.auction_id ORDER BY amount DESC LIMIT 1) THEN
        RAISE EXCEPTION 'Top bidder cannot place another bid';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER prevent_top_bidder_from_bidding_again_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION prevent_top_bidder_from_bidding_again();


-- TRIGGER04
CREATE FUNCTION extend_auction_on_new_bid() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.bid_date > (SELECT end_date - INTERVAL '15 minutes' FROM auction WHERE id = NEW.auction_id) THEN
        UPDATE auction 
        SET end_date = end_date + INTERVAL '30 minutes' 
        WHERE id = NEW.auction_id;
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER extend_auction_on_new_bid_trigger
AFTER INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION extend_auction_on_new_bid();


-- TRIGGER05
CREATE FUNCTION prevent_banned_user_bid() RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT state FROM users WHERE id = NEW.user_id) = 'Banned' THEN
        RAISE EXCEPTION 'Banned users cannot place bids';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER prevent_banned_user_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION prevent_banned_user_bid();


-- TRIGGER06
CREATE FUNCTION prevent_auction_edit_after_bid() RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM bid WHERE auction_id = NEW.id) THEN
        RAISE EXCEPTION 'Auction cannot be edited or canceled after a bid has been placed';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER prevent_auction_edit_after_bid_trigger
BEFORE UPDATE ON auction
FOR EACH ROW
EXECUTE FUNCTION prevent_auction_edit_after_bid();


-- TRIGGER07
CREATE FUNCTION prevent_owner_bid() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.user_id = (SELECT owner_id FROM auction WHERE id = NEW.auction_id) THEN
        RAISE EXCEPTION 'Auction owners cannot bid on their own auctions';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER prevent_owner_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION prevent_owner_bid();

-- TRIGGER08
CREATE FUNCTION prevent_owner_follow() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.user_id = (SELECT owner_id FROM auction WHERE id = NEW.auction_id) THEN
        RAISE EXCEPTION 'Auction owners cannot follow their own auctions';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;



CREATE TRIGGER prevent_owner_follow_trigger
BEFORE INSERT ON follows_auction
FOR EACH ROW
EXECUTE FUNCTION prevent_owner_follow();

-- TRIGGER09
CREATE FUNCTION ensure_bid_after_curr_bid() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.bid_date <= (SELECT MAX(bid_date) FROM bid WHERE auction_id = NEW.auction_id) THEN
        RAISE EXCEPTION 'New bid must be after the current bid timestamp';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER ensure_bid_after_curr_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION ensure_bid_after_curr_bid();


-- TRIGGER10
CREATE FUNCTION prevent_owner_report() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.user_id = (SELECT owner_id FROM auction WHERE id = NEW.auction_id) THEN
        RAISE EXCEPTION 'Auction owners cannot report on their own auctions';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER prevent_owner_report_trigger
BEFORE INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION prevent_owner_report();


-- TRIGGER11
CREATE FUNCTION ensure_auction_winner() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.end_date <= CURRENT_TIMESTAMP THEN
        INSERT INTO auction_winner (auction_id, user_id)
        SELECT NEW.id, user_id FROM bid
        WHERE auction_id = NEW.id
        ORDER BY amount DESC LIMIT 1;
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER ensure_auction_winner_trigger
AFTER UPDATE ON auction
FOR EACH ROW
EXECUTE FUNCTION ensure_auction_winner();


-- TRIGGER12
CREATE FUNCTION ensure_age_for_registration() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.birth_date > CURRENT_DATE - INTERVAL '18 years' THEN
        RAISE EXCEPTION 'User must be at least 18 years old to register';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER ensure_age_for_registration_trigger
BEFORE INSERT ON users
FOR EACH ROW
EXECUTE FUNCTION ensure_age_for_registration();


-- TRIGGER13
CREATE FUNCTION auction_notification() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'UPDATE' AND NEW.state IS DISTINCT FROM OLD.state THEN
        INSERT INTO notification (content, user_id, auction_id, type)
        VALUES (
            'The auction "' || NEW.title || '" has changed state to ' || NEW.state,
            NEW.owner_id,       
            NEW.id,
            'AuctionUpdate'
        );
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER auction_notification_trigger
AFTER INSERT OR UPDATE ON auction
FOR EACH ROW
EXECUTE FUNCTION auction_notification();


-- TRIGGER14
CREATE FUNCTION notify_auction_report() RETURNS TRIGGER AS $$
DECLARE
    auction_owner INT;
BEGIN
    SELECT owner_id INTO auction_owner
    FROM auction
    WHERE id = NEW.auction_id;

    INSERT INTO notification (content, notification_date, type, view_status, user_id, report_user_id, auction_id)
    VALUES (
        'Your auction has been reported: ' || NEW.description,
        CURRENT_TIMESTAMP,
        'AuctionUpdate',
        FALSE,
        auction_owner,         
        NEW.user_id,           
        NEW.auction_id         
    );

    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER auction_report_notification_trigger
AFTER INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION notify_auction_report();


-- TRIGGER15
CREATE FUNCTION notify_owner_on_rating() RETURNS TRIGGER AS $$
DECLARE
    auction_owner INT;
BEGIN
    SELECT owner_id INTO auction_owner
    FROM auction
    WHERE id = NEW.auction_id;

    INSERT INTO notification (content, notification_date, type, view_status, user_id, auction_id)
    VALUES (
        'You have received a new rating from the winner of your auction.',
        CURRENT_TIMESTAMP,
        'RatingUpdate',  
        FALSE,
        auction_owner,
        NEW.auction_id
    );

    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER notify_owner_on_rating_trigger
AFTER INSERT OR UPDATE OF rating ON auction_winner
FOR EACH ROW
WHEN (NEW.rating IS NOT NULL)  
EXECUTE FUNCTION notify_owner_on_rating();



-- TRIGGER16
CREATE FUNCTION update_owner_rating() RETURNS TRIGGER AS $$
DECLARE
    curr_owner_id INT;
    new_avg_rating FLOAT;
BEGIN

    SELECT owner_id INTO curr_owner_id
    FROM auction
    WHERE id = NEW.auction_id;


    SELECT ROUND(AVG(rating),1) INTO new_avg_rating
    FROM auction_winner
    WHERE auction_id IN (SELECT id FROM auction WHERE owner_id = curr_owner_id) 
          AND rating IS NOT NULL;


    UPDATE users
    SET rating = new_avg_rating
    WHERE id = curr_owner_id;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER update_owner_rating_trigger
AFTER INSERT OR UPDATE OF rating ON auction_winner
FOR EACH ROW
WHEN (NEW.rating IS NOT NULL) 
EXECUTE FUNCTION update_owner_rating();

-- TRIGGER17

CREATE FUNCTION prevent_admin_actions() RETURNS TRIGGER AS $$
DECLARE
    user_is_admin BOOLEAN;
BEGIN
    SELECT is_admin INTO user_is_admin
    FROM users
    WHERE id = NEW.id;

    IF user_is_admin THEN
        IF TG_TABLE_NAME = 'bid' THEN
            RAISE EXCEPTION 'Admin users are not allowed to place bids';
        ELSIF TG_TABLE_NAME = 'auction' THEN
            RAISE EXCEPTION 'Admin users are not allowed to create auctions';
        END IF;
    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER prevent_admin_bid_trigger
BEFORE INSERT ON bid
FOR EACH ROW
EXECUTE FUNCTION prevent_admin_actions();

CREATE TRIGGER prevent_admin_auction_creation_trigger
BEFORE INSERT ON auction
FOR EACH ROW
EXECUTE FUNCTION prevent_admin_actions();


-- TRIGGER18
CREATE FUNCTION update_balances_on_auction_end() RETURNS TRIGGER AS $$
DECLARE
    winner_balance DECIMAL(12, 2);
    owner_balance DECIMAL(12, 2);
    bid_amount DECIMAL(12, 2);
BEGIN
    IF NEW.state = 'Resumed' THEN
        SELECT amount INTO bid_amount
        FROM bid
        WHERE auction_id = NEW.id
        ORDER BY bid_date DESC
        LIMIT 1;

        SELECT credit_balance INTO winner_balance
        FROM users
        WHERE id = (SELECT user_id FROM bid WHERE auction_id = NEW.id ORDER BY bid_date DESC LIMIT 1);
        
        SELECT credit_balance INTO owner_balance
        FROM users
        WHERE id = NEW.owner_id;

        UPDATE users SET credit_balance = winner_balance - bid_amount
        WHERE id = (SELECT user_id FROM bid WHERE auction_id = NEW.id ORDER BY bid_date DESC LIMIT 1);

        UPDATE users SET credit_balance = owner_balance + bid_amount
        WHERE id = NEW.owner_id;


    END IF;

    RETURN NEW;
END
$$ LANGUAGE plpgsql;


CREATE TRIGGER auction_end_balance_update_trigger
AFTER UPDATE ON auction
FOR EACH ROW
WHEN (NEW.state = 'Resumed')
EXECUTE FUNCTION update_balances_on_auction_end();



-- TRIGGER19
CREATE OR REPLACE FUNCTION anonymize_user_and_address() RETURNS TRIGGER AS
$$
BEGIN

  IF NEW.state = 'Deleted' THEN

    NEW.username := 'anonymous' || OLD.id;
    NEW.name := 'Anonymous';
    NEW.email := 'anonymous' || OLD.id || '@theauctionhub.com';
    NEW.password := 'anonymous';
    NEW.birth_date := '1900-01-01';
    NEW.credit_balance := 0.00;
    NEW.rating := NULL;
    
    UPDATE address 
    SET 
      street = 'Anonymous Street',
      city = 'Anytown',
      district = 'Any District',
      zip_code = '00000',
      country = 'Unknown'
    WHERE user_id = OLD.id;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;


CREATE TRIGGER anonymize_user_and_address_trigger
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION anonymize_user_and_address();



```

### A.2 Database Population

[Here](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24136/-/blob/main/database/populate.sql#L1-205) you can see the SQL populate file in the repository. 

```sql
-- Populate users
INSERT INTO users (email, username, name, password, birth_date, credit_balance, is_admin, state, rating) VALUES
('john.doe@example.com', 'johndoe', 'John Doe', 'hashedpassword123', '1990-01-01', 50000, FALSE, 'Active', 4),
('jane.smith@example.com', 'janesmith', 'Jane Smith', 'hashedpassword123', '1985-05-15', 50000, FALSE, 'Active', 5),
('deleted.user@example.com', 'deleteduser', 'Deleted User', 'hashedpassword123', '1975-08-22', 50000, FALSE, 'Deleted', 1),
('alice.johnson@example.com', 'alicej', 'Alice Johnson', 'hashedpassword123', '1992-03-20', 75500, FALSE, 'Active', 3),
('bob.wilson@example.com', 'bobw', 'Bob Wilson', 'hashedpassword123', '1988-11-12', 50000, FALSE, 'Active', 4),
('carol.taylor@example.com', 'carolt', 'Carol Taylor', 'hashedpassword123', '1995-07-30', 50000, FALSE, 'Active', 2),
('david.brown@example.com', 'davidb', 'David Brown', 'hashedpassword123', '1982-09-05', 50000, FALSE, 'Active', 5),
('emma.davis@example.com', 'emmad', 'Emma Davis', 'hashedpassword123', '1993-12-18', 50000, FALSE, 'Active', 4), ...

-- Short SQL sample code to populate the database 


```

---

## Revision History

Changes made to the first submission:


***

GROUP1306, 7/11/2024

* Afonso Pereira up202107138@up.pt 
* Miguel Cabral up2022004996@up.pt 
* Tiago Carvalho up202103339@up.pt (editor)
* Vitor Pereira up202207715@up.pt 