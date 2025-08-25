InterviewPro AI 🎯

InterviewPro AI is an agentic AI-based mock interview platform where candidates can practice real-time interviews tailored to their skill level. It uses Groq API for fast AI processing, evaluates user responses, and provides actionable feedback to help you prepare better for job interviews.

⸻

🚀 Features
	•	🎚 Difficulty Selection – Choose interview level: Easy, Medium, or Hard.
	•	📄 Resume-based Questions – Generates interview questions dynamically from your uploaded resume.
	•	🎤 Voice Interaction – Listens to your spoken answers just like a real interview.
	•	🤖 AI-driven Evaluation – Analyzes your performance and provides constructive feedback.
	•	📊 Mock Data Integration – Supports preloaded question bank for testing.
	•	⚡ Powered by Groq API – Ensures ultra-fast and accurate AI responses.

⸻

🛠 Tech Stack
	•	Frontend: HTML, CSS, JavaScript
	•	Backend: Flask (Python)
	•	Database / Storage: JSON-based question bank
	•	AI Engine: Groq API
	•	Other Tools: SSL Certificates for secure communication

⸻

📂 Project Structure
InterviewPro/
│── app.py               # Main Flask backend  
│── requirements.txt     # Python dependencies  
│── question_bank.json   # Mock interview questions  
│── static/              # CSS & JavaScript files  
│   ├── styles.css  
│   └── script.js  
│── templates/           # HTML templates  
│   └── index.html  
│── cert.pem, key.pem    # SSL certificates  
│── .env                 # API keys & environment variables 

⸻
🎯 How It Works
	1.	Upload your resume.
	2.	Select your difficulty level.
	3.	The AI interviewer asks questions dynamically.
	4.	Answer via voice input.
	5.	At the end, AI evaluates your performance and gives you insights.
  
---

## ⚡ Installation & Setup  
# 1. Clone the repository
git clone https://github.com/karan0110k/Ai-Interview-Pro.git
cd Ai-Interview-Pro

# 2. Create virtual environment & activate it
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up environment variables
# Create a .env file in the project root and add:
# GROQ_API_KEY=your_api_key_here

# 5. Run the application
python app.py

# 6. Open in browser
# Visit: https://localhost:5000

