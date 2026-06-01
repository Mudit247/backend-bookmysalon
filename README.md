# Salon Booking Backend

Express.js based API for salon booking system.

## Project Structure

```
src/
├── server.js          # Main entry point
├── config/            # Configuration files (database, etc.)
├── controllers/       # Request handlers
├── models/            # Database models
├── routes/            # API routes
├── middleware/        # Custom middleware
└── utils/             # Utility functions
```

## Installation

```bash
npm install
```

## Environment Variables

Create a `.env` file with the following variables:

```
PORT=5000
NODE_ENV=development
DATABASE_URL=mongodb://localhost:27017/salon-booking
JWT_SECRET=your_jwt_secret_key_here
```

## Scripts

- `npm start` - Start the production server
- `npm run dev` - Start the development server with auto-reload (requires nodemon)

## Running the Server

```bash
npm run dev
```

The server will start on http://localhost:5000

## Dependencies

- **express** - Web framework
- **cors** - Handle cross-origin requests
- **dotenv** - Environment variables
- **mongoose** - MongoDB ODM
- **bcryptjs** - Password hashing
- **jsonwebtoken** - JWT authentication
