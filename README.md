# Eventify - Web Platform for Event Management

A full-stack web application for managing events with role-based access control, payment processing, and a custom workflow engine.

## 🚀 Project Structure

```
Eventify/
├── backend/          # Node.js + Express + MongoDB Backend
│   ├── src/
│   │   ├── config/      # Database configuration
│   │   ├── models/      # MongoDB models
│   │   ├── controllers/ # Business logic
│   │   ├── routes/      # API routes
│   │   ├── middleware/  # Authentication & authorization
│   │   └── workflow/    # Custom workflow engine
│   ├── server.js
│   └── package.json
│
└── frontend/        # Flutter Web Frontend
    └── lib/
        ├── config/      # API configuration
        ├── models/      # Data models
        ├── providers/   # State management
        ├── screens/     # UI screens
        ├── widgets/     # Reusable widgets
        └── utils/       # Utilities
```

## 📋 Features

### User Roles
- **Simple User**: Browse events, register, and make payments
- **Event Creator**: Create and manage events, submit for validation
- **Admin**: Validate events, publish events, manage users and payments

### Event Workflow
- **Draft** → **Pending** → **Validated** → **Published** → **Cancelled**
- Custom workflow engine with state transitions
- Workflow logging for audit trail

### Payment Integration
- Stripe integration (test mode)
- Payment tracking and management
- Registration linked to payments

## 🛠️ Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB + Mongoose
- JWT Authentication
- Bcrypt password hashing
- Stripe (test mode)
- CORS enabled
- MVC architecture

### Frontend
- Flutter 3+
- Flutter Web
- Provider for state management
- Material 3 design
- HTTP for API calls
- Shared Preferences for local storage

## 📦 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (running locally or MongoDB Atlas)
- Flutter SDK (v3.0 or higher)
- Stripe account (for test keys)

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` file with your configuration:
   ```env
   PORT=5000
   NODE_ENV=development
   MONGODB_URI=mongodb://localhost:27017/eventify
   JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
   STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key_here
   STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key_here
   FRONTEND_URL=http://localhost:8080
   ```

4. **Start MongoDB**
   - Local: Make sure MongoDB is running on your machine
   - MongoDB Atlas: Use your connection string in `MONGODB_URI`

5. **Run the backend server**
   ```bash
   # Development mode (with nodemon)
   npm run dev
   
   # Production mode
   npm start
   ```

   The backend will run on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Update API configuration**
   Edit `lib/config/api.dart` and update the `baseUrl` if your backend is running on a different port:
   ```dart
   static const String baseUrl = 'http://localhost:5000/api';
   ```

4. **Run Flutter Web**
   ```bash
   flutter run -d chrome
   # or
   flutter run -d web-server --web-port=8080
   ```

   The frontend will run on `http://localhost:8080` (or the port you specify)

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get current user profile

### Events
- `GET /api/events` - Get all published events (public)
- `GET /api/events/:id` - Get event by ID
- `POST /api/events` - Create event (creator)
- `PUT /api/events/:id` - Update event (creator)
- `DELETE /api/events/:id` - Delete event (creator/admin)
- `POST /api/events/:id/register` - Register for event (user)
- `GET /api/events/my/events` - Get my events (creator)
- `GET /api/events/admin/pending` - Get pending events (admin)

### Workflow
- `POST /api/events/:id/submit` - Submit event for validation (creator)
- `POST /api/events/:id/validate` - Validate event (admin)
- `POST /api/events/:id/publish` - Publish event (admin)
- `POST /api/events/:id/reject` - Reject event (admin)
- `POST /api/events/:id/cancel` - Cancel event (admin)

### Payments
- `POST /api/payment/checkout` - Create checkout session
- `POST /api/payment/confirm` - Confirm payment
- `GET /api/payment/my` - Get my payments
- `GET /api/payment/all` - Get all payments (admin)

### Users (Admin only)
- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get user by ID
- `PUT /api/users/:id/role` - Update user role
- `DELETE /api/users/:id` - Delete user

## 🎯 Usage Guide

### Creating an Admin User

To create an admin user, you can either:

1. **Use MongoDB directly:**
   ```javascript
   // In MongoDB shell or Compass
   db.users.updateOne(
     { email: "admin@example.com" },
     { $set: { role: "admin" } }
   )
   ```

2. **Register as event_creator and update via admin panel** (if you have another admin)

### Event Workflow

1. **Event Creator:**
   - Create event (status: `draft`)
   - Edit event details
   - Submit for validation (status: `pending`)

2. **Admin:**
   - Review pending events
   - Validate event (status: `validated`)
   - Publish event (status: `published`)
   - Or reject event (status: `draft`)

3. **Users:**
   - Browse published events
   - Register for events
   - Make payments (if event has price > 0)

### Stripe Test Mode

For testing payments, use Stripe test cards:
- Success: `4242 4242 4242 4242`
- Decline: `4000 0000 0000 0002`
- Any future expiry date and any CVC

## 🐛 Troubleshooting

### Backend Issues

1. **MongoDB Connection Error**
   - Ensure MongoDB is running
   - Check `MONGODB_URI` in `.env` file
   - Verify network connectivity

2. **Port Already in Use**
   - Change `PORT` in `.env` file
   - Or kill the process using the port

3. **JWT Errors**
   - Ensure `JWT_SECRET` is set in `.env`
   - Clear browser storage if token issues persist

### Frontend Issues

1. **API Connection Error**
   - Verify backend is running
   - Check `baseUrl` in `lib/config/api.dart`
   - Check CORS settings in backend

2. **Flutter Web Build Issues**
   ```bash
   flutter clean
   flutter pub get
   flutter run -d chrome
   ```

3. **State Not Updating**
   - Check Provider setup in `main.dart`
   - Verify `notifyListeners()` is called in providers

## 📝 Development Notes

### Code Style
- Backend: ES6+ JavaScript, async/await pattern
- Frontend: Flutter best practices, Material 3 design
- All code is well-commented for maintainability

### Security Considerations
- Passwords are hashed using bcrypt
- JWT tokens expire after 7 days
- Role-based access control on all protected routes
- Input validation on both frontend and backend

### Future Enhancements
- Email notifications
- Event search and filtering
- User profiles and avatars
- Event categories and tags
- Real-time updates with WebSockets
- Mobile app versions (iOS/Android)

## 📄 License

This project is open source and available for educational purposes.

## 👥 Support

For issues or questions, please check:
1. Backend logs in terminal
2. Browser console for frontend errors
3. MongoDB connection status
4. Environment variables configuration

---

**Happy Event Managing! 🎉**

