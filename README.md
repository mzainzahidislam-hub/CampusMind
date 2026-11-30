
# 🎓 CampusMind
### AI-Powered Campus Complaint Management System

CampusMind is a web-based campus complaint management system designed to make reporting, tracking, and managing student complaints easier and more organized.

It helps students submit complaints while allowing administrators to monitor complaints, analyze priorities, and update their resolution status through a centralized dashboard.

---

## ✨ Features

- 📝 **Complaint Submission:** Students can submit complaints through an easy-to-use form.
- 🤖 **AI-Based Analysis:** Automatically analyzes complaints and generates summaries.
- 🏷️ **Automatic Categorization:** Classifies complaints into relevant categories.
- 🚨 **Priority Detection:** Assigns High, Medium, or Low priority.
- 📊 **Admin Dashboard:** Displays complaint statistics and analytics.
- 📈 **Category Analytics:** Visualizes complaints by category.
- 📉 **Priority Analytics:** Shows complaint priority distribution.
- ✅ **Resolution Tracking:** Tracks Pending, In Progress, and Resolved complaints.
- 📊 **Resolution Rate:** Calculates the percentage of resolved complaints.
- 💾 **Database Storage:** Stores complaint records using SQLite.
- 📱 **Responsive Design:** Works on desktop and mobile screens.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework |
| SQLite | Database |
| HTML5 | Page structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend interactions |
| Chart.js | Dashboard charts |
| OpenAI API | Optional AI-powered analysis |

---

## 📁 Project Structure

```text
CampusMind/
│
├── app.py
├── requirements.txt
├── .env
│
├── instance/
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── report.html
│   └── dashboard.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    └── js/
        └── app.js
```

---

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/mzainzahidislam-hub/CampusMind.git
```

### 2. Open the project folder

```bash
cd CampusMind
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

Create a `.env` file if your project uses environment variables.

Add your OpenAI API key only if you want to enable optional OpenAI-powered analysis:

```env
OPENAI_API_KEY=your_api_key_here
```

The application also supports rule-based fallback analysis when an API key is unavailable.

**Never upload your `.env` file or API keys to GitHub.**

### 7. Run the application

```bash
python app.py
```

### 8. Open in your browser

```text
http://127.0.0.1:5000
```

---

## 📊 Dashboard Analytics

The administrator dashboard provides:

- Total complaints
- Pending complaints
- In-progress complaints
- Resolved complaints
- Complaint category distribution
- Priority distribution
- Overall resolution rate

---

## 🎯 Project Objective

The main objective of CampusMind is to improve campus communication by providing a centralized platform where students can report issues and administrators can manage them efficiently.

It aims to make complaint management more transparent, organized, and accessible.

---

## 🔮 Future Improvements

- Student and administrator authentication
- Email notifications
- Complaint tracking for individual students
- Advanced AI-based insights
- Exportable complaint reports
- Multi-campus support

---

## 👨‍💻 Developer

**Zain Zahid**

GitHub: [@mzainzahidislam-hub](https://github.com/mzainzahidislam-hub)

Project: [CampusMind](https://github.com/mzainzahidislam-hub/CampusMind)

---

## 📄 License

This project is created for educational and hackathon purposes.
