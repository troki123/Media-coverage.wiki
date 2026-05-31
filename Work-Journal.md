### 23. 5. 2026.
* Implemented Global Exception Handling
* Created core folder:
   * Moved Logger to core folder
   * Moved Global Exception Handler to core folder 

### 22. 5. 2026.
* Implemented Logger

### 17.5.2026
* AI summary functionality has been moved into the GeminiSummarize class
* api_key, client, primary_model, and fallback_model are now class variables
* The implementation of the Gemini model selection logic, including response retrieval, has been moved into the _generate_with_fallback(self, prompt) method.
* The get_summary method accepts a string parameter containing the article text. It includes a local variable called structured_prompt to obtain the desired response format from Gemini. The method calls _generate_with_fallback(), and if a response is received, it returns the response as text; otherwise, it returns "Response was not received"

### 16. 5. 2026.
* Renamed fetch_data.py to main.py
* Ai summary logic turned to class, imported to main.py, Made in to a endpoint route in api

### 15. 3. 2026
* Started frontend development and created project structure
### 2. 4. 2026
* Written the initial code for sending requests to gemini and newsapi.
* Got access to the newsapi api key
### 6. 4. 2026.
* Made some revision to the code.
* Created a new branch for testing if the python code is working.
* Got access to gemini api key
### 7. 4. 2026
* Updated the python code, it now uses an updated gemini version
* Team meeting in the library
### 13. 4. 2026
* Fixed a bug that caused all the requests for gemini 2.5 to be spent
### 15. 4. 2026.
* Team meeting
* Added .gitignore to main
* Improved frontend design and updated repository structure
### 18. 4. 2026.
* Implemented tab-based navigation logic and created Analytics and Sources views
### 21. 5. 2026.
* Added additional filters from the newsapi library(will show newest related articles, will show articles only in english)
### 29. 6. 2026.
* Integrated the content extraction module with the SQLite media_news database schema
* Tested SQLite local database integration using the sqlite3 CLI tool to verify structured storage consistency
### 30. 5. 2026.
* Team meeting related to the finishing of the project
* Started to work on code that will extract the contents of news articles
### 31. 5. 2026.
* Brought the frontend layout and UI component states to their final production-ready state