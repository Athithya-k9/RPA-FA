# Table Extractor AI 🚀

Table Extractor AI is a fast, reliable, and visually premium full-stack web application that allows users to extract tabular data (`<table>` elements) from any URL and easily download it as a CSV.

## Features
- **Auto-detection**: Instantly detects and parses tables on any static HTML webpage.
- **Data Cleaning**: Automatically handles missing fields and removes duplicated/empty rows.
- **Sleek UI**: Built with React, Tailwind CSS, & Lucide Icons for a beautiful, responsive, and intuitive interface with a custom 'Royal Blue' dark theme and glassmorphism styling.
- **Smart Data Preview**: Renders the first 10 rows of any extracted table so you can preview the data before downloading.
- **FastAPI Backend**: Fast, lightweight, and asynchronous backend processing using Pandas, BeautifulSoup, and Requests.

## Project Structure
```text
table-extractor/
├── backend/ # FastAPI python backend
│   ├── main.py
│   ├── table_extractor.py
│   └── requirements.txt
├── frontend/ # React + Vite frontend
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   └── ...
└── README.md
```

## Running the Application Locally

### 1. Start the Backend API (Python)
Ensure you have Python 3 installed.
```bash
cd backend
python -m venv venv
# Activate the virtual environment
# Windows:
.\venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

pip install -r requirements.txt
python main.py
```
The FastAPI backend will start running at `http://localhost:8000`.

### 2. Start the Frontend (React / Vite)
Open a new terminal window. Ensure you have Node.js installed.
```bash
cd frontend
npm install
npm run dev
```
The Vite development server will start, typically at `http://localhost:5173`. Open this URL in your browser to interact with the application.

## Deployment Guide

### Deploying the Backend (Render / Railway)
1. Push this repository to GitHub.
2. Sign up on [Render](https://render.com/) or [Railway](https://railway.app/).
3. Create a new **Web Service**, and connect your GitHub repository.
4. Set the Root Directory to `backend` (if supported) or create a specific deployment configuration for the `backend/` folder.
5. Build Command: `pip install -r requirements.txt`
6. Start Command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
7. _Important:_ Once deployed, update the `axios.post('http://localhost:8000/...')` URLs in `frontend/src/App.jsx` to match your newly deployed API URL.

### Deploying the Frontend (Vercel)
1. Sign up on [Vercel](https://vercel.com/) and connect your GitHub account.
2. Click **Add New Project** and select this repository.
3. In the project setup:
   - Framework Preset: **Vite**
   - Root Directory: `frontend`
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. Click **Deploy**. Your frontend will be live in a few minutes!
