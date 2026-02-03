# 📧 Cold Email Generator

An AI-powered tool that automatically generates personalized cold emails for job postings by scraping job listings, extracting key requirements, and matching them with your portfolio.

## 🎯 Overview

This application streamlines the outreach process for business development by:

1. **Scraping** job posting pages to extract content
2. **Analyzing** job requirements using AI (Llama 3.1)
3. **Matching** relevant portfolio projects using semantic search
4. **Generating** personalized cold emails tailored to each job

## 🏗️ Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Job URL    │────▶│  Web Scraper │────▶│  LLM Extract │────▶│  ChromaDB    │
│   (Input)    │     │ (WebLoader)  │     │  (Groq API)  │     │  (Portfolio) │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                                                       │
                                                                       ▼
┌──────────────┐     ┌──────────────┐                          ┌──────────────┐
│  Cold Email  │◀────│  LLM Write   │◀─────────────────────────│   Matched    │
│   (Output)   │     │  (Groq API)  │                          │    Links     │
└──────────────┘     └──────────────┘                          └──────────────┘
```

## 📁 Project Structure

```
GenAi/app/
├── resources/
│   └── Techstack.csv      # Portfolio data (tech stacks + links)
├── vectorstore/           # ChromaDB persistent storage (auto-created)
├── .env                   # Environment variables (API keys)
├── main.py                # Streamlit UI entry point
├── chains.py              # LLM logic (job extraction + email generation)
├── portfolio.py           # Vector database for portfolio matching
└── utils.py               # Text cleaning utilities
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Groq API key ([Get one free](https://console.groq.com))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/cold-email-generator.git
   cd cold-email-generator/app
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   
   # Windows
   venv\Scripts\activate
   
   # Mac/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install streamlit langchain langchain-groq langchain-community chromadb pandas python-dotenv beautifulsoup4 lxml
   ```

4. **Set up environment variables**
   
   Create a `.env` file in the `app/` directory:
   ```
   GROQ_API_KEY=gsk_your_api_key_here
   ```

5. **Prepare your portfolio**
   
   Edit `resources/Techstack.csv` with your tech stacks and portfolio links:
   ```csv
   Techstack,Links
   "React, Node.js, MongoDB",https://your-portfolio.com/mern-project
   "Python, TensorFlow, Machine Learning",https://your-portfolio.com/ml-project
   "Java, Spring Boot, AWS",https://your-portfolio.com/java-project
   ```

6. **Run the application**
   ```bash
   streamlit run main.py
   ```

7. **Open in browser**
   
   Navigate to `http://localhost:8501`

## 💻 Usage

1. Enter a job posting URL (e.g., `https://jobs.nike.com/job/R-33460`)
2. Click **Submit**
3. Wait for the AI to:
   - Scrape the job page
   - Extract job requirements
   - Find matching portfolio links
   - Generate a personalized cold email
4. Copy and customize the generated email

## 🧩 Components Explained

### `main.py` — Frontend Interface

The Streamlit-based UI that handles:
- User input (job URL)
- Orchestrating the pipeline
- Displaying generated emails

### `chains.py` — LLM Logic

Contains the `Chain` class with two main methods:

| Method | Purpose |
|--------|---------|
| `extract_jobs()` | Extracts structured job data (role, skills, experience) from scraped text |
| `write_mail()` | Generates personalized cold emails using job details and portfolio links |

### `portfolio.py` — Vector Database

Manages the ChromaDB vector store:
- Loads portfolio from CSV
- Embeds tech stacks automatically
- Performs semantic search to find relevant portfolio links based on job skills

### `utils.py` — Text Processing

Cleans scraped web content by removing:
- HTML tags
- URLs
- Special characters
- Extra whitespace

## 🔧 Configuration

### Customizing the Email Template

Edit the prompt in `chains.py` → `write_mail()` to change:
- Your name and role
- Company name and description
- Email tone and style

```python
prompt_email = PromptTemplate.from_template(
    """
    ### JOB DESCRIPTION:
    {job_description}

    ### INSTRUCTION:
    You are [YOUR NAME], a [YOUR ROLE] at [YOUR COMPANY]...
    """
)
```

### Adding More Portfolio Items

Simply add rows to `resources/Techstack.csv`:

```csv
Techstack,Links
"New Tech Stack Here",https://link-to-project.com
```

The vector store will auto-update on next run.

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| [Streamlit](https://streamlit.io/) | Web UI framework |
| [LangChain](https://langchain.com/) | LLM orchestration |
| [Groq](https://groq.com/) | Fast LLM inference (Llama 3.1) |
| [ChromaDB](https://www.trychroma.com/) | Vector database for semantic search |
| [Pandas](https://pandas.pydata.org/) | Data handling |

## 📊 How It Works

```
1. USER INPUT
   └── Job URL (e.g., Nike careers page)

2. WEB SCRAPING
   └── WebBaseLoader fetches page content
   └── clean_text() removes HTML, URLs, special chars

3. JOB EXTRACTION (LLM)
   └── Llama 3.1 extracts structured data:
       {
         "role": "Software Engineer",
         "experience": "3+ years",
         "skills": ["Python", "React", "AWS"],
         "description": "..."
       }

4. PORTFOLIO MATCHING (Vector Search)
   └── Skills → ChromaDB query
   └── Returns top 2 matching portfolio links

5. EMAIL GENERATION (LLM)
   └── Job details + Portfolio links → Llama 3.1
   └── Outputs personalized cold email

6. DISPLAY
   └── Email shown in Streamlit UI
```

## ⚠️ Troubleshooting

### "GROQ_API_KEY not found"

- Ensure `.env` file exists in the `app/` directory
- Check the file isn't empty (0 bytes)
- Try hardcoding the key in `chains.py` temporarily

### "USER_AGENT environment variable not set"

Add this to the top of `main.py`:
```python
import os
os.environ["USER_AGENT"] = "ColdEmailGenerator/1.0"
```

### ChromaDB errors

Delete the `vectorstore/` folder and restart the app to rebuild the database.

## 🙏 Acknowledgments

- [Groq](https://groq.com/) for fast LLM inference
- [LangChain](https://langchain.com/) for the amazing framework
- [ChromaDB](https://www.trychroma.com/) for the vector database

---

Made with ❤️ by Sohan
