![IMG_5216](https://github.com/user-attachments/assets/80435b63-0a49-4c56-ba65-bdb6f61c8da1)



 # Collections Overview
## 1. users
Stores data about all users (visitors, secretaries, administrators). Each document includes:

Basic user information (name, email, phone)

Role field to control permissions

An array registeredProgramId to list joined programs

NoSQL Relation: Many-to-Many between users and programs, managed via subcollections or references.

## 2. sections
Represents high-level categories like תוכניות נשים, נוער, תרבות. Each section has:

Descriptive fields

A sectionId for linking programs

Relation: One-to-Many
A section contains multiple programs.

## 3. programs
Contains detailed information about courses or recurring programs:

Linked to a section via sectionId

Includes fields like instructor, capacity, dates, price

 Each program includes a subcollection: registeredUsers, which stores user details (name, email, paid status, timestamp) at the time of registration.

## 4. events
Similar to programs, but typically one-time:

Each event includes fields like date, time, and price

Also has a registeredUsers subcollection for tracking attendees

## 5. payments
Tracks payment transactions for both programs and events.

Each document contains userId, itemType ("program" or "event"), itemId, and payment amount

Relation: One-to-Many
Each user can have multiple payments.

## 6. contacts Us
Stores messages sent via the contact form on the website.
Fields include sender info and the message content, with a timestamp.