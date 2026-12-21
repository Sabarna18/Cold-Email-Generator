# Cold Email Generator

Cold Email Generator is a Python and Streamlit application that extracts job information from a public job-posting URL and generates a personalized cold email for that role. It is intended for business development teams that want to connect their organization's portfolio with the skills requested in a job posting.

- Loads and cleans text from a supplied job-posting URL.
- Extracts roles, experience, skills, and descriptions with Groq's `llama-3.3-70b-versatile` model.
- Searches a local Chroma portfolio index for the two most relevant portfolio entries.
- Generates a personalized cold email using the extracted job details and organization-specific sender information.
- Supports the default portfolio CSV or a CSV uploaded through the Streamlit sidebar.

## Architecture / Tech Stack

- **Language:** Python
- **UI:** Streamlit
- **LLM orchestration:** LangChain
- **LLM provider:** Groq
- **Vector store:** ChromaDB, stored persistently in `vectorstore/`
- **Data processing:** pandas
- **Web scraping:** LangChain `WebBaseLoader`
- **Development environment:** Python 3.11 dev container

```text
.
├── app/
│   ├── main.py                 # Streamlit entrypoint and UI
│   ├── chains.py               # Groq job extraction and email generation
│   ├── portfolio.py            # ChromaDB portfolio indexing and search
│   ├── utils.py                # Scraped-text cleanup
│   └── resources/
│       └── my_portfolio.csv    # Default portfolio data
├── vectorstore/                # Persistent ChromaDB data
├── my_portfolio.csv            # Root-level portfolio example
├── requirements.txt
├── runtime.txt
└── .devcontainer/
    └── devcontainer.json
```

```mermaid
flowchart LR
    User[User] --> UI[Streamlit app]
    UI --> Loader[WebBaseLoader]
    Loader --> Page[Public job-posting page]
    UI --> Chain[LangChain Groq chain]
    Chain --> Groq[Groq llama-3.3-70b-versatile]
    UI --> Portfolio[ChromaDB portfolio index]
    Portfolio --> Email[Personalized cold email]
```

## Prerequisites

- Python 3.11, as specified by `runtime.txt` and the dev container.
- A Groq API key with access to `llama-3.3-70b-versatile`.
- Network access to public job-posting pages and the Groq API.
- Git for cloning the repository.
- Optional: VS Code with the Dev Containers extension for the included dev container.

## Getting Started (Local Setup)

1. Clone the repository:

   ```bash
   git clone https://github.com/Sabarna18/Cold-Email-Generator.git
   cd Cold-Email-Generator
   ```

2. Create and activate a virtual environment:

   ```bash
   python3.11 -m venv .venv
   source .venv/bin/activate
   ```

3. Install the Python dependencies:

   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

4. Create your local environment file and add your Groq API key:

   ```bash
   cp .env.example .env
   ```

   Edit `.env` and replace `your_groq_api_key_here` with your Groq API key. `app/chains.py` loads the key with `python-dotenv`; `.env` and `app/.env` are ignored by Git.

5. Start the Streamlit application:

   ```bash
   streamlit run app/main.py
   ```

The app is available at `http://localhost:8501` by default.

## Usage

1. Open the app in a browser.
2. Enter a public job-posting URL.
3. Enter your name and organization name.
4. Use the default portfolio or upload a CSV in the sidebar.
5. Select **Generate Email**.

The portfolio CSV must contain these two columns:

| Column | Purpose |
|---|---|
| `Techstack` | Technologies or capabilities used to match requested skills. |
| `Links` | Portfolio or project link included in the generated email. |

Example:

```csv
"Techstack","Links"
"Python, Django, MySQL","https://example.com/python-portfolio"
```

The app performs no separate API or CLI request: its user interface is the primary interface.

## Configuration & Deployment

### Environment variable

| Variable | Required | Description |
|---|---|---|
| `GROQ_API_KEY` | Yes | API key used by `ChatGroq` to extract jobs and generate email text. |

### Dev container

The repository includes `.devcontainer/devcontainer.json`, based on `mcr.microsoft.com/devcontainers/python:1-3.11-bookworm`. It installs `requirements.txt`, starts Streamlit, and forwards port `8501`.

Open the repository in VS Code and use **Dev Containers: Reopen in Container**. The container starts Streamlit with:

```bash
streamlit run app/main.py --server.enableCORS false --server.enableXsrfProtection false
```

### Streamlit deployment

No Dockerfile or deployment configuration is included. To deploy on a Streamlit host, use `app/main.py` as the entrypoint, set `GROQ_API_KEY` as a secret/environment variable, and expose Streamlit's default port `8501`.

No database migration or seed step is required. ChromaDB creates or updates the `portfolio` collection in `vectorstore/` on application startup.

## Testing & Development Workflow

No automated test suite or configured lint, format, or type-check command is present. `test.py` exists but is empty.

## Project Status / Contributing / License

No `CONTRIBUTING.md` or license file is currently present. A license and contribution policy have not yet been defined.
