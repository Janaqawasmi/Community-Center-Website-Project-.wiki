![Architecture for biet hanina comunity center drawio](https://github.com/user-attachments/assets/ada34aa6-9d94-499f-960d-e928003feb49)



 #  System Architecture Overview:

This system is structured using a four-layer architecture to support scalability, modularity, and maintainability. Each layer is responsible for distinct functionality:

---

 ## Presentation Layer (React)
This layer includes the frontend user interface built with React.  
It is responsible for:
- Displaying content (events, forms, pages)
- Capturing user input (form submissions, navigation)
- Adapting to different devices (responsive design)

Users: Visitors, Secretary, Administrator

---

## Access Layer
Acts as the bridge between UI and backend logic.  
It handles:
- Route navigation (React Router)
- API calls to Firebase Functions
- Authentication status and role context (Firebase Auth)
- UI feedback (success/error messages)
- State management (React Context or Redux)

---

 ## Service Layer (Firebase Functions)
This is the core business logic layer. It processes:
- Form submissions and input validation
- Registration and payment flow
- Filtering/search logic for programs and events
- Notification system (emails, SMS)
- File uploads (images, documents)
- API endpoints (via Firebase Callable Functions)

---

## Data Layer (Firestore + Firebase Storage)  
Handles all persistent storage for the system:
- Firestore stores structured data (users, events, registrations, messages)
- Firebase Storage holds unstructured media (images, PDFs, documents)
- Uses JSON-style documents with indexing and security rules

---

