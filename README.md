# 💬 Full Stack Real-Time Chat Application

A modern real-time chat application built using the MERN stack. The application supports secure authentication, one-to-one messaging, real-time communication, and online user status tracking.

## 🚀 Features

- Real-time messaging using Socket.IO
- Secure Authentication & Authorization with JWT
- Online/Offline user presence
- Image sharing with Cloudinary
- Responsive UI built with Tailwind CSS & DaisyUI
- Global state management using Zustand
- RESTful API integration
- Robust client-side and server-side error handling

## 🛠 Tech Stack

- Frontend: React.js, Tailwind CSS, DaisyUI
- Backend: Node.js, Express.js
- Database: MongoDB
- Authentication: JWT
- Real-time Communication: Socket.IO
- State Management: Zustand
- Media Storage: Cloudinary

## 📂 Environment Variables

Create a `.env` file inside the backend directory and add:

```env
MONGODB_URI=your_mongodb_connection_string
PORT=5001
JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

NODE_ENV=development
```

## 📦 Installation

```bash
npm install
```

## ▶️ Run the Application

Development:

```bash
npm run dev
```

Production:

```bash
npm run build
npm start
```

## 📚 Learning Objectives

This project demonstrates:

- Full-stack web application development
- REST API design
- JWT-based authentication
- Real-time communication using Socket.IO
- MongoDB database integration
- State management with Zustand
- Responsive UI development with Tailwind CSS