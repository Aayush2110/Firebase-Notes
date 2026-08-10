# Firebase Interview Q&A

#interview #firebase #backend

## Basics

### Q1: What is Firebase?
Firebase is a Backend-as-a-Service (BaaS) platform by Google that provides ready-made backend infrastructure — database, authentication, hosting, storage, functions, analytics — so developers can build apps without managing their own servers.

### Q2: What are the main Firebase services?
- **Authentication** — user sign-in (email/password, Google, phone, etc.)
- **Firestore / Realtime Database** — NoSQL databases
- **Cloud Storage** — file/image storage
- **Cloud Functions** — serverless backend logic
- **Hosting** — static site/web app hosting
- **Cloud Messaging (FCM)** — push notifications
- **Crashlytics** — crash reporting
- **Analytics** — user behavior tracking
- **Remote Config** — feature flags / dynamic app config

### Q3: What is the difference between Firestore and Realtime Database?
| Aspect | Realtime Database | Firestore |
|---|---|---|
| Data model | Single large JSON tree | Collections of documents |
| Querying | Limited, shallow queries | Rich, indexed, compound queries |
| Scalability | Harder to scale (whole tree) | Scales better (sharded by collection) |
| Offline support | Yes | Yes, more robust |
| Pricing | Based on bandwidth/connections | Based on reads/writes/deletes |

Firestore is generally recommended for new projects.

---

## Firestore / Database

### Q4: What is a Document and a Collection in Firestore?
A **Document** is a single record (JSON-like key-value data, max 1MB). A **Collection** is a group of documents. Documents can contain **sub-collections**, allowing nested/hierarchical data.

### Q5: How do you structure data in Firestore for a one-to-many relationship (e.g., a blog with comments)?
Two common approaches:
1. **Sub-collection** — `posts/{postId}/comments/{commentId}` — good when comments are only ever queried within their post.
2. **Root-level collection with a reference field** — `comments/{commentId}` with a `postId` field — good when you need to query comments across posts (e.g., "all comments by user X").

### Q6: What are Firestore Security Rules?
Rules that control read/write access to documents based on conditions — auth state, user role, request data, etc. Example:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

### Q7: How do you perform a query with multiple conditions in Firestore?
```javascript
const q = query(
  collection(db, "orders"),
  where("status", "==", "pending"),
  where("amount", ">", 500),
  orderBy("amount"),
  limit(10)
);
```
Note: compound queries with range filters on different fields often require a **composite index**, which Firestore will prompt you to create.

### Q8: What is a Firestore Index and why does it matter?
An index allows Firestore to efficiently execute queries. Simple queries use automatic single-field indexes; compound queries (multiple `where`/`orderBy` combos) need a **composite index**, defined in `firestore.indexes.json` or created via the console prompt when a query fails.

---

## Authentication

### Q9: What sign-in methods does Firebase Authentication support?
Email/Password, Phone (OTP), Google, Facebook, Apple, GitHub, Twitter, Anonymous auth, and custom token-based auth (for integrating with your own backend).

### Q10: How do you keep a user logged in across app restarts?
Firebase Auth persists sessions by default (using local storage on web, or Keychain/SharedPreferences on mobile). You listen for auth state with:
```javascript
onAuthStateChanged(auth, (user) => {
  if (user) {
    // user is signed in
  } else {
    // user is signed out
  }
});
```

### Q11: How do you implement role-based access (e.g., admin vs normal user)?
Two common ways:
1. **Custom Claims** — set via Firebase Admin SDK (`setCustomUserClaims`), checked in security rules via `request.auth.token.admin == true`.
2. **Firestore role field** — store a `role` field in the user's document and check it in security rules (requires an extra `get()` call in rules).

---

## Cloud Functions

### Q12: What are Cloud Functions and when do you use them?
Serverless functions that run backend code in response to events — HTTP requests, Firestore writes, Auth triggers, Storage uploads, scheduled (cron) jobs — without managing a server.

### Q13: Write a simple Firestore-triggered Cloud Function.
```javascript
exports.onUserCreate = functions.firestore
  .document("users/{userId}")
  .onCreate((snap, context) => {
    const newUser = snap.data();
    console.log("New user created:", newUser.email);
    return null;
  });
```

### Q14: What is the difference between an HTTP-triggered and event-triggered Cloud Function?
- **HTTP-triggered** — invoked directly via a URL (like a REST endpoint), used for APIs/webhooks.
- **Event-triggered** — invoked automatically by Firebase events (Firestore write, Auth signup, Storage upload, scheduled time).

---

## Hosting & Storage

### Q15: What is Firebase Hosting used for?
Serving static assets (HTML/CSS/JS) and SPAs (React/Vue/Angular builds) with a global CDN, free SSL, and easy deploy via `firebase deploy`.

### Q16: How do you secure file uploads in Cloud Storage?
Using Storage Security Rules, similar to Firestore rules:
```javascript
service firebase.storage {
  match /b/{bucket}/o {
    match /uploads/{userId}/{fileName} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

---

## Practical / Scenario Questions

### Q17: How would you design Firestore data for a chat app (users, chats, messages)?