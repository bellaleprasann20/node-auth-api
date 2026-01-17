# Node Authentication API

A robust RESTful authentication API built with Node.js featuring JWT tokens, email verification, password reset, and comprehensive security features.

## Features

- User registration with email verification
- Login with JWT tokens
- Password hashing with bcrypt
- Password reset via email
- Token refresh mechanism
- Role-based access control (RBAC)
- Account activation/deactivation
- Rate limiting
- Input validation
- Security headers
- CORS configuration
- API documentation with Swagger

## Technologies Used

- Node.js
- Express.js
- MongoDB with Mongoose
- JWT (jsonwebtoken)
- Bcrypt.js
- Nodemailer
- Express-validator
- Helmet.js
- Express-rate-limit
- Swagger UI Express

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/node-auth-api.git
cd node-auth-api
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file in root:
```
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/auth-api
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRE=7d
JWT_REFRESH_SECRET=your_refresh_token_secret
JWT_REFRESH_EXPIRE=30d

EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_specific_password

CLIENT_URL=http://localhost:3000
```

4. Start the server:
```bash
# Development
npm run dev

# Production
npm start
```

## API Documentation

Access Swagger documentation at: `http://localhost:5000/api-docs`

## API Endpoints

### Authentication

#### Register User
```
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

#### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

#### Verify Email
```
GET /api/auth/verify/:token
```

#### Forgot Password
```
POST /api/auth/forgot-password
Content-Type: application/json

{
  "email": "john@example.com"
}
```

#### Reset Password
```
POST /api/auth/reset-password/:token
Content-Type: application/json

{
  "password": "NewSecurePass123!"
}
```

#### Refresh Token
```
POST /api/auth/refresh-token
Content-Type: application/json

{
  "refreshToken": "your_refresh_token"
}
```

#### Logout
```
POST /api/auth/logout
Authorization: Bearer your_access_token
```

### User Routes (Protected)

#### Get Current User
```
GET /api/users/me
Authorization: Bearer your_access_token
```

#### Update Profile
```
PUT /api/users/profile
Authorization: Bearer your_access_token
Content-Type: application/json

{
  "name": "John Updated",
  "email": "newemail@example.com"
}
```

#### Change Password
```
PUT /api/users/change-password
Authorization: Bearer your_access_token
Content-Type: application/json

{
  "currentPassword": "OldPass123!",
  "newPassword": "NewPass123!"
}
```

## Project Structure

```
node-auth-api/
├── config/
│   ├── db.js
│   └── email.js
├── controllers/
│   ├── authController.js
│   └── userController.js
├── middleware/
│   ├── auth.js
│   ├── errorHandler.js
│   ├── rateLimiter.js
│   └── validator.js
├── models/
│   ├── User.js
│   └── Token.js
├── routes/
│   ├── auth.js
│   └── users.js
├── utils/
│   ├── sendEmail.js
│   ├── generateToken.js
│   └── validation.js
├── .env
├── .gitignore
├── server.js
└── README.md
```

## Security Features

### Password Security
- Minimum 8 characters
- Bcrypt hashing (10 rounds)
- Password strength validation

### Token Security
- JWT with expiration
- HTTP-only cookies option
- Token refresh mechanism
- Token blacklisting on logout

### API Security
- Rate limiting (100 requests/15 min)
- Helmet.js security headers
- CORS configuration
- Input validation
- XSS protection
- NoSQL injection prevention

## Validation Rules

### Registration
- Name: 2-50 characters
- Email: Valid email format
- Password: Min 8 chars, 1 uppercase, 1 lowercase, 1 number

### Password Reset
- Token must be valid
- Token not expired (1 hour)
- New password meets requirements

## Error Handling

API returns consistent error responses:

```json
{
  "success": false,
  "error": "Error message here"
}
```

HTTP Status Codes:
- 200: Success
- 201: Created
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 429: Too Many Requests
- 500: Server Error

## Testing

```bash
# Run tests
npm test

# Run tests with coverage
npm run test:coverage
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| NODE_ENV | Environment (development/production) | Yes |
| PORT | Server port | Yes |
| MONGODB_URI | MongoDB connection string | Yes |
| JWT_SECRET | JWT signing secret | Yes |
| JWT_EXPIRE | JWT expiration time | Yes |
| EMAIL_HOST | SMTP host | Yes |
| EMAIL_USER | Email username | Yes |
| EMAIL_PASS | Email password | Yes |

## Deployment

### Heroku
```bash
heroku create your-app-name
heroku config:set NODE_ENV=production
heroku config:set MONGODB_URI=your_mongodb_uri
git push heroku main
```

### Docker
```bash
docker build -t auth-api .
docker run -p 5000:5000 auth-api
```

## Rate Limiting

- General: 100 requests per 15 minutes
- Auth endpoints: 5 requests per 15 minutes
- Configurable per route

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## License

MIT License

## Support

For issues or questions, please open an issue on GitHub.

---

**Commit Message:** `docs: add complete API documentation for Node auth API`