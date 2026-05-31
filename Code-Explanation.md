* Explanation of how the code works

# Backend

## Backend API - main.py
Welcome to the backend infrastructure documentation. This service is a Flask-based REST API designed to handle article searching and orchestrate automated, high-performance batch text summarization utilizing Google Gemini AI.
### 1. Architectural Overview
The system follows a modular, layer-oriented structure that isolates routing, configuration, and heavy AI business logic.

- Routing & Validation Layer (main.py): Acts as the primary orchestrator. It sets up Flask, registers documentation tools, global handlers, and basic query parameter validation.

- AI Service Layer (GeminiSumarize): Encapsulates the token-saving batch pipeline, structural mapping via Pydantic, and automatic 503 model fallbacks.

- Data Layer (init_db.py): Self-initializes and verifies database consistency upon application launch.

### 2. Global Initialization & Configurations
When the application starting script executes, it triggers a chain of setup procedures to ensure core dependencies are up and active:

```text
# System Setup Sequence
setup_logging()           # Configures structured logs across console/files
setup_database()          # Ensures SQLite app.db and media_news table exist
load_dotenv()             # Loads background environmental tokens (API Keys)
register_error_handlers() # Catches unhandled crashes and maps clean JSON responses
```
### 3. API Endpoint Reference
#### 🌐 Search Endpoint
GET /search
Description:
Initiates a global external fetch process targeting incoming media streams and articles based on user-provided text query variables.

Note: The core data parsing implementation for this handler is currently in development.

Query Parameters:


Parameter | Type   | Required | Default    | Description
----------| ------ | -------- | ---------- | ----------------------------------------------
q         | string | No       | technology | Context keyword used for matching targeted feed payloads.

Success Response: 
- Status: 200 OK: 
```text 
JSON
{ 
"uspjeh" 
}
```

#### 🤖 Summary Endpoint
GET /summary
Description:
Triggers the intelligent batch summarization process. It dynamically extracts unsummarized database slices associated with a fixed search_id, chunks them into sets of 10, executes safe JSON-structured queries against Gemini API, and updates local system storage files.

Query Parameters:


Parameter | Type | Required | Default | Description
-- | -- | -- | -- | --
search_id | integer | Yes | None | The target database tracking identifier used to slice pending row articles.

Success Response: 
- Status: 200 OK:
```text
JSON
{
  "message": "Processing complete. Successfully summarized 13 out of 13 articles across dynamic chunks!"
}
```
Error Responses:

- Status: 400 Bad Request (Missing ID)
```text
JSON
{
  "error": "Missing required parameter: search_id"
}
```
- Status: 400 Bad Request (Invalid Data Type)
```text
JSON
{
  "error": "Parameter search_id must be an integer"
}
```
### 4. Internal Mechanics & Third-Party Tooling
#### Automated API Interactive UI (Flasgger)
The project utilizes Flasgger (Swagger UI) to render visual, interactive blueprints of the live backend. Every route contains a structured YAML docstring that exposes input expectations and schema output definitions directly to frontend teams.

Local Documentation Dashboard: 
- http://127.0.0.1:5000/apidocs/
- http:localhost:5000/apidocs/

#### Multi-Origin Access Handling (CORS)
Cross-Origin Resource Sharing (CORS(app)) is globally injected into the instance wrapper. This setting prevents security blocks when alternative user interfaces (e.g., React, Vue, or local extensions) try to execute network tasks against these endpoints.

### 5. Local Execution Guide
#### Prerequisites
Ensure your active virtual environment (venv) contains all pinned system variables within a .env configuration file located at the root directory:

```text
GOOGLE_API_KEY=your_gemini_api_token_here
NEWS_API_KEY=your_news_api_token_here
```

#### Starting the Server
-Activate your local virtual shell framework (venv).

-Run the main routing loop initialization:

```text
python app.py
```
The server will mount on local host address http://127.0.0.1:5000/ with interactive active hot-reloads turned on (debug=True).



## AI-summary
This code implements an AI-powered article summarization system using Google's Gemini API and an SQLite database. The main purpose of the `GeminiSummarize` class is to process multiple news articles, generate structured summaries for them, and store the results directly in the database.

The system uses Pydantic models (`ArticleSummaryItem` and `BatchSummaryResponse`) to define the exact JSON structure that Gemini must return. This ensures that every generated summary is linked to the correct database record through its `row_id`, making the output reliable and easy to process automatically.

