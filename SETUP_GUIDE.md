# Getting Started with Encra

## Quick Setup Guide

### 1. Install Dependencies

```bash
# Install root dependencies (for running both client and server concurrently)
npm install

# Install server dependencies
cd server
npm install
cd ..

# Install client dependencies
cd client
npm install
cd ..
```

### 2. Configure Environment Variables

**Server** - Copy `.env.example` to `.env`:
```bash
cp server/.env.example server/.env
```

Edit `server/.env`:
```
MONGODB_URI=mongodb://localhost:27017/encra
JWT_SECRET=your_super_secret_jwt_key_change_in_production
JWT_EXPIRY=7d
SOCKET_IO_PORT=3001
API_PORT=3000
NODE_ENV=development
CORS_ORIGIN=http://localhost:5173
```

**Client** - Copy `.env.example` to `.env`:
```bash
cp client/.env.example client/.env
```

Edit `client/.env`:
```
VITE_API_URL=http://localhost:3000
VITE_SOCKET_URL=http://localhost:3001
```

### 3. Set Up MongoDB

```bash
# Option 1: Using Docker
docker run -d -p 27017:27017 --name mongodb mongo:latest

# Option 2: Using local MongoDB installation
# Start MongoDB service on your system
```

### 4. Run the Application

```bash
# From root directory - runs both server and client concurrently
npm run dev

# OR run separately:

# Terminal 1: Server
cd server
npm run dev

# Terminal 2: Client
cd client
npm run dev
```

The application will be available at:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3000
- **Socket.IO**: http://localhost:3001

### 5. Build for Production

```bash
# Build both server and client
npm run build

# OR individually:
cd server && npm run build
cd client && npm run build
```

## Project Structure

```
ENCRA/
├── server/                    # Express backend
│   ├── src/
│   │   ├── config/           # Database configuration
│   │   ├── crypto/           # Encryption utilities
│   │   │   ├── aes.ts       # AES-256-GCM encryption
│   │   │   ├── pqc.ts       # Post-quantum crypto placeholders
│   │   │   └── messageEncryption.ts
│   │   ├── routes/           # API endpoints
│   │   │   ├── auth.ts      # Authentication
│   │   │   ├── messages.ts  # Message operations
│   │   │   └── users.ts     # User management
│   │   ├── sockets/          # Socket.IO handlers
│   │   ├── types/            # TypeScript interfaces
│   │   └── index.ts         # Express server entry point
│   └── package.json
│
├── client/                    # React frontend
│   ├── src/
│   │   ├── components/       # React components
│   │   │   ├── App.tsx      # Main app component
│   │   │   ├── Login.tsx    # Authentication UI
│   │   │   └── Chat.tsx     # Chat interface
│   │   ├── crypto/           # Client-side encryption
│   │   ├── services/         # API and Socket.IO clients
│   │   ├── index.css         # Global styles
│   │   └── main.tsx         # React entry point
│   ├── index.html
│   └── package.json
│
├── README.md                  # Project documentation
└── package.json              # Root package.json
```

## Key Technologies

### Backend
- **Express.js** - Web framework
- **Socket.IO** - Real-time communication
- **MongoDB** - Data persistence
- **TypeScript** - Type safety
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing

### Frontend
- **React 18** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Socket.IO Client** - Real-time messaging
- **Axios** - HTTP client

### Cryptography (Production Implementation TODO)
- **Kyber** - Post-quantum key encapsulation (via liboqs-node)
- **Dilithium** - Post-quantum digital signatures (via liboqs-node)
- **AES-256-GCM** - Symmetric encryption
- **Node.js Crypto** - Supporting utilities

## API Endpoints

### Authentication
- `POST /auth/register` - Register new user
- `POST /auth/login` - User login
- `POST /auth/refresh` - Refresh JWT token

### Messages
- `GET /messages` - Get message history
- `POST /messages` - Send message (HTTP fallback)
- `DELETE /messages/:id` - Delete message

### Users
- `GET /users` - Get all users (for contacts)
- `GET /users/:id` - Get user profile
- `PUT /users/:id` - Update profile

## Socket.IO Events

### Client → Server
- `user:online` - User comes online
- `message:send` - Send encrypted message
- `user:typing` - User typing status

### Server → Client
- `message:received` - New message received
- `user:typing` - Someone typing
- `user:status` - User online/offline status

## Next Steps / TODO

1. **MongoDB Models** - Implement Mongoose schemas for User and Message
2. **Crypto Integration** - Complete post-quantum crypto implementation:
   - Install `liboqs-node` for Kyber and Dilithium
   - Implement key exchange using Kyber
   - Implement signatures using Dilithium
   - Integrate AES-256-GCM for message content
3. **Authentication** - Complete JWT middleware and user verification
4. **Error Handling** - Add comprehensive error handling and logging
5. **Tests** - Add unit and integration tests
6. **UI Polish** - Enhance React components and styling
7. **Deployment** - Set up Docker, CI/CD, and cloud deployment

## Performance Targets

- **Encryption**: 0.5ms for 1KB messages
- **Decryption**: 3ms for 1KB messages
- **End-to-end latency**: <100ms

## Development Notes

### Placeholder Areas (marked with TODO comments)
1. `server/src/routes/auth.ts` - Database queries and password verification
2. `server/src/routes/messages.ts` - Message persistence
3. `server/src/routes/users.ts` - User management
4. `server/src/crypto/pqc.ts` - liboqs-node integration for Kyber/Dilithium
5. `client/src/crypto/messageEncryption.ts` - Full AES-256-GCM implementation
6. `client/src/components/Chat.tsx` - Message encryption before sending

### Current Crypto Status
- ✅ AES-256-GCM utilities available
- ✅ ECDH key exchange available (placeholder for Kyber)
- ⏳ Kyber integration (production TODO)
- ⏳ Dilithium signatures (production TODO)
- ⏳ Full message encryption pipeline

## Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running: `mongo --version`
- Check connection string in `.env` matches your MongoDB setup
- For Docker: `docker ps | grep mongo`

### Port Conflicts
- Server API: 3000
- Socket.IO: 3001
- Client Dev: 5173

If ports are in use, update in `.env` and `vite.config.ts`

### Dependencies Installation
```bash
# Clear npm cache if having issues
npm cache clean --force

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

## Security Notes

- **TODO**: Implement HTTPS in production
- **TODO**: Add rate limiting for API endpoints
- **TODO**: Implement CSRF protection
- **TODO**: Add input validation and sanitization
- **TODO**: Store private keys encrypted at rest
- **TODO**: Implement key rotation strategy

## References

- [Kyber PQC](https://pq-crystals.org/kyber/)
- [Dilithium Signatures](https://pq-crystals.org/dilithium/)
- [Node.js Crypto](https://nodejs.org/api/crypto.html)
- [Socket.IO Documentation](https://socket.io/docs/)
- [React Documentation](https://react.dev/)
