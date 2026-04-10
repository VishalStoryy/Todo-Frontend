# TaskFlow — Todo App

A simple task manager built with React on the frontend and Node.js + Express + MongoDB on the backend.

------------------------------------------------------------------------------------------------------------

## Getting Started

You need to run two things: the backend first, then the frontend.

### Backend

in  bash
cd backend
npm install

Create a `.env` file inside the backend folder:

MONGO_URI=your_mongodb_connection_string
PORT=8081


Then start the server:


in bash
npm run dev


The backend will run at `http://localhost:8081`.

--------------------------------------------------------------------------------

### Frontend

in bash
cd frontend
npm install


Create a `.env` file inside the frontend folder:
REACT_APP_API_URL=http://localhost:8081


Then start the app:

in bash
npm start


The app will open at `http://localhost:3000`.

--------------------------------------------------------------------------------------------
##  Features

 Full CRUD — Create, Read, Update, Delete tasks
  Live search by title or description
  Filter tasks by status
   Inline status update (dropdown on each card)
 Due date with overdue highlighting
  Live stats bar (Pending / In Progress / Completed count)
 Toast notifications for all actions
  Fully responsive (mobile-friendly)
  Dark mode design with smooth animations

## API Endpoints

All routes start with `/todos`.
| Method | Route | What it does |
|--------|-------|--------------|
| GET | `/todos` | Get all tasks |
| POST | `/todos` | Create a new task |
| PUT | `/todos/:id` | Update a task |
| DELETE | `/todos/:id` | Delete a task |
| PATCH | `/todos/:id/status` | Update only the status |

You can also filter tasks using query params:

/todos?status=pending
/todos?search=meeting

------------------------------------------------------------------------------------------

## Deploying

**Backend** — use Render.com. Push the backend folder to GitHub, connect it to Render, and add `MONGO_URI` in the environment variables.

**Frontend** — use Netlify. Push the frontend folder to GitHub, connect it to Netlify, and add `REACT_APP_API_URL` pointing to your Render backend URL.

----------------------------------------------------------------------------------------------------

 Tech Used

- React
- Node.js and Express
- MongoDB with Mongoose
- Axios for API calls




##### Thank You --------------Give a best Feedback for better improvement +++++++----