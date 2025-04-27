
![image](https://github.com/user-attachments/assets/1b6ec824-42cb-4b26-a6d0-f29bdb9ca496)


# ## 📄 Database Structure Overview

This diagram presents the full **NoSQL database design** for our project, showing how different collections are organized and how they relate to each other.

###  Collections and Their Purpose

- **siteInfo**  
  Stores static information about the site like the about text, contact numbers, social media links, address, and images.

- **workers**  
  Contains basic information about the center’s workers, including their name, phone number, and email.

- **contactUs**  
  Captures messages sent through the "Contact Us" form, including user details and message content.

- **Events**  
  Holds details about special events, such as the event’s title, description, time, location, and related images.

- **Notifications**  
  Manages notifications sent to users, including the notification title, body, time sent, and the user it was sent to.  
  ➔ **Relation:** Many-to-many with **Registrations**.

- **payments**  
  Records payment transactions linked to users and programs. Each payment document stores the user ID, program ID, payment status, price, and timestamp.  
  ➔ **Relation:** One-to-many with **Programs**.

- **sections**  
  Groups multiple programs into sections (categories). Each section has a title, description, goals, and images.  
  ➔ **Relation:** One-to-many with **Programs**.

- **Programs**  
  Defines detailed information about each program, such as its title, description, schedule, price, keywords, location, and instructor details. It also contains a **registerUsers** subcollection to track user registrations for the program.

- **Registrations**  
  Stores user registration information, mainly for children registering into programs. It captures child and parent information, including contact details, class info, and groupings.  
  ➔ **Relation:** Many-to-many with **Notifications** and **Programs**.

---

### 🔗 Relationships Between Collections

- **Notifications ↔ Registrations**:  
  Many-to-many relationship — a user can receive multiple notifications, and one notification can be sent to multiple users.

- **Programs ↔ payments**:  
  One-to-many relationship — each program can have multiple payments associated with it.

- **sections ↔ Programs**:  
  One-to-many relationship — each section groups multiple programs.

- **Programs ↔ Registrations**:  
  Many-to-many relationship — multiple users can register for multiple programs.

---

###  Key Design Points
- Uses **arrays** to allow multiple values (e.g., programs under a section, images).
- Uses **subcollections** (e.g., `registerUsers` inside Programs) to better organize nested user data.
- All **IDs** are stored as strings for flexibility.
- Designed to be **scalable** and **queryable**, supporting indexing, search, and easy updates.

