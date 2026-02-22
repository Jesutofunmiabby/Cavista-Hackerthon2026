<<<<<<< HEAD
# GeneShield - Hereditary Cancer Risk AI Health Companion

GeneShield is a web app that uses **machine learning** and **AI chat** to help users understand their hereditary cancer risks. It analyses family history, lifestyle, and health data to generate personalised risk scores, screening recommendations, and prevention plans.

Built for the Botswana context, where **only 8.4% of cancers are caught at Stage I**.

---

## What You Need Before Running (Prerequisites)

| # | Requirement | How to Get It |
|---|------------|---------------|
| 1 | **Python 3.9+** | [Download here](https://www.python.org/downloads/) — make sure to tick "Add Python to PATH" during install |
| 2 | **MySQL 8.0+** | [Download here](https://dev.mysql.com/downloads/mysql/) — remember the root password you set during install |
| 3 | **Groq API Key** (free) | Sign up at [console.groq.com](https://console.groq.com), go to API Keys, and create one |

> **About Llama AI:** The AI chatbot is powered by **Meta's Llama 3.3 70B** model. You do **NOT** need to download or install Llama on your computer. It runs in the cloud through the Groq API. The free Groq API key (step 3 above) is all you need.

---

## How to Run the App (Step by Step)

### Step 1: Open a terminal in the project folder

Navigate to the project folder in your terminal (Command Prompt, PowerShell, or Terminal).

```bash
cd Cavista-Hackerthon-main
```

### Step 2: Install Python packages

```bash
pip install -r requirements.txt
```

This installs Flask, scikit-learn, MySQL connector, bcrypt, pandas, and all other dependencies automatically.

### Step 3: Create the MySQL database

Open MySQL (you can use MySQL Workbench or the MySQL command line) and run:

```sql
CREATE DATABASE IF NOT EXISTS geneshield_db;
```

That's it — the app creates all the tables automatically when it starts.

### Step 4: Set up the `.env` file

Copy the example file:

```bash
cp .env.example .env
```

Or manually create a file called `.env` in the project folder and paste this in:

```
GROQ_API_KEY=your_groq_api_key_here
LLAMA_MODEL=llama-3.3-70b-versatile
FLASK_SECRET_KEY=geneshield-secret-key
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=geneshield_db
```

**You MUST change two things:**
1. Replace `your_groq_api_key_here` with your actual Groq API key from [console.groq.com](https://console.groq.com)
2. Replace `your_mysql_password` with the password you set for your MySQL root user. If your MySQL has no password, just leave it empty: `DB_PASSWORD=`

### Step 5: Start the server

```bash
python app.py
```

You should see something like:

```
Database tables initialized.
[Chatbot] Initializing medical chatbot engine...
[Llama] API key valid. Model: llama-3.3-70b-versatile. Llama AI is ready.
 * Running on http://127.0.0.1:5000
```

### Step 6: Open the app in your browser

Go to:

```
http://localhost:5000
```

---

## How to Use the App

1. **Create an Account** — Click "Get Started", then "Create Account" and fill in your details
2. **Complete Health Profile** — Fill in the 4-step onboarding form (personal info, health metrics, family cancer history, lifestyle)
3. **View Dashboard** — See your cancer risk scores as colour-coded cards (green = low, amber = moderate, red = high)
4. **Chat with AI** — Go to "AI Companion" in the sidebar and ask questions like:
   - *"My mother had breast cancer — what does that mean for me?"*
   - *"What screenings should I get?"*
   - *"Give me a personalised cancer prevention plan"*
5. **Log Vitals** — Go to "Log Vitals" to enter blood pressure, glucose, heart rate, etc.
6. **Download PDF Report** — Click "Generate PDF Report" on the dashboard or "Risk Report" in the sidebar

---

## Quick Summary of Commands

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Create database (run in MySQL)
# CREATE DATABASE IF NOT EXISTS geneshield_db;

# 3. Set up .env file (copy and edit)
cp .env.example .env

# 4. Start the app
python app.py

# 5. Open in browser
# http://localhost:5000
```

---

## About the AI (Llama 3.3 70B)

- The AI companion uses **Meta's Llama 3.3 70B** large language model
- It runs **in the cloud** via the **Groq API** — nothing to install locally
- You just need a **free API key** from [console.groq.com](https://console.groq.com)
- If the API is unavailable, the chatbot automatically falls back to a **local TF-IDF engine** trained on 257,000 real doctor-patient conversations, so it always works

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Python, Flask |
| **Database** | MySQL |
| **AI Chat** | Llama 3.3 70B via Groq API (cloud — no local install) |
| **ML Models** | scikit-learn (RandomForest, GradientBoosting, TF-IDF) |
| **Frontend** | HTML, CSS, JavaScript |
| **PDF Reports** | jsPDF (client-side) |
| **Auth** | bcrypt password hashing |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `ModuleNotFoundError` | Run `pip install -r requirements.txt` |
| MySQL connection error | Make sure MySQL is running and `DB_PASSWORD` in `.env` matches your MySQL root password |
| Chatbot not responding | Check that `GROQ_API_KEY` is set correctly in `.env` |
| Page is blank | Make sure the server is running (`python app.py`) and go to `http://localhost:5000` |
| `Database doesn't exist` | Run `CREATE DATABASE geneshield_db;` in MySQL |

---


---

Built for the Cavista Hackathon.
=======
# Cavista-Hackerthon2026
Oor source code is attached below
>>>>>>> 1982e7cc506c67410048890fe215aed0ddf8a5cd
