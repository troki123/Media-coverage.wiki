* Explanation of how the code works

# Backend

## Backend API - main.py


## AI-summary
Our code sends a prompt to a Gemini AI model to generate a response (in this case, ASCII art of a flower). If the main model fails due to a 503 error, it automatically retries using a lighter backup model. Finally, it prints the result if successful or an error message if not.

How does our function do that ? It defines a function that first tries calling gemini-2.5-flash. If an exception occurs, it checks whether the error is a 503 (service unavailable). If so, it retries the same request using gemini-2.5-flash-lite. The function returns the first successful response or None if both attempts fail, and the main script then prints the output accordingly.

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

## Frontend
The frontend provides an interactive dashboard for tracking news and AI-driven analysis. The goal is to present complex media data through a clean, user-friendly interface.

Built with React and Tailwind CSS, the app uses a component-based structure for modularity. Navigation is managed via React state and conditional rendering, allowing smooth transitions between views. The code is structured to easily replace current mock data with live API responses in the next development phase.