# Campus Flow

Campus Flow is a campus management system with dashboards for students, teachers, and administrators.

| Role | What you can do |
| --- | --- |
| Student | View tasks and campus events, and track your progress. |
| Teacher | Manage classes, create tasks, and grade submissions. |
| Administrator | Manage users, classes, events, and data uploads. |

## Tech stack

- **Frontend:** HTML, CSS, and JavaScript
- **Backend:** Node.js, Express, and MongoDB (via Mongoose)
- **Authentication:** JSON Web Tokens (JWT)

## Run locally

1. Install Node.js with npm and make sure you have access to a MongoDB database for development.
2. Clone the repository and install the backend dependencies.

   ```sh
   git clone https://github.com/Arya101005/Campus_Flow.git
   cd Campus_Flow/backend
   npm ci
   ```

3. In your local copy of [`backend/config.js`](backend/config.js), set `MONGODB_URI` to your development database and set your own `JWT_SECRET`. Keep those values out of commits.
4. From `backend/`, start the server.

   ```sh
   npm start
   ```

5. Open [http://localhost:5000](http://localhost:5000) using the default port. Express serves the interface from [`frontend/`](frontend/). Sign in with an account for your role in the configured database.

## Deployment with efficent workflow.

- **Frontend:** Vercel (static files from `frontend/`)
- **Backend:** Render or Railway (Node.js server from `backend/`)
- **Database:** MongoDB Atlas
