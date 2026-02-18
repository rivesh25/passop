# <span style="color:green">&lt;</span>Pass<span style="color:green">OP/&gt;</span> — Password Manager

A simple and secure password manager built with **React**, **Express**, and **MongoDB**. Store, view, edit, and delete your website credentials from a clean, responsive UI.

---

## Features

- **Save passwords** — Store site URL, username, and password securely in MongoDB
- **View passwords** — See all saved credentials in a table (passwords are masked)
- **Copy to clipboard** — One-click copy for site, username, or password with toast notifications
- **Edit & Delete** — Modify or remove saved passwords with confirmation prompts
- **Show/Hide password** — Toggle password visibility in the input field
- **Responsive UI** — Mobile-friendly layout with Tailwind CSS

---

## Tech Stack

| Layer    | Technology                        |
| -------- | --------------------------------- |
| Frontend | React 18, Tailwind CSS, Vite      |
| Backend  | Express.js, Node.js               |
| Database | MongoDB                           |
| Other    | react-toastify, uuid, Lord Icons  |

---

## Project Structure

```
passop-mongo/
├── backend/
│   ├── server.js          # Express API (GET / POST / DELETE)
│   └── package.json
├── public/icons/           # UI icons (eye, github, heart)
├── src/
│   ├── components/
│   │   ├── Manager.jsx     # Main password manager component
│   │   ├── Navbar.jsx      # Top navigation bar
│   │   └── Footer.jsx      # Footer component
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
├── tailwind.config.js
├── vite.config.js
└── README.md
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16+)
- [MongoDB](https://www.mongodb.com/) (local or Atlas)

### 1. Clone the repository

```bash
git clone https://github.com/your-username/passop-mongo.git
cd passop-mongo
```

### 2. Set up environment variables

Create a `.env` file inside the `backend/` directory:

```env
MONGO_URI=your_mongodb_connection_string
DB_NAME=passop
```

### 3. Install dependencies

```bash
# Frontend
npm install

# Backend
cd backend
npm install
```

### 4. Run the application

Start the backend server:

```bash
cd backend
node server.js
```

In a separate terminal, start the frontend dev server:

```bash
npm run dev
```

The app will be available at **http://localhost:5173** and the API at **http://localhost:3000**.

---

## API Endpoints

| Method | Endpoint | Description              |
| ------ | -------- | ------------------------ |
| GET    | `/`      | Fetch all saved passwords |
| POST   | `/`      | Save a new password       |
| DELETE | `/`      | Delete a password by id   |

---

## Author

Created with ❤️ by **Rivesh**
