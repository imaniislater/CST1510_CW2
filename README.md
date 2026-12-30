COVID-19 Data Dashboard

Project Overveiw
This is a python based web application that was developed using streamlit. 
It allows users to look at, explore, compare, and manage COVID-19 data from different countries.
The application retrieves the information from an external API, processes it and stores it in an SQLite database. A user can then register an account and log in  to use the applications features.

The Features included are :
Secure login - User registration and sign in using bcrypt hashed passwords
SQLite database - stores user information and COVID-19 records using SQL quaries
Data page - Displays COOVID-19 records and allows users to interact with the data
Dashboard - shows the COVID-19 data through interactive visuals
Manage page - Has add, edit, delete (CRUD) functions for the records
AI chat - Lets users ask questions about the data using Groq
Session managment - protects restricted pages and keeps authenticated user sessions 

Tech Stack 

Language           Python 3.11+
Wed app            Streamlit
Database           SQLite
Security           bcrypt, streamlit
Data               pandas, requests
AI                 Groq API
Version control    GitHub


Getting Started

Prerequisites : Python 3.11+ and Git

Installation :
Clone the GitHub repository :
git clone [[(https://github.com/imaniislater/CST1510_CW2.git)](https://github.com/imaniislater/CST1510_CW2.git)
cd CST1500_CW2

Create a Virtual environment :
python3 -m venv .venv

Activate the virtual enviroment:
source .venv/bin/activate

Install the required dependencies:
pip install -r requirements.txt

Retrieve and process the data:
python fetch_data.py
python load_data.py

Start the streamlit application:
streamlit run main.py

The application will open in your browser


Configuration
The API Key for the AI is stored securely in .streamlit/secrets.toml
Create a secrets.toml file inside the .streamlit folder and add your API key:
API_KEY = "....."
Replace the placeholder with your own API key

Usage 
Create a new user account from the registration page
Sign in using your registered account
Open the data page to view the information 
Use the dashboard page to veiw COVID-19 statistics and visuals
Use the manage page to add, edit or delete records
Use the AI assistant to ask questions about the data and records


Project Structure

CST1510_CW2/
│
├── main.py
│
├── pages/
│   ├── 1_data.py
│   ├── 2_dashboard.py
│   ├── 3_manage.py
│   └── 4_Ask_AI.py
│
├── app_model/
│   ├── ai.py
│   ├── db.py
│   ├── records.py
│   ├── schema.py
│   ├── session.py
│   └── users.py
│
├── DATA/
│   └── raw.csv
│
├── .streamlit/
│   ├── secrets.toml
│   └── secrets.toml.example
│
├── fetch_data.py
├── load_data.py
├── requirements.txt
├── .gitignore
└── README.md


Security 
Passwords are hashed  using bcrypt. Plain text passwords are not stored
SQL queries are parametrised placeholders to reduce the risk of SQL injection
API keys are stored in .streamlit/secrets.toml instead of being hardcoded
.gitignore prevents sensitive files from being commited to github
Restricted pages use st.session_state to make sure users are logged in before being given access

Author 
Imani HW Slater
M01148321
https://github.com/imaniislater
Built for CST1510, Middlesex University 

Acknowledgments
Data : COVID-19 external API https://disease.sh/v3/covid-19/countries
Libraries : Requests, Streamlit, bcrypt, Pandas
AI : Groq, provides AI chat function
Generative AI : Used for debugging, troubleshooting, understanding code, support through the development process
