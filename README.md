# 🤖 AI-Powered Job Application Assistant

A multi-agent system built with **Python**, **CrewAI**, and **Streamlit** that helps job seekers analyze government job listings, tailor resumes, generate personalized cover letters, and draft professional outreach messages.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red.svg)
![CrewAI](https://img.shields.io/badge/CrewAI-Multi--Agent-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

---

## ✨ Features

- 🔍 **Job Search** - Search government jobs via USAJobs API
- 📊 **AI Job Analysis** - Extract key requirements, skills, and qualifications
- 📝 **Resume Tailoring** - Automatically customize your resume for each position
- ✉️ **Cover Letter Generation** - Create personalized, job-specific cover letters
- 💬 **Outreach Messages** - Draft professional networking messages
- 📋 **Application Tracking** - Log and monitor all your applications

---

## 🏗️ Project Structure

```
Multi Agent Job Search System/
├── agents/                     # CrewAI Agent definitions
│   ├── jd_analyst.py          # Job Description Analyst
│   ├── resume_cl_agent.py     # Resume & Cover Letter Writer
│   └── messaging_agent.py     # Outreach Message Writer
├── data/                       # Application data
│   ├── sample_resume.txt      # Sample resume template
│   ├── applications_log.csv   # Application tracking log
│   └── cover_letters/         # Generated cover letters
├── utils/                      # Utility modules
│   ├── config.py              # Configuration loader
│   └── tracking.py            # Output tracking helpers
├── orchestrator.py            # Multi-agent pipeline orchestrator
├── streamlit_app.py           # Main Streamlit UI
├── usajobs_api.py             # USAJobs API integration
├── requirements.txt           # Python dependencies
└── .env.example               # Environment variables template
```

---

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- Gemini API key ([Get one here](https://makersuite.google.com/app/apikey))
- USAJobs API key ([Request here](https://developer.usajobs.gov/))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/multi-agent-job-search.git
   cd multi-agent-job-search
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env and add your API keys
   ```

4. **Run the application**
   ```bash
   streamlit run streamlit_app.py
   ```

5. **Open in browser**
   - Navigate to `http://localhost:8501`

---

## 🔑 Environment Variables

Create a `.env` file in the project root with your API keys:

```env
GEMINI_API_KEY=your_gemini_api_key_here
USAJOBS_API_KEY=your_usajobs_api_key_here
```

**Important:** Never commit your `.env` file to version control!

---

## 🤖 How It Works

The system uses three specialized AI agents that work together:

### 1. JD Analyst Agent
- Analyzes job descriptions
- Extracts key qualifications and skills
- Identifies responsibilities and requirements

### 2. Resume & Cover Letter Agent
- Tailors your resume summary to match job requirements
- Generates personalized cover letters
- Highlights relevant experience and skills

### 3. Messaging Agent
- Drafts professional outreach messages
- Creates LinkedIn-ready connection requests
- Writes follow-up email templates

### Pipeline Flow

```
User Input → Job Search → JD Analysis → Resume Tailoring → Cover Letter → Outreach Message
                ↓              ↓               ↓                ↓              ↓
           USAJobs API   JD Analyst    Resume Agent    Cover Letter    Messaging Agent
```

---

## 📖 Usage

1. **Enter Job Search Criteria**
   - Keyword (e.g., "business analyst")
   - Location (e.g., "New York")

2. **Paste Your Resume**
   - Copy your current resume text into the input field

3. **Add Your Bio**
   - Brief description for personalized outreach tone

4. **Search and Select Jobs**
   - Browse fetched job listings
   - Select positions you want to apply for

5. **Generate Application Materials**
   - Click "Apply to Selected Jobs"
   - AI generates tailored materials for each position

6. **Review and Download**
   - Review generated content
   - Cover letters saved to `data/cover_letters/`
   - Applications logged to `data/applications_log.csv`

---

## 📁 Output Files

### Cover Letters
- Saved in `data/cover_letters/`
- Filename format: `JobTitle_YYYYMMDD_HHMMSS.txt`

### Applications Log
- CSV file: `data/applications_log.csv`
- Columns: Job Title, Agency, Resume Summary, Date Applied

### Agent Reports
- `data/report.md` - JD analysis output
- `data/resume_agent_output.txt` - Resume and cover letter output

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| **Python 3.8+** | Core programming language |
| **CrewAI** | Multi-agent orchestration |
| **Streamlit** | Web application UI |
| **LangChain** | LLM integration framework |
| **Google Gemini** | AI language model |
| **USAJobs API** | Government job listings |

---

## 📦 Dependencies

```
streamlit>=1.28.0
crewai>=0.1.0
python-dotenv>=1.0.0
requests>=2.31.0
langchain>=0.1.0
langchain-google-genai>=0.0.5
pandas>=2.0.0
```

---

## ⚙️ Configuration

### Gemini Model Settings

The agents use different model configurations:

| Agent | Model | Temperature |
|-------|-------|-------------|
| JD Analyst | gemini-2.5-flash | 0.2 |
| Resume Writer | gemini-2.5-flash | 0.3 |
| Messaging | gemini-2.5-flash | 0.5 |

To modify, edit the respective agent files in `agents/`.

---

## 🐛 Troubleshooting

### API Quota Exceeded (429 Error)
- Wait 1 minute for per-minute limits to reset
- Daily limits reset at midnight Pacific Time
- Consider enabling billing for higher limits

### Module Not Found
```bash
pip install -r requirements.txt
```

### Streamlit Won't Start
```bash
cd "D:\Multi Agent Job Search System"
streamlit run streamlit_app.py
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [CrewAI](https://docs.crewai.com/) - Multi-agent framework
- [Streamlit](https://streamlit.io/) - Web app framework
- [Google Gemini](https://ai.google.dev/) - AI language model
- [USAJobs](https://developer.usajobs.gov/) - Government job API

---

## 📧 Contact

For questions or feedback, please open an issue on GitHub.

---

**Made with ❤️ for job seekers everywhere**
