<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/6/69/Airbnb_Logo_B%C3%A9lo.svg" alt="Airbnb Clone" width="200" />
  <h1>🏠 Airbnb Clone</h1>
  <p>A responsive, full-stack property booking platform enabling users to search accommodations, manage listings, and execute secure bookings.</p>

  <img src="https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB" alt="Express.js" />
  <img src="https://img.shields.io/badge/React-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white" alt="NodeJS" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens" alt="JWT" />
</div>

---

## 🚀 Overview

This project is a feature-rich clone of Airbnb, architected using the **MERN** (MongoDB, Express, React, Node.js) stack. It provides a seamless user experience for both guests looking to book accommodations and hosts wanting to list their properties. The platform includes a scalable media pipeline, a modern UI, and a robust backend.

## ✨ Key Features

- **🔐 Secure Authentication:** Engineered a robust authentication system utilizing JSON Web Tokens (JWT) and bcrypt password hashing, ensuring protected routes and persistent user sessions via secure cookies.
- **🏠 Property Management:** Intuitive dashboard for hosts to create, edit, and manage their listings, including pricing, descriptions, and amenities.
- **📅 Interactive Booking System:** Users can select dates, specify guest counts, and seamlessly execute secure bookings for available properties.
- **☁️ Cloudinary Media Pipeline:** Integrated Cloudinary's API to build a scalable media management pipeline, allowing hosts to upload, store, and serve optimized property images efficiently.
- **🎨 Responsive UI:** Fully responsive and modern user interface crafted with Tailwind CSS and Shadcn UI components, ensuring a native feel across desktop and mobile devices.
- **🔍 Advanced Routing & State:** Leverages React Router for seamless navigation and Context API for global state management (User & Places).

---

## 🛠️ Tech Stack

### Frontend Client
| Technology | Description |
| :--- | :--- |
| **React (Vite)** | Core frontend library for building user interfaces. |
| **Tailwind CSS** | Utility-first CSS framework for rapid styling. |
| **Axios** | Promise-based HTTP client for API requests. |
| **React Router** | Client-side routing. |
| **Shadcn UI / Radix** | Accessible, unstyled UI components. |

### Backend Server
| Technology | Description |
| :--- | :--- |
| **Node.js & Express** | Runtime environment and web framework. |
| **MongoDB & Mongoose** | NoSQL database and Object Data Modeling (ODM) library. |
| **JWT & bcryptjs** | Security, authentication, and password encryption. |
| **Cloudinary / Multer** | Media asset management and file uploading. |
| **CORS** | Cross-Origin Resource Sharing middleware. |

---

## 📂 Project Structure

```text
📦 airbnb-clone
 ┣ 📂 client                 # React Frontend App
 ┃ ┣ 📂 public               # Static assets
 ┃ ┣ 📂 src                  
 ┃ ┃ ┣ 📂 components/ui      # Reusable UI components (Tailwind/Shadcn)
 ┃ ┃ ┣ 📂 hooks              # Custom React Hooks
 ┃ ┃ ┣ 📂 pages              # Page components (Index, Login, Profile, etc.)
 ┃ ┃ ┣ 📂 providers          # Context API providers
 ┃ ┃ ┣ 📂 styles             # Global CSS
 ┃ ┃ ┗ 📂 utils              # Utility functions and Axios config
 ┃ ┣ 📜 package.json         
 ┃ ┗ 📜 vite.config.js       
 ┃
 ┣ 📂 Server                 # Express Node Backend
 ┃ ┣ 📂 config               # Database configuration
 ┃ ┣ 📂 controllers          # Route business logic (auth, places, bookings)
 ┃ ┣ 📂 middlewares          # Custom middlewares (e.g., authentication)
 ┃ ┣ 📂 models               # Mongoose schemas (User, Place, Booking)
 ┃ ┣ 📂 routes               # API endpoints
 ┃ ┣ 📂 utils                # Helper functions (e.g., custom error handling)
 ┃ ┣ 📜 index.js             # Server entry point
 ┃ ┗ 📜 package.json         
 ┗ 📜 .gitignore
## ⚙️ Installation & Setup
```
### 💡Usage Highlights:
Register/Login: Create a new account or log in to receive an authentication token.

Explore: Browse the homepage to discover properties fetched dynamically from the database.

Become a Host: Navigate to your profile to add new places. Upload images directly, which will be processed and stored via Cloudinary.

Book a Stay: View a specific property, select your dates using the built-in calendar, and confirm your booking. Manage all your trips from the Bookings page.


### Prerequisites
Make sure you have Node.js and npm/yarn installed on your machine. You will also need a MongoDB database and a Cloudinary account.

### 1. Clone the repository
```bash
git clone [https://github.com/your-username/airbnb-clone.git](https://github.com/your-username/airbnb-clone.git)
cd airbnb-clone
```
2. Backend Setup
```bash
cd Server
npm install
```
Create a .env file in the Server directory with the following variables:

```bash
PORT=4000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```
Start the server:
```bash
npm run dev
```
3. Frontend Setup
```bash
cd ../client
yarn install
```
Ensure your Axios instance (in client/src/utils/axios.js) points to your local backend (e.g., http://localhost:4000/api).

Start the Vite development server:
```bash
yarn run dev
```
