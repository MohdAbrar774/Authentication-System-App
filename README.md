# 🔐 Authentication System App

A frontend authentication application built using JavaScript (preferred) or React that integrates with the FreeAPI Authentication Module.

The application demonstrates a complete authentication flow including:

* User registration
* User login
* Session handling
* Fetching current authenticated user
* User logout

This project focuses on understanding:

* Authentication workflows
* API requests
* Sessions and cookies
* Frontend state management
* Secure user interactions

---

## 🚀 Features

* ✅ User Registration
* ✅ User Login
* ✅ User Logout
* ✅ Fetch Current User Profile
* ✅ Session-based authentication flow
* ✅ Loading and error state handling
* ✅ Clean responsive UI using CSS or Tailwind CSS

---

## ⚙️ Tech Stack

### Frontend

* HTML
* CSS / Tailwind CSS
* JavaScript (Vanilla JS preferred)
* Optional: React

### API

* FreeAPI Authentication Module

---

## 📡 API Endpoints

### Register User

```http id="1tuh9d"
POST https://api.freeapi.app/api/v1/users/register
```

Request Body:

```json id="kkknlk"
{
  "email": "user.email@domain.com",
  "password": "test@123",
  "role": "ADMIN",
  "username": "doejohn"
}
```

---

### Login User

```http id="7jlwm7"
POST https://api.freeapi.app/api/v1/users/login
```

Request Body:

```json id="ql6o0j"
{
  "password": "test@123",
  "username": "doejohn"
}
```

---

### Logout User

```http id="zwp5vq"
POST https://api.freeapi.app/api/v1/users/logout
```

---

### Get Current User

```http id="tkaw2s"
GET https://api.freeapi.app/api/v1/users/current-user
```

---

## 🏗️ Project Structure

### Vanilla JavaScript Version

```id="dntdz2"
.
├── index.html
├── style.css
├── script.js
└── README.md
```

---

### React Version (Optional)

```id="hxzft4"
.
├── public/
├── src/
│   ├── components/
│   │   ├── LoginForm.jsx
│   │   ├── RegisterForm.jsx
│   │   └── UserProfile.jsx
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── package.json
├── vite.config.js
└── README.md
```

---

## ⚡ Getting Started

### 1. Clone the repository

```bash id="franml"
git clone https://github.com/your-username/auth-system-app.git
cd auth-system-app
```

---

### 2. Install dependencies (React only)

```bash id="20x1m8"
npm install
```

---

### 3. Start development server

#### Vanilla JavaScript

Open `index.html` directly in browser

#### React

```bash id="cvlksr"
npm run dev
```

---

### 4. Open in browser

```id="u34nm9"
http://localhost:5173
```

---

## 🧠 Core Concepts Used

### Authentication Flow

* Registration
* Login
* Logout
* Session persistence

### Frontend Concepts

* Form handling
* API requests
* Loading states
* Error handling
* DOM manipulation / React state

### Networking

* Fetch API
* Async/Await
* Cookies and sessions

---

## 🖼️ Application Flow

1. User registers account
2. User logs in using credentials
3. Backend creates authenticated session
4. Frontend fetches current user data
5. User logs out and session is cleared

---

## 🎨 UI Features

The interface includes:

* Register form
* Login form
* User profile section
* Logout button
* Success and error messages
* Loading indicators during requests

---

## 🛡️ Error Handling

The application handles:

* Invalid credentials
* Duplicate user registration
* API request failures
* Unauthorized requests
* Network errors

Example:

```js id="2bg5vq"
try {
  const response = await fetch(API_URL, options);
  const data = await response.json();
} catch (error) {
  console.error(error);
}
```

---

## 🍪 Session & Authentication Notes

The project demonstrates:

* Cookie/session-based authentication
* Persistent login state
* Protected user requests
* Authenticated API communication

When logged in:

* Session cookies are stored by browser
* Authenticated requests automatically include credentials

---

## 🧪 Example Login Request

```js id="bgx3mu"
async function loginUser() {
  const response = await fetch(
    "https://api.freeapi.app/api/v1/users/login",
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      credentials: "include",
      body: JSON.stringify({
        username: "doejohn",
        password: "test@123"
      })
    }
  );

  const data = await response.json();
  console.log(data);
}
```

---

## 🚀 Future Improvements

* 🔐 JWT token authentication
* 👁️ Password visibility toggle
* 📧 Email verification flow
* 🔒 Protected routes/pages
* 🌙 Dark mode support
* 📱 Better mobile responsiveness
* 🧾 Form validation improvements

---

## 📊 Possible UI Enhancements

* Tailwind-based modern UI
* Animated form transitions
* Toast notifications
* Persistent auth state
* Profile avatar support

---

## 📜 License

MIT License

---

## 👨‍💻 Author

Built as a frontend authentication practice project to improve:

* Authentication flow understanding
* API integration skills
* Session handling
* Frontend state management

---

## ⭐ Learning Outcomes

By building this project, you learn:

* How frontend authentication works
* Handling login and registration flows
* Managing authenticated user state
* Working with sessions and cookies
* Making authenticated API requests
* Structuring frontend authentication systems
