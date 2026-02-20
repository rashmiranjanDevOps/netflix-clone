# 🎬 Netflix Clone – Full Stack Movie Streaming Application

A Netflix-inspired full-stack web application built using HTML, CSS, and JavaScript.  
This project includes authentication, movie API integration, trailer playback, and a private wishlist system.

---

## 🚀 Features

- 🔐 User Registration & Login  
- 🛡️ Token-based Authentication (JWT)  
- 🎥 Dynamic Movie Data from TMDB API  
- ▶️ Trailer Playback in Modal (YouTube Integration)  
- 📂 Genre-based Movie Sections  
- ❤️ Add to Wishlist (Private Route)  
- 🔄 Persistent Login using Local Storage  
- 🎨 Fully Responsive Netflix-style UI  

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript (ES6)
- Bootstrap
- Font Awesome

### Backend (Connected API)
- Node.js
- Express.js
- MongoDB
- REST API
- JWT Authentication

---

## 📂 Project Structure

netflix-clone/
│
├── index.html
├── login.html
├── register.html
├── style.css
├── login.css
├── register.css
├── script.js
├── login.js
├── register.js
├── session.js
└── assets/


---

## 🔑 Authentication Flow

1. User registers with email & password  
2. Backend hashes password and stores user  
3. User logs in  
4. JWT token returned from API  
5. Token stored in LocalStorage  
6. Private routes protected using session validation  

---

## 🌐 API Integration

Movies are dynamically fetched from The Movie Database (TMDB) API:

- Trending Movies  
- Top Rated Movies  
- Netflix Originals  
- Movies by Genre  

Trailer playback uses YouTube embed links retrieved from TMDB.

---

## ❤️ Wishlist System

- Users can add movies to their wishlist  
- Wishlist stored in MongoDB  
- Protected route (only authenticated user can access)  

---

## 🧠 Concepts Practiced

- Fetch API & Promises  
- Async / Await  
- REST API Integration  
- Token Handling & Authentication  
- Protected Routes  
- DOM Manipulation  
- Modal Handling  
- Dynamic UI Rendering  

---

## 🌩️ Future Improvements

- Deploy frontend on AWS S3 + CloudFront  
- Add CI/CD pipeline  
- Dockerize backend  
- Improve UI animations  
- Add user profile management  

---

## 👨‍💻 Author

Rashmi Ranjan Panigrahy  
Aspiring AWS & DevOps Engineer 🚀
