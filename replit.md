# Rebootlife - Mental Health & Addiction Recovery Support App

## Overview

Rebootlife is a comprehensive mental health and addiction recovery support application built with Next.js, Firebase, and AI-powered features. The app provides various tools to help users on their recovery journey including daily check-ins, community support, emergency assistance, and personalized AI guidance.

## Technology Stack

### Frontend
- **Framework:** Next.js 15.3.3 with TypeScript
- **UI Library:** React 18.3.1
- **Styling:** Tailwind CSS with shadcn/ui components
- **AI Features:** Google Genkit AI for personalized support
- **Development Port:** 5000

### Backend API
- **Framework:** Node.js + Express
- **Database:** Firebase Firestore
- **Authentication:** JWT + bcrypt
- **AI Service:** Google Gemini 1.5 Flash
- **Security:** Rate limiting, input validation, CORS
- **Development Port:** 3000

## Key Features

### Core Functionality
- **User Authentication:** Secure signup/login with JWT-based auth
- **Dashboard:** Centralized hub for all recovery tools
- **Daily Check-ins:** Track mood, progress, and triggers
- **Progress Tracking:** Visual charts and weekly summaries
- **Community Forum:** Peer support with AI moderation

### Support Tools
- **AI-Powered Doctor Chat:** 24/7 supportive conversations with safety guards
- **Emergency Support:** Grounding exercises and breathing techniques
- **Quitting Strategies:** Evidence-based recovery methods
- **Remedies & Resources:** Helpful recovery information
- **Depression Support:** Targeted mental health assistance

### AI Capabilities
- Recovery documentation and supportive chat
- Community moderation
- Personalized daily check-in feedback
- Emergency support with crisis detection
- Weekly progress summaries
- Natural remedy recommendations

## Project Structure

```
/
├── src/                       # Next.js Frontend
│   ├── ai/                   # AI flows and Genkit configuration
│   ├── app/                  # Next.js app directory
│   ├── components/           # React components
│   ├── firebase/             # Firebase client configuration
│   └── hooks/                # Custom React hooks
│
├── backend/                   # Express Backend API
│   ├── src/
│   │   ├── config/           # Firebase Admin configuration
│   │   ├── controllers/      # Route controllers
│   │   │   ├── authController.js
│   │   │   ├── doctorController.js
│   │   │   └── sessionController.js
│   │   ├── middleware/       # Express middleware
│   │   │   ├── auth.js       # JWT authentication
│   │   │   ├── rateLimiter.js # Rate limiting
│   │   │   └── validator.js   # Input validation
│   │   ├── routes/           # API routes
│   │   │   ├── authRoutes.js
│   │   │   ├── doctorRoutes.js
│   │   │   └── sessionRoutes.js
│   │   ├── services/         # Business logic
│   │   │   └── aiService.js  # Gemini AI integration
│   │   └── server.js         # Express server entry point
│   ├── .env.example          # Environment variables template
│   ├── package.json
│   └── README.md             # Backend documentation
│
├── package.json              # Frontend dependencies
└── replit.md                 # This file
```

## Development

### Running the Frontend
The Next.js frontend is configured to run on port 5000:
```bash
npm run dev
```

### Running the Backend API
The Express backend runs on port 3000:
```bash
cd backend
npm install
npm start
```

### Backend Setup Requirements
Before running the backend, create a `.env` file in the `backend/` directory with:

```env
PORT=3000
GEMINI_API_KEY=your_gemini_api_key
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_PRIVATE_KEY="your_private_key"
FIREBASE_CLIENT_EMAIL=your_client_email
JWT_SECRET=your_secret_key
```

See `backend/README.md` for detailed setup instructions.

## Backend API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login

### AI Doctor Chat
- `POST /api/doctor/chat` - Send message to AI doctor
  - Safety guards for emergency situations
  - Crisis keyword detection
  - Natural remedy extraction

### Session Management
- `GET /api/sessions/:userId` - Get user chat history
- `POST /api/sessions/save` - Save chat session

## Security Features

### Rate Limiting
- General API: 60 requests/minute
- Chat endpoints: 20 requests/minute
- Auth endpoints: 10 requests/15 minutes

### Safety Guards
- **Emergency Detection:** Automatic detection of emergency keywords (chest pain, can't breathe, etc.)
- **Crisis Prevention:** Harmful content detection (suicide, self-harm) with immediate crisis helpline response
- **Risk Assessment:** Low/medium/high risk level for each interaction
- **Input Validation:** All inputs validated and sanitized

## Firebase Configuration

### Frontend (Client SDK)
- **Authentication:** User signup, login, and password reset
- **Firestore:** Real-time data synchronization
- **Firebase Rules:** Security rules defined in `firestore.rules`

### Backend (Admin SDK)
- **Firestore Collections:**
  - `users` - User profiles and credentials
  - `sessions` - Chat session metadata
  - `messages` - Chat message history with AI responses

## Environment Variables

### Frontend (Replit Secrets)
- Firebase client configuration keys
- Google AI API keys for Genkit features

### Backend (`backend/.env`)
- `GEMINI_API_KEY` - Google Gemini API key
- `FIREBASE_PROJECT_ID` - Firebase project ID
- `FIREBASE_PRIVATE_KEY` - Firebase Admin private key
- `FIREBASE_CLIENT_EMAIL` - Firebase Admin client email
- `JWT_SECRET` - Secret for JWT token signing

## Deployment

### Frontend Deployment
This application is configured for deployment on Replit:
- Listen on `0.0.0.0:5000` for Replit's proxy
- Allow cross-origin requests for iframe embedding
- Use Turbopack for faster development builds
- Deployment target: Autoscale

### Backend Deployment
The Express backend can be deployed:
- As a separate service on Replit
- On any Node.js hosting platform
- Configured to run on port 3000 (localhost)

## Recent Changes

- **November 19, 2025:** 
  - Imported frontend from GitHub and set up for Replit environment
  - Configured Next.js to run on port 5000
  - Set up development workflow for frontend
  - Updated configuration to work with Replit's proxy system
  - **Created complete Express backend API**
    - REST API with authentication, AI doctor chat, and session management
    - Integrated Google Gemini 1.5 Flash for AI responses
    - Firebase Firestore for data persistence
    - Comprehensive security with rate limiting and validation
    - Safety guards for emergency and crisis situations

## Getting Started

1. **Frontend:**
   - Already running on port 5000 via the "Start application" workflow
   - Access the UI through the Replit webview

2. **Backend API:**
   - Navigate to `backend/` directory
   - Copy `.env.example` to `.env`
   - Add your Gemini API key and Firebase credentials
   - Run `npm install` then `npm start`
   - API will be available at `http://localhost:3000`

3. **Get API Keys:**
   - **Gemini:** Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - **Firebase:** Get credentials from [Firebase Console](https://console.firebase.google.com/) → Project Settings → Service Accounts

For detailed backend setup instructions, see `backend/README.md`.

## Notes

- The app includes AI-powered features that require API keys
- Backend implements comprehensive safety guards for medical advice
- Emergency keywords trigger immediate crisis helpline responses
- All user data is stored securely in Firebase Firestore
- Rate limiting prevents API abuse
- Input validation ensures data integrity

---

*Last updated: November 19, 2025*
