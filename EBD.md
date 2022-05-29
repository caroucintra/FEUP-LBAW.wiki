# EBD: Database Specification Component
This document corresponds to a specification of the elements in a database that stores all the information of an online auction service. The modularization was conceptualized to make every information independent from the rest of the database components.

## A4: Conceptual Data Model
This conceptual data model illustrates well our perspective of how the data will be stored so that the website works correctly.

### 1. Class diagram

A UML diagram was created to better visualize the precise encapsulation of data on our database. In this diagram it is possible to see organizational entities, their relationships, attributes and their domains, and the multiplicity of relationships for the The Absolute Artion.

![image](https://user-images.githubusercontent.com/79325275/170876223-16daab79-0093-44f7-a0fb-8bde0dec82c5.png)
*Figure 1 - UML Class Diagram*

Notes:
- Specification of relations between classes:
    1. Transactions will be between a user and the platform, whenever they need to cash in and out the website. Every transaction will need an admin's approval.
    2. A user can follow any other user and review the ones they won an auction from.
    3. A comment is made by a user on an auction.
    4. An auction is associated to one or more categories.
    5. Auctions have multiple followers and only one owner.
    6. Bids are made on a specific auction, by one user.
    7. Users are notified by different events: a new follower, a new auction created by someone they follow and a new comment, bid or action (approaching deadline, end of the auction) on an auction they follow.
- When an auction ends, the platform has access to its greatest bid (that is updated when a new bid is made), and through that, the bidder. That way, the necessary transactions between seller and buyer are safely performed.
- Users that will be notified on each event:
    1. New Bid: All auction's followers
    2. Auction Action: All auction's followers
    3. New Auction: All user's (auction owner) followers
    4. New Comment: All auction's followers
  
### 2. Additional Business Rules

- BR1: Authenticated User cannot bid on their own auction.
- BR2: The action of bidding is only done when the user has credit on their account and when the bid is validated, that money is secured so that that bidder can't spend it in other auctions. After a new bid on that specific auction, the money becomes free to spend. 
- BR3: The transactions between the site and the user are done through bank transfer and are only validated after an Admin has verify it. Those transfers are mainly: from the user's bank account to their own Absolute Artion credit and cashing out the credit they have accumulated.
- BR4: A user can become an auction follower if they have made an action on that auction (bidding or commenting) or manually.
- BR5: Auctions can be canceled by users (auction owner or admin) through specific conditions, but never deleted from the database.
- BR6: Only users who have won an auction can rate the auction's owner.
- BR7: Users cannot follow or rate themselves.
- BR8: Bids need to have a value greater than the greatest bid made for that auction or the initial price if it's the first bid.

## A5: Relational Schema, validation and schema refinement
Proceeding the conceptual data model presented previously, this is implementation of the relational schema.

### 1. Relational Schema
| Relation Reference | Relation Compact Notation                                                                                                                           |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| R01                |  Authenticated_User(<u>id</u>, email U NN, username U NN, password NN, Name NN, date_of_birth NN Today - date_of_birth >17 years, address, admin_permission DF False, credit DF 0.00) |
| R02                |  Auction(<u>id</u>, initial_price NN, name NN , deadline NN, item_description NN, owner -> Authenticated_user NN)   |
| R03                |  Item_Image(<u>address</u> NN, id_auction -> Auction) |
| R04                |  Bid(<u>id</u>, id_Auction -> Auction, value NN CK value > greatest_bid, id_user -> Authenticated_User NN)   |
| R05                |  Category(<u>id</u>, type IN category_name NN DF "Other") |
| R06                |  User_Comment(<u>id</u>, text NN, date DF Today, id_user -> Authenticated_User, id_Auction -> Auction NN)  |
| R07                |  Money_Transaction(<u>id</u>, value NN CK value > 0, type IN transaction_type NN, id_user -> Authenticated_User, admin_id -> Authenticated_User NN CK admin_permission = True, id_Auction -> Auction NN)   |
| R08                |  Notification(<u>id</u>, type IN notification_type NN, text NN, id_user -> Authenticated_User, comment_id -> User_Comment, bid_id -> Bid, follower_id -> Authenticated_User, auction_id -> Auction)   |
| R09                |  Review(<u>id</u>, id_reviewed -> Authenticated_User, id_reviewer -> Authenticated_User, review_text DF "", rating >= 0 && <=5 DF 0)  |
| R10                |  User_Follow(<u>follower_id</u> -> Authenticated_User NN, <u>followed_id</u> -> Authenticated_User NN)   |
| R11                |  Auction_Follow(<u>follower_id</u> -> Authenticated_User NN, <u>auction_id</u> -> Auction NN)   |
| R12                |  Greatest_Bid(<u>bid_id</u> -> Bid NN, <u>auction_id</u> -> Auction NN)  |


Legend:
U = UNIQUE
NN = NOT NULL
DF = DEFAULT
CK = CHECK.

### 2. Domains
The specification of the additional domain.

| Domain Name |	Domain Specification      |
|-------------|---------------------------|
| Today	      | DATE DEFAULT CURRENT_DATE |
| notification_type	      | ENUM ('New Follower', 'Auction Action', 'New Auction', 'New Bid', 'New Comment') |
| transaction_type	      | ENUM ('Sell', 'Buy', 'Deposit', 'Debit') |
| category_name	      | ENUM ('Clothing', 'Painting', 'Jewelry', 'Sculpture', 'Furniture', 'Accessories', 'Other') |

### 3. Schema validation

| **TABLE R01**                | Authenticated_User                                                                          |
|------------------------------|---------------------------------------------------------------------------------------------|
| **Keys:**                    | {id}, {email}                                                                               |
| **Functional Dependencies:** |                                                                                             |
| FD0101                       | {id} -> {email, username, password, Name, date_of_birth, address, admin_permission, credit} |
| FD0102                       | {email} -> {id, username, password, Name, date_of_birth, address, admin_permission, credit} |
| **Normal Form**              | BCNF                                                                                        |

| **TABLE R02**                | Auction                                                                                     |
|------------------------------|---------------------------------------------------------------------------------------------|
| **Keys:**                    | {id}                                                                |
| **Functional Dependencies:** |                                                                                             |
| FD0201                       | {id} -> {initial_price, auction_name, deadline, item_description, auction_owner} |

| **Normal Form**              | BCNF                                                                                        |

| **TABLE R03**                | Image            |
|------------------------------|------------------|
| **Keys:**                    | {id, id_auction} |
| **Functional Dependencies:** |                  |
| FD0301                       | {id} -> {image}  |
| **Normal Form**              | BCNF             |


| **TABLE R04**                | Bid                       |
|------------------------------|---------------------------|
| **Keys:**                    | {id, id_Auction, id_user} |
| **Functional Dependencies:** |                           |
| FD0401                       | none                      |
| **Normal Form**              | BCNF                      |

| **TABLE R05**                | Category       |
|------------------------------|----------------|
| **Keys:**                    | {id}           |
| **Functional Dependencies:** |                |
| FD0501                       | {id} -> {type} |
| **Normal Form**              | BCNF           |

| **TABLE R06**                | Comment                   |
|------------------------------|---------------------------|
| **Keys:**                    | {id, id_user, id_Auction} |
| **Functional Dependencies:** |                           |
| FD0601                       | {id} -> {text, date}      |
| **Normal Form**              | BCNF                      |

| **TABLE R07**                | Transaction                   |
|------------------------------|-------------------------------|
| **Keys:**                    | {id, id_user, id_Auction}     |
| **Functional Dependencies:** |                               |
| FD0701                       | {id} -> {value, method, type} |
| **Normal Form**              | BCNF                          |

| **TABLE R08**                | Notification         |
|------------------------------|----------------------|
| **Keys:**                    | {id, id_user}        |
| **Functional Dependencies:** |                      |
| FD0801                       | {id} -> {type, text} |
| **Normal Form**              | BCNF                 |

| **TABLE R09**                | Review                 |
|------------------------------|------------------------|
| **Keys:**                    | {id, id_reviewed}      |
| **Functional Dependencies:** |                        |
| FD0901                       | {id} -> {text, rating} |
| **Normal Form**              | BCNF                   |
 
 
## A6: Indexes, triggers, transactions and database population
This artefact presents the implementations of additional requirements for our database such as indexes, triggers and transactions.

### 1. Database Workload

|Relation reference| Relation Name|	Order of magnitude|	Estimated growth|
|-----------------|---------------|--------------------|----------------|
|R01	|Authenticated_User	|1 k	|1 / day|
|R02	|Auction	|10 k	|10 / day|
|R03	|Item_Image	|10 k 	|10 / day|
|R04	|Bid	|100 k	|100 / day|
|R05	|Category	|10 k	|10 / day|
|R06	|User_Comment	|10 k	|10 / day|
|R07	|Money_Transaction	|100 	|1 / day|
|R08	|Notification	|10 k	|10 / day|
|R09	|Review	|100	|1 / day|
|R10	|User_Follow	|10 k	|10  / day|
|R11	|Auction_Follow	|100 k	|100 / day|
|R12	|Greatest_Bid	|10 k	|10 / day|

### 2. Proposed Indices
#### 2.1. Performance Indices
Indices proposed to improve performance of the identified queries.

|Index      | IDX01                        |
|-----------|------------------------------|
|Relation   | auction |
|Attribute  | auction_owner|
|Type	    | Hash          |
|Cardinality| Medium|
|Clustering	| No|
|Justification|	Table 'auction' is frequently accessed to obtain a user's auctions. It is better to use an hash type because filtering is done by exact match and there is no clustering.  |
|SQL code|
    CREATE INDEX get_owner ON auction USING hash (auction_owner);

|Index      | IDX02                        |
|-----------|------------------------------|
|Relation   | bid |
|Attribute  | auction_id|
|Type	    | Hash          |
|Cardinality| Medium|
|Clustering	| No|
|Justification|	Table 'bid' is frequently accessed to obtain an auction's bids. It is better to use an hash type because filtering is done by exact match and there is no clustering.  |
|SQL code|
    CREATE INDEX auction_bid ON bid USING hash (auction_id);

	
### 3. Triggers

|Trigger |	TRIGGER01 |
|--------|------------|
|Description| Validates the bid attempt by checking if the bidder has enough money in his account. Corresponds to BR2.|
|SQL code	| 
    DROP FUNCTION IF EXISTS valid_bid();
    CREATE FUNCTION valid_bid() RETURNS TRIGGER AS
    $BODY$
    BEGIN

    IF (SELECT credit 
        FROM authenticated_user
        WHERE NEW.user_id = id) < NEW.bid_value THEN
    RAISE EXCEPTION 'The bidder does not have enough money in the account.';
    END IF;
    RETURN NEW;

    END
    $BODY$
    LANGUAGE plpgsql;

    CREATE TRIGGER valid_bid
    BEFORE INSERT OR UPDATE ON bid
    FOR EACH ROW
    EXECUTE PROCEDURE valid_bid();

|Trigger |	TRIGGER02 |
|--------|------------|
|Description| Updates the greatest_bid whenever a new bid is made.|
|SQL code	| 
    DROP FUNCTION IF EXISTS greatest_bid_update();
    CREATE FUNCTION greatest_bid_update() RETURNS TRIGGER AS
    $BODY$
    BEGIN

    IF (EXISTS (SELECT * 
              FROM greatest_bid
              WHERE NEW.auction_id = auction_id)) THEN
    UPDATE greatest_bid
    SET bid_id = NEW.id
    WHERE auction_id = NEW.auction_id;
	ELSE
    INSERT INTO greatest_bid(bid_id, auction_id) VALUES
        (NEW.id, NEW.auction_id);
    END IF;
    RETURN NEW;

    END
    $BODY$
    LANGUAGE plpgsql;

    CREATE TRIGGER greatest_bid_update
    AFTER INSERT ON bid
    FOR EACH ROW
    EXECUTE PROCEDURE greatest_bid_update();

|Trigger |	TRIGGER03 |
|--------|------------|
|Description| Validates transactions between the platform and the user by making sure the admin involved in the deposit/debit has admin permissions. Corresponds to BR3.|
|SQL code	| 
    DROP FUNCTION IF EXISTS verify_admin();
    CREATE FUNCTION verify_admin() RETURNS TRIGGER AS
    $BODY$
    BEGIN

    IF (NEW.type = 'Deposit' OR NEW.type = 'Debit')
    AND NOT(SELECT admin_permission
          FROM authenticated_user
          WHERE id = NEW.admin_id) THEN
    RAISE EXCEPTION 'The transaction is not valid because there is no approval from a verified admin';
    
    END IF;
    RETURN NEW;

    END
    $BODY$
    LANGUAGE plpgsql;

    CREATE TRIGGER verify_admin
    BEFORE INSERT OR UPDATE ON money_transaction
    FOR EACH ROW
    EXECUTE PROCEDURE verify_admin();

|Trigger |	TRIGGER04 |
|--------|------------|
|Description| Checks if the value of the new bid is greater than the initial price and the value of the highest bid on that auction. Corresponds to BR8.|
|SQL code	| 
    DROP FUNCTION IF EXISTS valid_bid_value();
    CREATE FUNCTION valid_bid_value() RETURNS TRIGGER AS
    $BODY$
    BEGIN

    IF NEW.bid_value <= (SELECT initial_price
                        FROM auction
                        WHERE NEW.auction_id = id)
    OR NEW.bid_value <= (SELECT bid_value
                        FROM bid
                        WHERE id = (SELECT bid_id
                                    FROM greatest_bid 
                                    WHERE auction_id = NEW.auction_id))
    THEN RAISE EXCEPTION 'The new bid needs to be greater than the current greatest bid.';
    END IF;
    RETURN NEW;

    END
    $BODY$
    LANGUAGE plpgsql;

    CREATE TRIGGER valid_bid_value
    BEFORE INSERT OR UPDATE ON bid
    FOR EACH ROW
    EXECUTE PROCEDURE valid_bid_value();

|Trigger |	TRIGGER05 |
|--------|------------|
|Description| Users who comment on an auction start following it automatically. Corresponds to BR4.|
|SQL code	| 
    DROP FUNCTION IF EXISTS follow_after_action();
    CREATE FUNCTION follow_after_action() RETURNS TRIGGER AS
    $BODY$
    BEGIN

    IF NOT EXISTS (SELECT *
                  FROM auction_follow
                  WHERE auction_id = NEW.auction_id AND NEW.user_id = user_id)
    THEN INSERT INTO auction_follow(follower_id, auction_id) VALUES
        (NEW.user_id, NEW.auction_id);
    END IF;
    RETURN NEW;

    END
    $BODY$
    LANGUAGE plpgsql;

    CREATE TRIGGER follow_after_comment
    AFTER INSERT OR UPDATE ON user_comment
    FOR EACH ROW
    EXECUTE PROCEDURE follow_after_action();

|Trigger |	TRIGGER06 |
|--------|------------|
|Description| Users who bid on an auction start following it automatically. Uses the same function declared for TRIGGER05 and also corresponds to BR4.|
|SQL code	| 

    CREATE TRIGGER follow_after_bid
    BEFORE INSERT OR UPDATE ON bid
    FOR EACH ROW
    EXECUTE PROCEDURE follow_after_action();
    
<br>
|Trigger |	TRIGGER07 |
|--------|------------|
|Description| Notifications are automatically created after an event (comment, follow, approaching deadline, end of an auction) and should notify different users. They will be created similarly, but in this example the users that will be notified of a new comment on an auction are the ones that follow it. |
|SQL code	| 

    DROP FUNCTION IF EXISTS notify_new_comment();
    CREATE FUNCTION notify_new_comment() RETURNS TRIGGER AS
    $BODY$
    DECLARE
        f auction_follow%rowtype;
    BEGIN

    FOR f IN (SELECT follower_id
             FROM auction_follow
             WHERE auction_id = NEW.auction_id)
    LOOP INSERT INTO user_notification(user_id, type, comment_id) VALUES
        (f.follower_id, 'New Comment', NEW.id);
		END LOOP;

    RETURN NEW;

    END
    $BODY$
    LANGUAGE plpgsql;

    CREATE TRIGGER notify_new_comment
        AFTER INSERT OR UPDATE ON user_comment
        FOR EACH ROW
        EXECUTE PROCEDURE notify_new_comment();
    
<br>


### 4. Transactions

|Transaction| TRAN01|
|-----------|-------|
|Description| Insert a new auction |
|Justification| A new auction needs to be associated with a category (of the type 'Other' by default) because every auction needs to be associated with at least one category. The isolation level is Repeatable Read because we want to be able to insert a new auction and category without worrying that 'auction_id_seq' is changed.   |
|Isolation Level| REPEATABLE READ  |
|SQL Code|
    BEGIN TRANSACTION;

    SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

    -- Insert auction
    INSERT INTO auction (auction_name, initial_price, deadline, item_description, auction_owner)
    VALUES ($auction_name, $initial_price, $deadline, $item_description, $auction_owner;

    -- Insert category
    INSERT INTO category (auction_id)
    VALUES (currval('auction_id_seq'));

    END TRANSACTION;

#### Annex A. SQL Code

### A.1. Database schema
[Schema](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2184/-/blob/main/SQL/schema.sql)

```sql
-----------------------------------------
-- Types
-----------------------------------------
DROP TYPE IF EXISTS category_name CASCADE;
DROP TYPE IF EXISTS notification_type CASCADE;
DROP TYPE IF EXISTS transaction_type CASCADE;
CREATE TYPE category_name AS ENUM ('Clothing', 'Painting', 'Jewelry', 'Sculpture', 'Furniture', 'Accessories', 'Other');
CREATE TYPE notification_type AS ENUM ('New Follower', 'Auction Action', 'New Auction', 'New Bid', 'New Comment');
CREATE TYPE transaction_type AS ENUM ('Sell', 'Buy', 'Deposit', 'Debit');

-----------------------------------------
-- Tables
-----------------------------------------

DROP TABLE IF EXISTS authenticated_user CASCADE;
CREATE TABLE authenticated_user (
    id SERIAL PRIMARY KEY,
    email TEXT NOT NULL CONSTRAINT user_email_uk UNIQUE,
    username TEXT NOT NULL CONSTRAINT user_username_uk UNIQUE,
    full_name TEXT NOT NULL,
    user_password TEXT NOT NULL,
    img TEXT,
    date_of_birth DATE NOT NULL,        -- '2021-12-01'
    admin_permission BOOLEAN DEFAULT FALSE,
    credit FLOAT DEFAULT 0,
    user_address TEXT,

    CONSTRAINT minimum_age check (
        (date_part('year',now()- date_of_birth) +
        date_part('month',now()- date_of_birth)/12 +
        date_part('day',now()- date_of_birth)/365
        ) > 17)
);

DROP TABLE IF EXISTS user_follow CASCADE;
CREATE TABLE user_follow (
    follower_id INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE ON DELETE CASCADE,
    followed_id INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE ON DELETE CASCADE,

    PRIMARY KEY (follower_id, followed_id)
);

DROP TABLE IF EXISTS auction CASCADE;
CREATE TABLE auction (
    id SERIAL PRIMARY KEY,
    auction_name TEXT NOT NULL,
    initial_price FLOAT NOT NULL,
    deadline TIMESTAMP WITH TIME ZONE NOT NULL,         -- TIMESTAMP WITH TIME ZONE '2004-10-19 10:23:54+02'
    item_description TEXT NOT NULL,
    auction_owner INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE ,

    CONSTRAINT valid_deadline check (
        (date_part('month',deadline-now())*43800+
        date_part('day',deadline-now())*1440+
        date_part('hour',deadline-now())*60+
        date_part('minute',deadline-now())
        ) > 30)
);

DROP TABLE IF EXISTS auction_follow CASCADE;
CREATE TABLE auction_follow (
    follower_id INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE,
    auction_id INTEGER NOT NULL REFERENCES auction(id) ON UPDATE CASCADE,

    PRIMARY KEY (follower_id, auction_id)
);

DROP TABLE IF EXISTS category CASCADE;
CREATE TABLE category (
    id SERIAL PRIMARY KEY,
    auction_id INTEGER NOT NULL REFERENCES auction(id) ON UPDATE CASCADE,
    TYPE category_name DEFAULT 'Other'
);

DROP TABLE IF EXISTS bid CASCADE;
CREATE TABLE bid (
    id SERIAL PRIMARY KEY,
    bid_value FLOAT NOT NULL,
    bid_date TIMESTAMP WITH TIME ZONE DEFAULT now(),
    winner BOOL DEFAULT FALSE,

    auction_id INTEGER NOT NULL REFERENCES auction(id) ON UPDATE CASCADE,
    user_id INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE
);

 DROP TABLE IF EXISTS greatest_bid CASCADE;
 CREATE TABLE greatest_bid (
    bid_id INTEGER NOT NULL REFERENCES bid(id) ON UPDATE CASCADE,
    auction_id INTEGER NOT NULL REFERENCES auction(id) ON UPDATE CASCADE,

    PRIMARY KEY (bid_id, auction_id)
);

DROP TABLE IF EXISTS user_comment CASCADE;
CREATE TABLE user_comment (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE,
    auction_id INTEGER NOT NULL REFERENCES auction(id) ON UPDATE CASCADE,
    comment_text TEXT NOT NULL,
    comment_date TIMESTAMP WITH TIME ZONE DEFAULT now()
);

DROP TABLE IF EXISTS money_transaction CASCADE;
CREATE TABLE money_transaction (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE,
    admin_id INTEGER REFERENCES authenticated_user(id) ON UPDATE CASCADE,
    transaction_value FLOAT NOT NULL,
    TYPE transaction_type NOT NULL,
    auction_id INTEGER REFERENCES auction(id) ON UPDATE CASCADE,

    CONSTRAINT minimum_transaction check (transaction_value > 0),
	CONSTRAINT valid_transaction check (
        ((type in ('Sell', 'Buy')) AND NOT(auction_id IS NULL)) OR
        ((type in ('Deposit', 'Debit')) AND NOT(admin_id IS NULL))
	)
);

DROP TABLE IF EXISTS item_image CASCADE;
CREATE TABLE item_image (
    address TEXT UNIQUE PRIMARY KEY,
    auction_id INTEGER NOT NULL REFERENCES auction(id)
);

DROP TABLE IF EXISTS user_notification CASCADE;
CREATE TABLE user_notification (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE,
    type notification_type NOT NULL,
    auction_id INTEGER REFERENCES auction(id) ON UPDATE CASCADE,
    follower_id INTEGER REFERENCES authenticated_user(id) ON UPDATE CASCADE,
    comment_id INTEGER REFERENCES user_comment(id) ON UPDATE CASCADE,
    bid_id INTEGER REFERENCES bid(id),
    
    CONSTRAINT valid_notification check (
        ((type IN ('New Follower')) AND NOT(follower_id IS NULL)) OR
        ((type IN ('Auction Action')) AND NOT(auction_id IS NULL)) OR
        ((type IN ('New Bid')) AND NOT(bid_id IS NULL)) OR
        ((type IN ('New Comment')) AND NOT(comment_id IS NULL)) OR
        ((type IN ('New Auction')) AND NOT(auction_id IS NULL))
    )
);

DROP TABLE IF EXISTS review CASCADE;
CREATE TABLE review (
    id SERIAL PRIMARY KEY,
    id_reviewer INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE,
    id_reviewed INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE,
    review_text TEXT DEFAULT '',
    rating INTEGER DEFAULT 0,

    CONSTRAINT valid_rating check ((rating > -1) AND (rating < 6))
);

BEGIN TRANSACTION;

    SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

    -- Insert auction
    INSERT INTO auction (auction_name, initial_price, deadline, item_description, auction_owner)
    VALUES ($auction_name, $initial_price, $deadline, $item_description, $auction_owner;

    -- Insert category
    INSERT INTO category (auction_id)
    VALUES (currval('auction_id_seq'));

END TRANSACTION;

CREATE INDEX get_owner ON auction USING hash (auction_owner);

CREATE INDEX auction_bid ON bid USING hash (auction_id);

```

### A.2. Database population
[Population](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2184/-/blob/main/SQL/population.sql)

```sql
-----------------------------------------
-- Inserts
-----------------------------------------
INSERT INTO authenticated_user (id, email, username, full_name, user_password, date_of_birth, admin_permission) VALUES
    (1, 'joaopinto@mail.com', 'jaozinho', 'João Pinto', 'passdojoao', '2001-05-18', False),
    (2, 'joanapinto123@mail.com', 'itsmejoana', 'Joana Pinto', 'passdajoana', '1995-08-20', False),
    (3, 'josevicente@admin.com', 'admin1', 'José Vicente', 'admin123', '1985-05-06', True);

INSERT INTO authenticated_user (email, username, full_name, user_password, date_of_birth) VALUES
    ('luisarodrigues@mail.com', 'luisa', 'Luisa Rodrigues', 'passdaluisa', '2018-08-19'),
    ('carolcintra24@mail.com', 'carou', 'Carol Cintra', 'passdacarou', '2001-07-24'),
    ('luiscarv@admin.com', 'admin2', 'Luis Carvalho', 'admin123', '1998-01-25');

INSERT INTO user_follow (follower_id, followed_id) VALUES
    (1, 2),
    (2, 1),
    (4, 2),
    (1, 5);

INSERT INTO auction (id, auction_name, initial_price, deadline, item_description, auction_owner) VALUES
    (1,'Handpainted Jeans',45.00,'2021-12-19 10:23:54+02','I made these handpainted jeans a while back', 2),
    (2,'Painting',75.00,'2021-12-25 10:23:54+02','Acrylic painting', 4);

INSERT INTO auction_follow (follower_id, auction_id) VALUES
    (1, 1),
    (5, 1),
    (3, 2);
	
INSERT INTO category (id, type, auction_id) VALUES
	(1, 'Clothing', 1),
	(2, 'Painting', 1),
    (3, 'Painting', 2);

INSERT INTO bid (bid_value, auction_id, user_id) VALUES
    (50.00, 1, 1),
    (20.00, 1, 4);

INSERT INTO greatest_bid (bid_id, auction_id) VALUES
    (1, 1);

INSERT INTO user_comment (id, auction_id, comment_text, user_id) VALUES
    (1, 1, 'I love this painting job!',1);

INSERT INTO money_transaction (id, user_id, admin_id, transaction_value, type) VALUES
    (1, 1, 3, 35.00, 'Deposit'),
    (2, 4, 3, 50.00, 'Deposit');

INSERT INTO user_notification (id, user_id, type, follower_id) VALUES
    (1, 2, 'New Follower', 1);

INSERT INTO user_notification (id, user_id, type, comment_id) VALUES
    (2, 2, 'New Comment', 1);
	
INSERT INTO item_image (address, auction_id) VALUES
    ('xxx', 1);

INSERT INTO review (id_reviewer, id_reviewed, rating) VALUES
    (3, 1);

```

**GROUP2184**, 29/11/2021

Group member 1: Ana Bárbara Carvalho Barbosa, up201906704@up.pt<br>
Group member 2: Carolina Cintra Fernandes Figueira, up201906845@up.pt (Editor)<br>
Group member 3: Maria Eduarda Fornelos Dantas, up201709467@up.pt 