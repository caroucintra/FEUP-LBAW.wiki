# PA: Product and Presentation

The product developed, The Absolute Artion, is an online auction platform for handmade art items such as clothing, jewelry, paintings, and sculptures.
The Absolute Artion has, as its main goal, to promote small artists, willing to grow and get recognize. The Absolute Artion can be seen as an opportunity for unknown talented new artists.


## A9: Product

As the main goal of the product is to promote new artists, users of the platform, once they’re register, will be able to auction their art items, defining a limit time for it to be active, adding images and a description.
 
In order to improve their art, the auctioneers can receive feedback on their art through comments, and through feedback (from the winner of the auction).

Register users will also be able to bid, add comments, and follow other auctions and artists, which will allow them to be notified in case a new bid has been done on the auction they follow or in case the artist they follow makes a new auction. Artists will also receive notifications when a new bid is made on their auction. 

Users can easily do an advanced search for auctions on the catalog page.

Platform users can, as well, view their bidding history, list of followers and following, and deposit an amount of money in their account with the permission from an admin, so that the user can bid.

In the personal area of each user it is possible to see their active auctions and also edit the information related to the auction. 


### 1. Installation

[Link to the final version of the product in GitLab.](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2184)

Docker command to start the image available at the group's GitLab Container Registry:

1. Login against the registry with docker, inside FEUP's VPN/network:

```docker login git.fe.up.pt:5050```


2. Once Docker is authenticated, configure the `upload_image.sh` script:

```IMAGE_NAME=git.fe.up.pt:5050/lbaw/lbaw2122/lbaw2184```


3. Build and upload the docker image by executing that script from the project root folder:

```./upload_image.sh```

### 2. Usage

URL to the product: https://git.fe.up.pt/lbaw/lbaw2122/lbaw2184

#### 2.1. Administration Credentials

Administration URL: URL  

|Email | Password|
|------|---------|
|admin@admin.com	|1234|

#### 2.2. User Credentials

|Type	|Email	|Password|
|-----|---------|--------|
|Regular User |carolcintra24@mail.com	|1234|
|Regular User	|luisarodrigues@mail.com	|1234|

### 3. Application Help

The help was implemented from a static page of FAQs that is available to the user as soon as he registers. On this FAQ page, some common questions are available as well as the corresponding answer.

### 4. Input Validation

Input Validation is present on the login and register pages, also when creating an auction and making bids.


On the register page, there is verification of the fields “email” and “password”. For example, it isn’t possible to create an account with an already used email, an email that has not an @, or even a password with less than 6 characters. All of these input attempts gives an error message to the user.


Creating an auction, the field deadline has verification too, it’s not possible to create an auction with a deadline that is in the past, or with a deadline that it’s not in the type date.


When making a bid, there’s a verification on the bid value. The bid being made cannot be minor than the last one made, otherwise, it will not be posted.

### 5. Check Accessibility and Usability

For the [accessibility](https://ux.sapo.pt/checklists/acessibilidade/), our website checks 12 of 18 points of the checklist. For the [usability](https://ux.sapo.pt/checklists/usabilidade/) checklist, we checked 15 of the 28 specifications.


### 7. Revisions to the Project

Our project was ambitious and had great grounds in terms of planning and creation of the database, but the final product did not reach the expectations we had in the beginning. We learned a lot about was applications, either from a perspective of server-client interaction, requests, and the intersection of databases and the app itself. We consider that this project had a great organization since the requirements specification, but in the final product we did not implement all the features we intended to.

### 8. Implementation Details

#### 8.1 User Stories

For the user stories with less than 100% of robustness, the bugs are the following:
- Delete Auction: It is not possible to delete an auction with an image associated to it, due to an error on the database. It was important to include "ON DELETE CASCADE" for the foreign key of the auction on the table 'images', and that was not done on the public image submitted. A new version with the updated database schema is available in the group repository, but since the bug is still part of the final product, we believe the state of this user story is 50%.
- Static Pages: The static pages are not "clickable" on the catalog and any page with pagination, due to an error with the footers. That was not corrected, although the error was identified.

#### User

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
|US01 |See Catalog | M03: Auctions |High|Carolina Cintra, Ana Barbosa |100%|
|US02 |See About |M04: Static pages |High| Carolina Cintra, Ana Barbosa| 80%|
|US04 | Consult FAQ | M04: Static pages | High | Carolina Cintra, Ana Barbosa| 80%|
|US05 | Consult Contacts | M04: Static pages | High | Carolina Cintra, Ana Barbosa | 80%|
|US06 | Search | M03: Auctions | High | Ana Barbosa | 100%|     

#### Visitor

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
|US11 |Sign-in | M01: Authentication |High|Carolina Cintra |100%|
|US12 |Sign-up |M01: Authentication|High| Carolina Cintra| 100%|
|US13 | OAuth API Sign-in | M01: Authentication | Low | Carolina Cintra| 100%|
|US14 | OAuth API Sign-up | M01: Authentication | Low | Carolina Cintra | 100%|      

#### Authenticated User

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
|US21 |Edit Profile | M02: Individual Profile |High|Carolina Cintra |100%|
|US22 |Log Out |M01: Authentication |High| Carolina Cintra| 100%|
|US24 | View Profile  | M02: Individual Profile | High | Carolina Cintra | 100%|  
|US25 | Follow Auctions  | M03: Auctions | Medium | Carolina Cintra | 100%|  
|US26 | See Notifications  | M02: Individual Profile | Medium | Carolina Cintra | 100%| 
|US27 | Follow Other Profiles  | M02: Individual Profile | Medium | Carolina Cintra | 100%| 
|US28 | Comment  | M03: Auctions | Low | Carolina Cintra | 100%|

#### Admnistrator

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
|US34 | Accept our Decline Transactions | M05: User Administration | Medium | Carolina Cintra| 100%|

#### Auctioneer

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
|US41 |Create Auctions | M03: Auctions |High|Carolina Cintra |100%|
|US42 |Edit Auctions |M03: Auctions |High| Carolina Cintra| 100%|
|US43 | Cancel Auctions  | M03: Auctions | High | Carolina Cintra| 50%|
|US44 | Receive Notifications  | M02: Individual Profile | Medium| Carolina Cintra | 100%|  

#### Bidder

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
|US51 |Bid on Auctions | M03: Auctions |High|Carolina Cintra |100%|
|US52 |See my Bidding History |M02: Individual Profile |High| Carolina Cintra| 100%|
|US54 | Receive Notifications  | M02: Individual Profile | High| Carolina Cintra | 100%|  

## A10: Presentation

### 1. Product presentation

Our online auction service allows any user to create new auctions, make bids, follow people they admire, search and follow posts, view their followers and people they follow, as well as their bidding history.
A user can also view their notifications, regarding useful information about the activity on auctions and of people they follow. For bidding, it is necessary to have credit in the user's account and to add money to that, the user must make a transfer request and wait for the acceptance of an admin.

URL to the product: http://lbaw2184.lbaw.fe.up.pt/


GROUP2184, 28/01/2022

Group member 1: Ana Bárbara Carvalho Barbosa, up201906704@up.pt  (Editor) 
Group member 2: Carolina Cintra Fernandes Figueira, up201906845@up.pt (Editor)
Group member 3: Maria Eduarda Fornelos Dantas, up201709467@up.pt 