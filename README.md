# internship-recommender-ai
 InternConnect AI: Smart Internship RecommenderAn AI-based recommendation engine built for the Smart India Hackathon 2025. This project provides personalized internship recommendations to students based on their skills, interests, and preferences.Team MembersBackend Developer: YourNameML Engineer: MLEngineer′sNameFrontend Developer: FrontendDeveloper′sNameProject StructureThis project is a monorepo containing three main components:backend/: The FastAPI application that serves the AI model via a REST API.frontend/: The React/Vue.js user interface.ml/: The Jupyter notebooks, scripts, and saved models for the recommendation engine.Getting StartedPrerequisitesPython 3.9+Node.js 16+Docker (optional, for easy setup)Setup & Installation1. Clone the repository:git clone [https://github.com/your-username/internship-recommender-ai.git](https://github.com/your-username/internship-recommender-ai.git)
cd internship-recommender-ai

2. Backend Setup:cd backend
python -m venv .venv
source .venv/bin/activate  # On Windows: .\.venv\Scripts\activate
pip install -r requirements.txt

3. Frontend Setup :cd frontend
npm install

How to Run the Application1. Run the Backend API Server:From the backend/ directory:uvicorn app.main:app --reload

The API will be available at http://127.0.0.1:8000.2. Run the Frontend Development Server:From the frontend/ directory:npm start

The application will be available at http://localhost:3000.API UsageThe backend exposes the following endpoint for getting recommendations:Endpoint: POST /recommendationsDescription: Takes a candidate's profile and returns a list of top internship IDs.Request Body:{
  "skills": ["Python", "SQL"],
  "interests": ["Data Science", "Machine Learning"],
  "location_preference": "Pune"
}

Success Response:{
  "recommended_internship_ids": [101, 104, 205]
}

