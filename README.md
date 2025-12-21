# To-Do List App

A simple, efficient, and fully functional To-Do List web application built with Node.js, Express, PostgreSQL, and EJS templating. This app allows users to create, read, update, and delete tasks in a clean, intuitive interface.

## 🚀 Features

- ✅ Add new tasks to your to-do list
- ✅ View all tasks in a clean, organized list
- ✅ Edit existing tasks inline
- ✅ Delete tasks when completed
- ✅ Persistent storage using PostgreSQL
- ✅ Responsive and clean user interface
- ✅ Real-time updates without page reloads (with redirects)

## 🛠️ Technologies Used

- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL with `pg` client
- **Frontend**: EJS templating, vanilla HTML/CSS/JavaScript
- **Environment Management**: dotenv
- **Body Parsing**: body-parser

## 📁 Project Structure

```
to-do-list/
├── index.js              # Main server file
├── public/               # Static assets (CSS, JS, images)
│   ├── styles/
│   └── scripts/
├── views/
│   └── index.ejs         # Main view template
├── .env                  # Environment variables (not tracked)
├── .gitignore
└── README.md
```

## ⚙️ Setup Instructions

### Prerequisites

- Node.js (v14 or higher)
- PostgreSQL installed and running
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/todo-list-app.git
   cd todo-list-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up PostgreSQL database**
   ```sql
   CREATE DATABASE todo_db;
   \c todo_db;
   CREATE TABLE items (
       id SERIAL PRIMARY KEY,
       title VARCHAR(255) NOT NULL
   );
   ```

4. **Configure environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   PG_USER=your_postgres_username
   PG_PASSWORD=your_postgres_password
   PG_HOST=localhost
   PG_PORT=5432
   PG_DATABASE=todo_db
   ```

5. **Start the application**
   ```bash
   npm start
   ```
   
   Or for development with auto-restart:
   ```bash
   npm run dev
   ```

6. **Open your browser**
   Navigate to `http://localhost:3000`

## 📊 Database Schema

### `items` Table
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | SERIAL | PRIMARY KEY | Auto-incrementing task ID |
| title | VARCHAR(255) | NOT NULL | Task description |

## 🔧 API Endpoints

| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|--------------|
| GET | `/` | Render main page with all tasks | None |
| POST | `/add` | Add a new task | `newItem: string` |
| POST | `/edit` | Update an existing task | `updatedItemId: number`, `updatedItemTitle: string` |
| POST | `/delete` | Delete a task | `deleteItemId: number` |

## 🎯 Usage

1. **Adding a Task**: Type your task in the input field and click "Add" or press Enter
2. **Editing a Task**: Click the edit button next to any task, modify the text, and save
3. **Deleting a Task**: Click the delete button next to the task you want to remove
4. **Viewing Tasks**: All tasks are displayed in chronological order (by ID)

## 🔒 Environment Variables

The following environment variables are required:

- `PG_USER`: PostgreSQL username
- `PG_PASSWORD`: PostgreSQL password
- `PG_HOST`: PostgreSQL host (default: localhost)
- `PG_PORT`: PostgreSQL port (default: 5432)
- `PG_DATABASE`: PostgreSQL database name

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built as a learning project for full-stack JavaScript development
- Inspired by various to-do list implementations
- Uses Express.js for the backend framework
- PostgreSQL for reliable data persistence

## 🐛 Troubleshooting

- **Connection refused error**: Ensure PostgreSQL is running and credentials in `.env` are correct
- **Table does not exist**: Run the SQL commands in the setup section to create the database and table
- **Port already in use**: Change the port in `index.js` or kill the process using port 3000

## 📞 Support

For support, please open an issue in the GitHub repository or contact the maintainer.

---

**Made with ❤️ by Apurba** ✨