When initialized, the class creates a Gemini client using the API key stored in the environment, defines a primary model (`gemini-2.5-flash`) and a fallback model (`gemini-2.5-flash-lite`), and sets the path to the SQLite database. This setup prepares the application for both AI communication and database updates.

The `_generate_with_fallback()` method is responsible for sending prompts to Gemini. It forces the model to return structured JSON according to the predefined Pydantic schema and uses a low temperature setting to reduce randomness. If the primary Gemini model becomes unavailable and returns a 503 error, the method automatically switches to the fallback model. This improves the reliability of the application and reduces the chance of failed summarization requests.

The main processing logic works with batches of articles rather than handling articles one by one. Articles are divided into smaller chunks and sent to Gemini together. For each chunk, a structured prompt is created that instructs Gemini to summarize every article, produce a short paragraph describing the main event, and include exactly three bullet points containing key details.

After Gemini returns a response, the JSON output is parsed and validated. Each summary contains the original database row identifier, allowing the program to match summaries with the correct articles. The generated summaries are then written back into the `summary` column of the `media_news` table using SQL `UPDATE` statements.

Once all article batches have been processed, the application commits the changes to the database and closes the database connection. Throughout the entire process, logging is used to record successful operations, processing progress, API failures, database errors, and model-switching events. This makes monitoring and debugging significantly easier.

Overall, the code provides an automated pipeline that takes article content, generates AI summaries in bulk, handles API failures through a fallback mechanism, and stores the results directly in the database, making large-scale news summarization efficient and reliable.

In short it looks like this: 
```
                            Članci iz baze
                                │
                                ▼
                            Podjela na manje grupe
                                │
                                ▼
                            Gemini API
                                │
                                ▼
                            JSON odgovor
                                │
                                ▼
                            Parsiranje
                                │
                                ▼
                            UPDATE media_news.summary
                                │
                                ▼
                            Commit u bazu
```
## API fetch data
For the collection of news articles, we have chosen to use a free service model from NewsAPI, which allows us to search for articles and give live headlines, search articles up to a month old and allows us 100 requests per day.

For the Python code to be able to receive and send requests to other web applications, we chose to use Flask web framework. Flask was chosen because it provides core features like routing, request handling, template rendering and because of its simplicity. 

As additional help, LLMs like deepseek and chatgpt were used. 
### Fetching News Data
```python
def fetch_news(query):
    url = "https://newsapi.org/v2/everything"
    params = {
        "q": query,
        "pageSize": 10,
        "apiKey": os.getenv("NEWS_API_KEY")
    }

    response = requests.get(url, params=params)
    data = response.json()
    return data["articles"]
```
The way `fetch_news(query)` function works is, it accepts a search term request from a user, then it sends a HTTP request using `requests.get()`. After the program receives a JSON response containing articles, it extracts the relevant article data in function news_summary. 
```python
return jsonify({
     "articles": [
        {"title": a["title"], "url": a["url"]}
        for a in articles
     ],
})
```
* https://newsapi.org/docs
* https://flask.palletsprojects.com/en/stable/
* https://www.geeksforgeeks.org/python/flask-tutorial/

## News search

1. Database Setup: init_db.py

Key feature: Adding a search_id column. This was important so that every "Search" session has its own unique ID (based on a timestamp). This way, all articles found in one go are grouped together, and the database doesn't just become a messy pile of random links.

2. Main Application: app.py
The process follows these steps:

Smart Fetching (Tavily): Instead of using a basic search engine, we used Tavily because it allows us to filter out "noise" right at the source. We configured it to automatically ignore domains like YouTube, Reddit, and Instagram, so we only get actual news or articles.

AI Filtering (Gemini 2.5 Flash): Even though the search is filtered, Gemini acts as the final editor. It reviews the results and ensures only high-quality text sources remain. We instructed the AI to return data in a Title | URL format. Using the | (pipe) symbol makes it super easy for Python to split the text and save it into the database correctly.

Saving the Data: As soon as Gemini generates the list, the program takes the current time as the "Session ID" and commits everything to the SQLite database. It then prints a confirmation in the terminal so we know exactly how many sources were saved.

# Frontend
The frontend provides an interactive dashboard for tracking news and AI-driven analysis. The goal is to present complex media data through a clean, user-friendly interface.

Built with React and Tailwind CSS, the app uses a component-based structure for modularity. Navigation is managed via React state and conditional rendering, allowing smooth transitions between views. The code is structured to easily replace current mock data with live API responses in the next development phase.