![DB Schema](https://app.quickdatabasediagrams.com/#/d/yidHTp)


## Users

| Column Name | Data Type | Details |
| --- | --- | --- |
| UserId | serial | PK, not null |
| FirstName | string | not null |
| LastName | string | not null |
| Address1 (Street & Number) | string | not null |
| Address2 (PO Box / Apt Number) | string |  |
| Address3 (City, State, Zip Code) | string | not null |
| email | string | unique, indexed, not null |
| hashedPassword | varchar | not null |
| rating | int |  |
| createdAt | date | not null |
| updatedAt | current timestamp | not null |

- indexed on email, unique: true
- indexed on sessionToken, unique: true

## Listings

| Column Name | Data Type | Details |
| --- | --- | --- |
| ListingId | serial| PK |
| Name | string | not null |
| latitude | float | not null, indexed |
| longitude | float | not null, indexed |
| Address1 (Street & Number) | string | not null |
| Address2 (PO Box / Apt Number) | string |  |
| Address3 (City, State, Zip Code) | string | not null |
| ownerId | int | FK, not null, indexed |
| Description | text | not null |
| rating | int |  |
| Max Guests | int | not null |
| Price Per Day | float | not null |
| createdAt | date | not null |
| updatedAt | current_timestamp | not null |

- index on ownerId, FK references users
- index on longitude, latitude

## Bookings

| Column Name | Data Type | Details |
| --- | --- | --- |
| BookingId | serial | PK |
| startDate | date | not null |
| endDate | date | not null |
| numGuests | int | not null |
| listingId | int | indexed, FK, not null |
| guestId | int | indexed, FK, not null |
| createdAt | date | not null |
| updatedAt | current_timestamp | not null |

- index on listingId, FK references Listings
- index on guestId, FK references Users

## Treehouse Reviews

| Column Name | Data Type | Details |
| --- | --- | --- |
| treeReviewID | serial | PK |
| body | text | not null |
| rating | int | not null |
| raterId | int | FK, not null, indexed |
| listingId | int | FK, not null, indexed |
| createdAt | date | not null |
| updatedAt | current_timestamp | not null |

- index on raterId, FK references Users
- index on listingId, FK references Listings

## Guest Reviews

| Column Name | Data Type | Details |
| --- | --- | --- |
| renterReviewId | serial | PK |
| body | text | not null |
| rating | int | not null |
| raterId | int | FK, not null |
| guestReviewId | int | FK, not null |
| createdAt | date | not null |
| updatedAt | current_timestamp | not null |

- index on raterId, FK references Users
- index on guestReviewId , FK references Users

## Favorites
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | serial | PK |
| listingId | int | indexed, FK, not null |
| userId | int | indexed, FK, not null |

- index on listingId, FK references Listings
- index on userId, FK references Users
