# Kisaan Mitra - AI-Powered Crop Recommendation System

🌱 **Your Smart Farming Companion**

Kisaan Mitra is a comprehensive mobile application designed to help farmers make informed decisions about crop selection, health diagnosis, and farming practices using AI-powered recommendations. The system consists of a React Native mobile frontend and a FastAPI backend with AI/ML capabilities.

## 🎯 Features

### Core Features
- **AI-Powered Crop Recommendations**: Get personalized crop suggestions based on soil type, weather conditions, and location
- **Crop Health Analysis**: Upload images to detect diseases and get treatment recommendations
- **Weather Integration**: Real-time weather data and forecasts for farming decisions
- **Market Prices**: Current crop prices and market trends
- **AI Chat Assistant**: Get farming advice from an intelligent chatbot
- **Multilingual Support**: Available in English and Hindi (extensible to more languages)
- **Offline-First**: Works without internet with local data storage

### Technical Features
- **Authentication**: JWT-based auth with Google OAuth integration
- **Real-time Data**: Live weather and market price updates
- **Image Processing**: Computer vision for crop disease detection
- **Voice Support**: Speech-to-text for accessibility
- **Push Notifications**: Weather alerts and farming reminders

## 🏗️ Architecture

### Frontend (React Native + Expo)
- **Framework**: React Native with Expo
- **Navigation**: Expo Router (file-based routing)
- **State Management**: React Context API
- **Internationalization**: react-i18next
- **Storage**: AsyncStorage for offline data

### Backend (FastAPI)
- **Framework**: FastAPI (Python async web framework)
- **Database**: PostgreSQL (production) / SQLite (development)
- **AI/ML**: Gemini 2.5 Pro, TensorFlow, PyTorch, OpenCV
- **APIs**: OpenWeather, SoilGrids, Google Auth, Google Speech-to-Text
- **Caching**: Redis
- **Authentication**: JWT with Google OAuth

## 🚀 Getting Started

### Prerequisites
- **Frontend**: Node.js (v16+), npm/yarn, Expo CLI
- **Backend**: Python 3.11+, PostgreSQL (optional for development)
- **Mobile Development**: Android Studio (Android) or Xcode (iOS)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd kisaan-mitra
   ```

2. **Backend Setup**
   ```bash
   cd backend
   
   # Create virtual environment
   python -m venv venv
   
   # Activate (Windows)
   venv\Scripts\activate
   
   # Activate (Linux/Mac)
   source venv/bin/activate
   
   # Install dependencies
   pip install -r requirements.txt
   
   # Copy environment file
   cp .env.example .env
   
   # Edit .env with your API keys and database credentials
   # For development, you can use SQLite (no additional setup needed)
   
   # Run database migrations
   python -m alembic upgrade head
   
   # Start the backend server
   uvicorn main:app --reload --port 8000
   ```

3. **Frontend Setup**
   ```bash
   cd ../frontend
   
   # Install dependencies
   npm install
   
   # Start Expo development server
   npm start
   ```

4. **Run the Mobile App**
   ```bash
   # In a new terminal, from frontend directory
   
   # For Android
   npm run android
   
   # For iOS
   npm run ios
   
   # For Web (testing)
   npm run web
   ```

## 📱 API Endpoints

The backend provides RESTful APIs accessible at `http://localhost:8000` (development):

### Authentication
- `POST /api/v1/auth/register` - User registration
- `POST /api/v1/auth/login` - User login
- `POST /api/v1/auth/google` - Google OAuth login

### Crop Management
- `POST /api/v1/crops/recommend` - Get AI-powered crop recommendations
- `GET /api/v1/crops/history` - Get recommendation history

### Health Analysis
- `POST /api/v1/health/analyze` - Analyze crop images for diseases
- `GET /api/v1/health/diseases` - Get disease database

### AI Chat
- `POST /api/v1/chat/message` - Send message to AI assistant
- `POST /api/v1/chat/voice` - Voice message processing

### Market Data
- `GET /api/v1/market/prices` - Get current market prices
- `GET /api/v1/market/trends` - Get price trends

### Weather
- `GET /api/v1/weather/current` - Current weather data
- `GET /api/v1/weather/forecast` - Weather forecast
- `GET /api/v1/weather/soil` - Soil data

### User Management
- `GET /api/v1/users/profile` - Get user profile
- `PUT /api/v1/users/profile` - Update user profile

## 🗂️ Project Structure

```
kisaan-mitra/
├── frontend/                    # React Native app
│   ├── app/                     # App screens and navigation
│   ├── components/              # Reusable UI components
│   ├── constants/               # App configuration
│   ├── contexts/                # React contexts
│   ├── hooks/                   # Custom React hooks
│   ├── locales/                 # Translation files
│   ├── services/                # API services
│   └── assets/                  # Images and fonts
├── backend/                     # FastAPI backend
│   ├── app/                     # Application code
│   │   ├── api/                 # API routes
│   │   ├── core/                # Core functionality
│   │   ├── models/              # Database models
│   │   ├── schemas/             # Pydantic schemas
│   │   └── services/            # Business logic
│   ├── tests/                   # Test files
│   ├── uploads/                 # File uploads
│   ├── alembic/                 # Database migrations
│   └── requirements.txt         # Python dependencies
├── .gitignore                   # Git ignore rules
└── README.md                    # This file
```

## 🔧 Configuration

### Backend Environment Variables
Create a `.env` file in the backend directory with:
```env
# Database
DATABASE_URL=sqlite:///./kisaan_mitra.db  # For development
# DATABASE_URL=postgresql://user:pass@host:port/db  # For production

# Security
SECRET_KEY=your-secret-key-here
JWT_SECRET_KEY=your-jwt-secret-here

# APIs
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GEMINI_API_KEY=your-gemini-api-key
OPENWEATHER_API_KEY=your-openweather-api-key

# Redis (optional)
REDIS_URL=redis://localhost:6379
```

### Frontend Configuration
The frontend configuration is in `frontend/constants/app-config.ts`:
```typescript
export const AppConfig = {
  name: 'Kisaan Mitra',
  version: '1.0.0',
  apiBaseUrl: 'http://localhost:8000/api/v1',  // Change for production
  supportedLanguages: ['en', 'hi'],
  defaultLanguage: 'en',
};
```

## 🧪 Testing

### Backend Testing
```bash
cd backend

# Run all tests
pytest

# Run with coverage
pytest --cov=app

# Run specific tests
pytest tests/test_auth.py
```

### Frontend Testing
```bash
cd frontend

# Run tests
npm test
```

## 🚀 Deployment

### Backend Deployment
1. Set up PostgreSQL database
2. Configure environment variables for production
3. Set up Redis for caching
4. Use a production ASGI server (e.g., Gunicorn + Uvicorn)
5. Set up reverse proxy (Nginx)
6. Enable HTTPS

### Frontend Deployment
1. Build the app for production
2. Submit to app stores (Google Play, App Store)
3. Configure API endpoints for production backend

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow the existing code style
- Write tests for new features
- Update documentation as needed
- Ensure cross-platform compatibility

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: Check the API docs at `/docs` when backend is running
- **Issues**: Create an issue on GitHub
- **Email**: support@kisaanmitra.com

## 🙏 Acknowledgments

- Built for Indian farmers with ❤️
- Powered by AI/ML for smarter agriculture
- React Native and FastAPI communities
- Open source contributors

---

**Made with 🌱 for farmers, by developers who care about agriculture**