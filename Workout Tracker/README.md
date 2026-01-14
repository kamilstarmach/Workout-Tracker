🏋️ Workout Tracker (Python)

A simple Python application that tracks workouts using natural language input, calculates burned calories via the Nutritionix API, and stores the data in Google Sheets using the Sheety API.

This project is part of the 100 Days of Python learning journey and demonstrates practical usage of APIs, environment variables, and HTTP requests.

🚀 Features

📝 Enter workouts using plain English (e.g. "Ran 5km and did 20 minutes of cycling")

🔥 Automatically calculates duration and calories burned

📊 Saves workout data to Google Sheets

🔐 Secure API key handling using environment variables

🌍 Real-world API integration

🧰 Technologies Used

Python 3

requests

Nutritionix API

Sheety API

Google Sheets

Environment Variables (os.environ)

📦 Project Structure
workout-tracker/
│
├── main.py
├── README.md
└── .env (not included)

🔑 Environment Variables

Create a .env file or set the following variables in your system:

NUTRITIONIX_APP_ID=your_app_id
NUTRITIONIX_API_KEY=your_api_key
SHEET_ENDPOINT=https://api.sheety.co/your-project/workouts
TOKEN=your_sheety_bearer_token


⚠️ Never commit your API keys or tokens to GitHub.

▶️ How to Run

Clone the repository:

git clone https://github.com/yourusername/workout-tracker.git
cd workout-tracker


Install dependencies:

pip install requests


Set environment variables:

export $(cat .env | xargs)   # Linux / macOS


or

setx VAR_NAME "value"        # Windows


Run the app:

python main.py


Enter your workout:

Tell me which exercises you did: Ran 5km and did 30 minutes of cycling

📊 Example Output (Google Sheets)
Date	Time	Exercise	Duration (min)	Calories
14/01/2026	18:12:30	Running	30	320
🧠 What I Learned

Working with REST APIs

Sending POST requests with headers and JSON payloads

Parsing API responses

Securing sensitive data with environment variables

Writing clean, readable Python code

🛠 Possible Improvements

Add error handling and retries

Unit tests

CLI flags instead of input()

Web interface (Flask / FastAPI)

User authentication

Activity categories

📄 License

This project is for educational purposes only.

👤 Author

Kamil Starmach
Aspiring Python Backend Developer
📍 Kraków, Poland