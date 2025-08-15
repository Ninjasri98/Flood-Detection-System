# 🌊 Flood Detection System

A lean and efficient MVP for flood risk assessment that allows users to enter coordinates or upload images for AI-powered analysis.

# 🗺️ Dual Analysis Methods

**Coordinate-Based Analysis**  
- Input latitude/longitude coordinates for precise geographical flood risk assessment

**AI Image Analysis**  
- Upload terrain images for intelligent visual flood risk evaluation using Google Gemini AI

---

# 🤖 AI-Powered Intelligence

- **Google Gemini 2.0 Flash Integration:** Advanced AI model analyzes terrain images to identify flood risks  
- **Smart Risk Assessment:** Automatically categorizes risk levels *(Low, Medium, High, Very High)*  
- **Detailed Recommendations:** Receives specific, actionable flood prevention recommendations  
- **Elevation & Distance Analysis:** Calculates estimated elevation and distance from water bodies  

---

# 📊 Comprehensive Risk Dashboard

- **Real-time Analysis:** Instant processing with loading indicators  
- **Visual Risk Indicators:** Color-coded badges and icons for quick risk identification  
- **Detailed Metrics:** Elevation readings and distance from water sources  
- **Interactive Map Integration:** Ready for Google Maps API integration *(placeholder included)*  

---

# 🛠️ Technical Stack

**Frontend (Next.js 15.4.5):**  
- React 19: Latest React with modern hooks and state management  
- TypeScript: Full type safety throughout the application  
- Tailwind CSS 4: Modern, responsive design system  
- Radix UI Components: Accessible, professional UI components  
- Lucide React Icons: Beautiful, consistent iconography  

**Backend (FastAPI):**  
- Python FastAPI: High-performance async API framework  
- Google Generative AI: Gemini 2.0 Flash model integration  
- PIL (Pillow): Advanced image processing capabilities  
- Pydantic: Data validation and serialization  
- CORS Support: Cross-origin resource sharing enabled  

---

# 🔑 Key Technical Features

- File Upload Validation: **10MB limit** with comprehensive error handling  
- Image Processing: Automatic RGB conversion and format validation  
- API Error Handling: Robust error management with user-friendly messages  
- Responsive Design: Mobile-first approach with gradient backgrounds  
- Loading States: Smooth user experience with loading indicators  

---

# 🌟 User Experience Highlights

**Intuitive Interface**  
- Tabbed Navigation: Easy switching between analysis methods  
- Drag & Drop Upload: Simple image upload with preview functionality  
- Real-time Feedback: Instant validation and error messages  
- Professional Design: Modern glass-morphism effects and clean layouts  

**Smart Analysis Results**  
- Risk Level Visualization: Clear risk categorization with appropriate colors  
- Detailed Descriptions: Comprehensive analysis explanations  
- Actionable Recommendations: Specific steps for flood risk mitigation  
- Quantitative Data: Precise elevation and distance measurements  

---

# 📱 Perfect For

- Urban Planners: Assess flood risks in development areas  
- Property Developers: Evaluate land suitability for construction  
- Insurance Companies: Risk assessment for property coverage  
- Emergency Services: Quick flood risk evaluation for response planning  
- Researchers: Academic studies on flood prediction and prevention  
- Homeowners: Personal property risk assessment

## Quick Start


### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Ninjasri98/Flood-Detection-System
cd Flood-Detection-System

```

---

### Option 1: Start Both Servers Together (Recommended)

```bash
# Set up Gemini API key 
cd backend
echo "GEMINI_API_KEY=your_gemini_api_key_here" > .env

# Start both servers
./start-dev.sh
```

Access the app at:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs

### Option 2: Start Servers Separately

#### Backend Setup
```bash
cd backend
python3 -m pip install -r requirements.txt
echo "GEMINI_API_KEY=your_gemini_api_key_here" > .env
python3 start.py
```

#### Frontend Setup
```bash
npm install
npm run dev
```

## How to Use

1. **Coordinate Analysis**: Enter latitude and longitude coordinates
2. **Image Analysis**: Upload terrain photos for AI assessment
3. **View Results**: See risk level, elevation, distance from water, and recommendations
4. **Interactive Map**: Visualize the location with risk overlay

## API Endpoints

- `POST /api/analyze/coordinates` - Analyze flood risk by coordinates
- `POST /api/analyze/image` - Analyze flood risk by image upload
- `GET /health` - Health check

## Project Structure

```
flood-detection-system/
├── frontend/app/page.tsx           # Main flood detection component
├── backend/main.py        # FastAPI application with Gemini AI
├── backend/start.py       # Startup script
├── start-dev.sh          # Development script
└── README.md             # Documentation
```

## Setup Requirements

1. **Gemini API Key**: Get from [Google AI Studio](https://aistudio.google.com/app/apikey)
2. **Google Maps API Key** (optional): For interactive map functionality

## Development

```bash
# Quick start
./start-dev.sh

# Individual development
npm run dev          # Frontend
cd backend && python3 start.py  # Backend
```

The app is now lean and focused on the core flood detection functionality with AI-powered analysis.
