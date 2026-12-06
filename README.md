Multi-Agent Research System
An AI-powered research workflow that uses multiple agents to research a topic, collect information from relevant web pages, and produce a structured report.

The project is built with Python, LangChain's agent framework, and an OpenAI chat model. The workflow separates research, page reading, report writing, and report evaluation into focused stages.
Overview
Given a research topic, the pipeline is designed to:
1. Search for information – a search agent looks for recent and relevant web sources.
2. Read selected sources – a reader agent selects a useful URL from the search results and retrieves the page content using a scraping tool.
3. Write a report – a writing chain uses the collected research to prepare a structured report.
4. Review the report – a critic chain evaluates the generated report and provides feedback or a score.
This multi-step approach makes the research process easier to organize than handling every task in a single prompt.
Workflow
Research Topic
      |
      v
 Search Agent
      |
      v
 Search Results / URLs
      |
      v
 Reader Agent
      |
      v
 Web Page Content
      |
      v
  Writer Chain
      |
      v
 Draft Research Report
      |
      v
  Critic Chain
      |
      v
Reviewed Report / Evaluation
Tech Stack
- Python – main programming language
- LangChain – agent creation and orchestration
- LangGraph – agent runtime used by the LangChain agent framework
- OpenAI API – language model
- BeautifulSoup – HTML parsing, if used in the page-scraping implementation
- python-dotenv – loading environment variables from a .env file
The exact search provider and scraping implementation depend on the tools configured in tools.py.

Project Structure
A typical project layout for this workflow is:
Multi-Agent-Research-System/
│
├── agents.py              # Agent and chain definitions
├── tools.py               # Search and webpage-scraping tools
├── main.py                # Research pipeline entry point (if this is your main file)
├── .env                   # API keys (local only; do not upload)
├── .env.example           # Example environment-variable names
├── .gitignore             # Files Git should ignore
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation
If your pipeline entry-point file has a different name, use that filename in the run command below.
Getting Started
1. Clone the repository
git clone YOUR_GITHUB_REPOSITORY_URL
cd Multi-Agent-Research-System
2. Create a virtual environment
Windows (PowerShell):
python -m venv .venv
.venv\Scripts\Activate.ps1
macOS / Linux:
python3 -m venv .venv
source .venv/bin/activate
3. Install dependencies
python -m pip install -r requirements.txt
If you have not created requirements.txt yet, activate your project environment and run:
python -m pip freeze > requirements.txt
4. Configure your API key
Create a .env file in the project root:
OPENAI_API_KEY=your_openai_api_key_here
The application should load this variable before initializing the OpenAI chat model.

Important: Never commit your real .env file or expose your API key in source code, screenshots, or public repositories. Keep .env in .gitignore.
5. Run the project
Run the Python file that contains your run_research_pipeline() call. For example, if it is main.py:
python main.py
Replace main.py with the actual entry-point filename in your project.
Main Components
Search Agent
The search agent receives the research topic and uses the configured web-search tool to find relevant sources.
Reader Agent
The reader agent receives the search results, identifies a useful URL, and calls the configured webpage-scraping tool to retrieve content from that page.
Writer Chain
The writer chain turns the collected research material into a readable report.
Critic Chain
The critic chain reviews the draft report and evaluates its quality. The exact evaluation criteria depend on the prompt defined in the project.
Configuration
The project uses an environment variable for the OpenAI API key:
Variable	Description
OPENAI_API_KEY	API key used to authenticate with the OpenAI API


The model name and other model settings are configured in the Python code.
Security
- Do not upload .env.
- Do not hard-code API keys in Python files.
- Do not upload your .venv directory.
- Keep __pycache__, .pyc files, and local editor settings out of Git.
- If an API key is accidentally pushed to a public repository, revoke it and create a new one.
Current Scope and Future Improvements
Possible next improvements include:
- Add retries and error handling for failed searches or webpage requests.
- Keep track of source URLs and citations in the final report.
- Add validation to check whether scraped content is relevant and sufficiently detailed.
- Add a clear evaluation rubric for the critic.
- Save reports to Markdown or PDF.
- Add a user interface for entering research topics.
Disclaimer
This project is an educational implementation of a multi-agent research workflow. Generated reports should be checked against the original sources before being used for academic, professional, or other important decisions.
License
No license has been specified yet. Add a LICENSE file if you decide to publish the project under an open-source license.