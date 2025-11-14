# Vogue Vista 👗✨

Revolutionizing outfit selection with AI-powered recommendations based on weather, occasion, and personal style.

## 🚀 Features

- **AI-Powered Outfit Recommendations**: Get personalized suggestions using OpenAI GPT
- **Weather Integration**: Real-time weather data influences outfit choices
- **Wardrobe Management**: Add and organize your clothing items
- **Occasion-Based Styling**: Different recommendations for casual, office, party, etc.
- **Sustainability Scoring**: Encourages reusing existing wardrobe items
- **Modern UI**: Clean, responsive design with Tailwind CSS

## 🛠️ Tech Stack

**Frontend:**
- React 18 with Vite
- Tailwind CSS for styling
- React Router for navigation
- Axios for API calls

**Backend:**
- Node.js with Express
- MongoDB with Mongoose
- JWT authentication
- OpenAI API integration
- OpenWeatherMap API

## 📋 Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or MongoDB Atlas)
- OpenAI API key
- OpenWeatherMap API key (optional)

## 🔧 Installation & Setup

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd smart-fashion-app
```

### 2. Backend Setup
```bash
cd backend
npm install
cp .env.example .env
```

Edit `.env` file with your credentials:
```env
PORT=4000
MONGO_URI=mongodb://localhost:27017/smart-fashion
JWT_SECRET=your_jwt_secret_key
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4o-mini
OPENWEATHER_API_KEY=your_weather_api_key
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
```

### 4. Start the Application

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

The application will be available at:
- Frontend: http://localhost:5173
- Backend API: http://localhost:4000

## 📱 Usage

1. **Sign Up/Sign In**: Create an account or log in
2. **Add Wardrobe Items**: Go to Wardrobe page and add your clothing items
3. **Get Recommendations**: Visit Dashboard, select occasion and location
4. **View Outfit**: Get AI-powered outfit suggestions with styling tips

## 🔑 API Endpoints

### Authentication
- `POST /api/auth/signup` - Create new account
- `POST /api/auth/signin` - User login

### Wardrobe
- `GET /api/wardrobe` - Get user's wardrobe items
- `POST /api/wardrobe` - Add new wardrobe item

### Outfits
- `POST /api/outfit/generate` - Generate AI outfit recommendation

## 🌟 Key Features Explained

### AI Outfit Generation
The app uses OpenAI's GPT model to analyze:
- Your wardrobe items
- Current weather conditions
- Occasion type
- Personal style preferences

### Weather Integration
Real-time weather data ensures your outfits are appropriate for current conditions.

### Sustainability Focus
The app encourages using existing wardrobe items and provides sustainability scores.

## 🚀 Deployment Options

### AWS Deployment
- **Frontend**: AWS Amplify or S3 + CloudFront
- **Backend**: AWS EC2 or AWS Lambda
- **Database**: MongoDB Atlas
- **API**: AWS API Gateway

### Other Options
- Vercel (Frontend) + Railway (Backend)
- Netlify (Frontend) + Heroku (Backend)

## 🔮 Future Enhancements

- [ ] AR try-on visualization
- [ ] Social outfit sharing
- [ ] Voice assistant integration
- [ ] Advanced style learning
- [ ] Shopping recommendations
- [ ] Outfit history tracking

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Troubleshooting

### Common Issues

**MongoDB Connection Error:**
- Ensure MongoDB is running locally or check your Atlas connection string

**OpenAI API Error:**
- Verify your API key is valid and has sufficient credits

**Frontend Build Issues:**
- Clear node_modules and reinstall: `rm -rf node_modules && npm install`

**CORS Issues:**
- Ensure backend CORS is configured for your frontend URL

## 📞 Support

For issues and questions, please create an issue in the repository.

---

Made with ❤️ for sustainable fashion choices