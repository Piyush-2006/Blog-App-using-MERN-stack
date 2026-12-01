# BlogSpace – MERN Stack Blog Application

A full-stack blogging platform built using the MERN stack (MongoDB, Express.js, React.js, and Node.js). BlogSpace allows users to register, log in, create blog posts, explore articles, and manage their own content through a simple and modern interface.

## 🚀 Live Demo

Coming Soon

## ✨ Features

- **User Authentication:** Register and log in securely.
- **Create Blogs:** Write and publish blog posts.
- **Explore Blogs:** View articles published on the platform.
- **Manage Blogs:** Edit and delete your own blog posts.
- **MongoDB Integration:** Store users and blog posts in MongoDB.
- **Responsive Interface:** Clean interface for desktop and mobile screens.
- **Category Filters:** Browse articles using category options.
- **Dark Mode:** Switch between light and dark themes.
- **Advertisement Sections:** Display sponsored content and promotional images.

## 🛠️ Technologies Used

### Frontend
- React.js
- JavaScript
- Material UI (MUI)
- Redux Toolkit
- React Router
- Axios
- CSS

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token / Authentication dependencies
- bcryptjs
- Helmet
- CORS

## 📁 Project Structure

```text
Blog-App-using-MERN-stack/
│
├── client/
│   ├── public/
│   └── src/
│       ├── componets/
│       ├── store/
│       ├── App.js
│       ├── App.css
│       └── config.js
│
├── server/
│   ├── config/
│   ├── controller/
│   ├── model/
│   ├── routes/
│   ├── utils/
│   ├── server.js
│   └── .env
│
├── .gitignore
├── README.md
└── docker-compose.yaml
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Piyush-2006/Blog-App-using-MERN-stack.git
```

### 2. Open the Project

```bash
cd Blog-App-using-MERN-stack
```

### 3. Install Backend Dependencies

```bash
cd server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `server` folder.

Add your MongoDB connection string:

```env
MONGO_URI=mongodb+srv://USERNAME:PASSWORD@YOUR_CLUSTER.mongodb.net/BlogApp?retryWrites=true&w=majority
```

Replace the placeholders with your own MongoDB Atlas details.

**Important:** Never upload your `.env` file or database credentials to GitHub.

### 5. Start the Backend

From the `server` folder, run:

```bash
npm start
```

The backend server runs at:

```text
http://localhost:5001
```

### 6. Install Frontend Dependencies

Open a second terminal:

```bash
cd client
npm install
```

### 7. Start the Frontend

```bash
npm start
```

The frontend application runs at:

```text
http://localhost:3000
```

## 🗄️ Database

BlogSpace uses MongoDB to store application data.

You can configure either:
- MongoDB Atlas (cloud database)
- Local MongoDB server

The database used in this project is `BlogApp`.

## 📸 Screenshots

Add your application screenshots here after capturing them.

Example:

```markdown
![BlogSpace Home Page](screenshots/home.png)

![Login Page](screenshots/login.png)

![Create Blog Page](screenshots/create-blog.png)
```

## 🔒 Security

- Database credentials are stored in environment variables.
- Passwords are hashed using bcryptjs.
- Helmet middleware is used for HTTP security headers.
- CORS is configured for frontend-backend communication.

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new feature branch.
3. Make your changes.
4. Commit your changes.
5. Push your branch to GitHub.
6. Open a Pull Request.

## 👨‍💻 Author

**Piyush Kumar**

- GitHub: [Piyush-2006](https://github.com/Piyush-2006)
- LinkedIn: [Piyush Kumar](https://linkedin.com/in/piyush-kumar-171866249)

## 🙏 Acknowledgements

This project is based on the original open-source repository:

[Blog App using MERN Stack – khushi2706](https://github.com/khushi2706/Blog-App-using-MERN-stack)

Thanks to the original author and contributors for making the project available to the open-source community.

---

⭐ If you find this project useful, consider giving it a star!
