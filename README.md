# AI Hacker News Analyst 🚀

A simple but powerful Jupyter Notebook that fetches the top trending stories and comments from Hacker News and uses Anthropic's Claude to generate a "Tech Zeitgeist Report" summarizing the community's sentiment. 

This is a great demonstration of how AI can be used to digest unstructured, real-world discussion data in seconds!

## Features
*   **Live Data Fetching:** Pulls the top trending stories and comments directly from the public Hacker News Firebase API.
*   **Anthropic Integration:** Uses the `anthropic` Python SDK to feed the comment data to `claude-3-5-sonnet-20241022`.
*   **Prompt Engineering:** A custom prompt that asks Claude to categorize stories, summarize sentiment, and extract "The Hot Take" from the discussion.
*   **Rich Rendering:** Uses IPython's display capabilities to beautifully render Claude's markdown output directly inside the notebook.

## Getting Started

### Prerequisites
You need Python installed, and you will need an API key from Anthropic.

### Installation
1. Clone this repository to your local machine.
2. Install the required dependencies inside your environment:
   ```bash
   pip install anthropic python-dotenv jupyter
   ```
3. Create a `.env` file in the root directory and add your Anthropic API key:
   ```env
   ANTHROPIC_API_KEY=your_api_key_here
   ```

### Usage
1. Open `0002_hacker_news_analyst.ipynb` in your preferred Jupyter environment (VS Code, JupyterLab, etc.).
2. Run all the cells sequentially.
3. At the bottom, you'll see a beautifully formatted Markdown report that you can easily copy and share!

## Tip
You can modify the `limit=3` parameter inside the `get_top_hn_stories` function to pull 5 or 10 stories if you want a longer, more comprehensive report.
