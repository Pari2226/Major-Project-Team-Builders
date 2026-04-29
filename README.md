# Team Builders

Team Builders is a full-stack MERN (MongoDB, Express, React, Node.js) platform designed to help users find teammates, form teams, and discover collaborators through intelligent recommendations powered by machine learning. The platform streamlines team formation for projects and enables users to build their professional networks.

## 🎯 Features

- **User Authentication & Profiles**: Secure authentication via Clerk with comprehensive user profiles including skills and preferences
- **Team Management**: Create, manage, and search teams with detailed project information
- **Teammate Discovery**: Browse and find potential teammates based on skills and interests
- **Smart Recommendations**: ML-powered recommendation engine that suggests teammates based on skill matching using TF-IDF and cosine similarity
- **Real-time Collaboration**: Socket.io integration for real-time team updates and communication
- **Responsive Design**: Modern UI with Tailwind CSS and Framer Motion animations
- **Theme Support**: Dark/light theme toggle for better user experience

## 📋 Tech Stack

### Frontend (Client)
- **React 19** with Vite
- **Tailwind CSS** for styling
- **Framer Motion** for animations
- **Clerk** for authentication
- **Axios** for API calls
- **React Router** for navigation
- **React Icons** for UI components

### Backend (Server)
- **Express.js** for REST API
- **MongoDB & Mongoose** for database
- **Node.js** runtime
- **Clerk** authentication middleware
- **Socket.io** for real-time features
- **CORS** for cross-origin requests

### Machine Learning Service
- **Flask** web framework
- **Scikit-learn** for ML algorithms
- **Pandas** for data processing
- **NumPy** for numerical operations

## 📁 Project Structure

```
.
├── client/                          # React frontend application
│   ├── src/
│   │   ├── components/
│   │   │   ├── layout/             # Layout components (Navbar, Footer, etc)
│   │   │   └── ui/                 # Reusable UI components
│   │   ├── pages/                  # Page components
│   │   ├── services/               # API service layer
│   │   ├── context/                # React Context (Theme, Toast)
│   │   ├── utils/                  # Utility functions
│   │   └── data/                   # Mock data
│   ├── package.json
│   └── vite.config.js
│
├── server/                          # Express backend application
│   ├── src/
│   │   ├── controllers/            # Request handlers
│   │   ├── models/                 # Mongoose schemas (User, Team, Project)
│   │   ├── routes/                 # API routes
│   │   ├── middleware/             # Custom middleware
│   │   ├── config/                 # Database and Socket configuration
│   │   ├── utils/                  # Utility functions
│   │   └── app.js                  # Express app setup
│   ├── package.json
│   └── server.js                   # Entry point
│
└── ml-service/                      # Flask ML recommendation service
    ├── app.py                       # Flask app and endpoints
    ├── requirements.txt
    └── data/
        └── recommendation_data.csv  # Training data for recommendations
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- Python (v3.8 or higher)
- MongoDB instance running locally or remote connection string
- Clerk account and API keys

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Pari2226/Major-Project-Team-Builders.git
   cd "Team Builders"
   ```

2. **Install all dependencies**
   ```bash
   npm install
   ```
   This installs dependencies for all workspaces (client, server, ml-service)

3. **Set up environment variables**

   **Client** (`client/.env`):
   ```env
   VITE_CLERK_PUBLISHABLE_KEY=your_publishable_key
   VITE_CLERK_FRONTEND_API=https://your-clerk-instance.clerk.accounts.dev
   VITE_API_URL=http://localhost:3000
   ```

   **Server** (`server/.env`):
   ```env
   PORT=3000
   MONGODB_URI=mongodb://localhost:27017/team-builders
   CLERK_SECRET_KEY=your_secret_key
   CLERK_API_URL=https://api.clerk.com
   CLERK_JWKS_URL=https://your-clerk-instance.clerk.accounts.dev/.well-known/jwks.json
   CLERK_JWT_PUBLIC_KEY=your_jwt_public_key
   CLIENT_URL=http://localhost:5173
   ML_SERVICE_URL=http://localhost:5001
   ```

   **ML Service** (`ml-service/.env`):
   ```env
   FLASK_ENV=development
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```
   This starts:
   - Client: http://localhost:5173
   - Server: http://localhost:3000
   - ML Service: http://localhost:5001

## 📚 API Endpoints

### Authentication (`/api/auth`)
- `POST /login` - User login
- `POST /signup` - User registration
- `GET /me` - Get current authenticated user

### Users (`/api/users`)
- `GET /` - Get all users
- `GET /:id` - Get user by ID
- `PUT /:id` - Update user profile
- `GET /:id/teams` - Get user's teams

### Teams (`/api/teams`)
- `GET /` - Get all teams
- `GET /:id` - Get team by ID
- `POST /` - Create new team
- `PUT /:id` - Update team
- `DELETE /:id` - Delete team
- `POST /:id/join` - Join a team

### Recommendations (`/api/recommendations`)
- `POST /recommend` - Get teammate recommendations based on skills

### Health Checks
- `GET /api/health` - Server health check
- `GET /health` - ML service health check

## 🧠 Machine Learning Engine

The ML recommendation system uses:
- **TF-IDF Vectorization**: Converts user skills into numerical vectors
- **Cosine Similarity**: Computes similarity between skill sets
- **Top-5 Ranking**: Returns the 5 most similar teammates

The engine analyzes skills and returns ranked recommendations with match scores.

## 🔐 Authentication Flow

1. User signs up/logs in via Clerk UI components
2. Clerk issues JWT token
3. Token is sent with API requests
4. Express middleware validates token via Clerk
5. Authenticated user data synced to MongoDB via `/api/auth/me`
6. Protected routes checked against session state (no separate JWT validation needed)

## 🎨 Frontend Pages

- **Home** - Landing page with platform overview
- **Login/Signup** - Authentication pages with Clerk components
- **Dashboard** - User dashboard with team overview
- **Find Teammates** - Discover and search for potential teammates
- **Teams** - Browse all teams or user's teams
- **Create Team** - Form creation with skill requirements
- **Profile** - User profile management and editing
- **Not Found** - 404 error page

## 📦 Dependencies Summary

**Client**: React, Vite, Tailwind CSS, Framer Motion, Clerk, Axios, React Router
**Server**: Express, Mongoose, Clerk Middleware, Socket.io, CORS
**ML Service**: Flask, Scikit-learn, Pandas, NumPy

## 🛠️ Development

- **Frontend**: React components with Tailwind CSS styling
- **Backend**: RESTful API with Express and MongoDB
- **Real-time**: Socket.io for live updates
- **Styling**: Tailwind CSS utility classes and custom configurations
- **Animations**: Framer Motion for smooth page transitions

## 🚦 Running Services

Start all services concurrently:
```bash
npm run dev
```

Or run individually:
```bash
# Terminal 1: Client
npm run dev --workspace client

# Terminal 2: Server
npm run dev --workspace server

# Terminal 3: ML Service
npm run dev --workspace ml-service
```

## 📝 Environment Variables

See the `.env.example` files in each directory for reference:
- `client/.env.example`
- `server/.env.example`
- `ml-service/.env.example`

## 🤝 Contributing

1. Create a new branch for your feature
2. Make your changes
3. Commit with clear messages
4. Push to the remote repository
5. Create a pull request

## 📄 License

This project is part of ICETEMS 2026 conference proceedings.

## 👥 Authors

Team Builders Development Team - Major Project 2026
