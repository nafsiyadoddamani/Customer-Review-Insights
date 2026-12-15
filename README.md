# Customer Review Insights 🎯
## 🚀 About The Project

Customer Review Insights is a full-stack web application designed to analyze customer feedback and transform reviews into meaningful business insights.

The platform helps businesses understand customer opinions through sentiment analysis, emotion detection, review monitoring, and interactive data visualization.

It aims to make customer feedback easier to understand and help businesses improve customer satisfaction.

## 🎯 Problem Statement

Businesses receive a large number of customer reviews across different platforms. Manually analyzing these reviews is time-consuming and makes it difficult to identify customer opinions, emotions, and common complaints.

This project aims to simplify customer feedback analysis by providing an interactive platform that helps identify sentiment, detect emotions, monitor feedback, and generate useful business insights.

## 🎯 Project Objectives

- Analyze customer reviews and identify sentiment.
- Detect emotions such as joy, frustration, anger, and satisfaction.
- Support English, Hindi, Urdu, and Hinglish review processing.
- Monitor customer feedback in real time.
- Visualize review trends using interactive charts.
- Compare competitors and identify product insights.
- Detect spam reviews using rule-based filtering.
- Generate recommendations to support better business decisions.
- Estimate future customer complaint trends.

- ## ✨ Key Features

### 📊 Interactive Dashboard
- Displays total customer reviews.
- Shows positive, negative, and neutral sentiment.
- Visualizes customer feedback using charts.

### 😊 Sentiment Analysis
- Identifies positive, negative, and neutral reviews.
- Provides sentiment-based insights.

### ❤️ Emotion Detection
- Detects emotions such as joy, anger, frustration, and satisfaction.

### 🌐 Multilingual Processing
- Supports basic English, Hindi, Urdu, and Hinglish text processing.

### 📈 Trend Analysis
- Displays sentiment trends and common keywords.

### 🔍 Competitor Comparison
- Provides competitor comparison and product insights.

### 💡 Smart Recommendations
- Generates suggestions for business improvement.

### 🎤 Voice Review Interface
- Provides a voice review analysis interface.

### 🛡️ Spam Detection
- Uses rule-based techniques to identify potentially spam reviews.

### ⚠️ Risk Prediction
- Estimates complaint trends and risk levels.

- ## 🛠️ Technologies Used

### Frontend
- React.js
- Vite
- Tailwind CSS
- Recharts

### Backend
- Node.js
- Express.js
- Socket.IO

### Libraries & Tools
- Axios
- React Hot Toast
- JavaScript

### AI Integration
- Hugging Face Inference API
- Rule-Based Analysis

- ## 🏗️ System Architecture

The application follows a frontend-backend architecture.

### Architecture Flow

User
  ↓
React Frontend
  ↓
Express.js Backend
  ↓
Review Processing
  ↓
Sentiment & Emotion Analysis
  ↓
AI-Assisted Analysis / Rule-Based Fallback
  ↓
Analytics & Business Insights
  ↓
Interactive Dashboard

### Main Components

- **Frontend:** Displays dashboards, review feeds and analysis results.
- **Backend:** Handles API requests and review processing.
- **Socket.IO:** Supports real-time communication.
- **AI Analyzer:** Performs AI-assisted review analysis.
- **Rule-Based Analyzer:** Provides fallback analysis.
- **Analytics:** Presents customer insights through charts.

- ## ⚙️ How It Works

1. User submits a customer review.
2. Backend receives the review through an API.
3. The system processes the review text.
4. Spam detection checks potentially unwanted reviews.
5. AI-assisted or rule-based analysis processes the feedback.
6. Sentiment and emotions are identified.
7. Analysis results are generated.
8. The frontend displays insights through interactive dashboards.

## 📂 Project Structure

```text
Customer-Review-Insights/
│
├── backend/
│   ├── data/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── server.js
│   ├── socket.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   │
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── .gitignore
└── README.md

Folder Description
- backend/routes: Handles API endpoints.
- backend/services: Contains analysis services.
- backend/utils: Contains processing and analysis utilities.
- frontend/components: Contains reusable UI components.
- frontend/context: Manages application context and socket communication.
- frontend/pages: Contains application pages.


**Your task:** Paste this below How It Works.

Reply **Done** when finished. We'll add installation instructions next. 🚀

## 💻 Installation & Setup

### Prerequisites
- Node.js
- npm
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone https://github.com/nafsiyadoddamani/Customer-Review-Insights.git

Step 2: Open Project Folder
cd Customer-Review-Insights

Step 3: Install Backend Dependencies
cd backend
npm install

Step 4: Configure Environment Variables
Create a .env file inside the backend folder.

Use the following configuration
HUGGINGFACE_API_KEY=your_huggingface_key
PORT=5000
AMAZON_API_KEY=your_amazon_key
FLIPKART_API_KEY=your_flipkart_key

Step 5: Start Backend
npm run dev

Step 6: Install Frontend Dependencies
Open a new terminal:
cd frontend
npm install

Step 7: Start Frontend
npm run dev
Open the local URL:

http://localhost:3000

**Your task:** Paste this below Project Structure.

Reply **Done** when finished. Don't commit yet. ❤️

## 🔮 Future Enhancements

- Integrate a database for permanent review storage.
- Improve multilingual translation and language detection.
- Implement real-time voice-to-text transcription.
- Improve AI-based sentiment and emotion detection.
- Integrate real e-commerce review sources.
- Enhance predictive analytics using machine learning.
- Add user authentication and role-based access.
- Deploy the application online for public access.

## ⚠️ Current Limitations

- Review data is stored in memory and is not permanently saved.
- Some dashboard statistics use sample data.
- Voice transcription currently uses mock output.
- Translation uses limited word mapping.
- Risk prediction uses simulated complaint data.
- AI analysis requires a valid Hugging Face API key.
- Some competitor and recommendation results are demonstration-based.

## 👩‍💻 Author

**Nafsiya Doddamani**

BCA Final Year Student | Cybersecurity Enthusiast | Python & Web Development

### Connect With Me

- GitHub: [@nafsiyadoddamani](https://github.com/nafsiyadoddamani)
- LinkedIn:
https://www.linkedin.com/in/nafsiya-doddamani-a76077423?utm_source=share_via&utm_content=profile&utm_medium=member_android
---

⭐ If you find this project interesting, consider giving this repository a star!

**Thank you for visiting Customer Review Insights!**
