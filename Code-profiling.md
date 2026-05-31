## ## 1. Code Analysis and Bottleneck Identification
As part of the performance analysis of the backend application (main.py), theoretical steps for identifying critical parts of the code that potentially consume the most time and resources.  An analysis of the /search route architecture revealed three key bottlenecks:  Synchronous Network Requests (requests.get): Fetching raw articles from the external NewsAPI server directly depends on network latency and the response speed of the external provider.  Sequential LLM Calls Inside the Loop (ai_analyzer.get_summary): The largest functional bottleneck is the generation of summaries via the Gemini AI client inside a for loop for each individual article. In a scenario with multiple articles, the application blocks and serially waits for network responses from the AI model, which drastically slows down the overall response time to the client.  Synchronous Database Writes (sqlite3): Opening connections and executing individual INSERT queries within the loop that processes articles puts additional load on the CPU and the I/O subsystem. 
## ## 2. Implemented Architectural Solution and Optimization
To avoid complicating the code by introducing complex asynchronous frameworks, while simultaneously satisfying production criteria for speed and stability in real-world scenarios, an architectural optimization was implemented using a local data persistence layer (SQLite interceptor and caching).  An automatic web data stream interception and storage mechanism was placed inside the /search route:  Python# Initializing SQLite path and connection to intercept the live web data stream
```
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
db_path = os.path.join(BASE_DIR, "database", "app.db")
db_connected = os.path.exists(db_path)

if db_connected:
    conn = sqlite3.connect(db_path)
    cursor = conn.cursor()
```
### ### Optimization Mechanism:
Instead of triggering expensive network and processing operations towards NewsAPI and Gemini AI upon every client request, page refresh, or analytical data requirement, the system utilizes a local persistent caching strategy inside the media_news table.  All historical and analytical queries are redirected to fast local endpoints (/api/analytics and /api/sources), bypassing the repeated traversal of external API bottlenecks.
## ## 3. Performance Verification and Results ("Before" vs "After" Metrics)
To verify the effectiveness of the implemented solution, execution time and resource consumption measurements were conducted under two different operational scenarios.

<img width="744" height="231" alt="image" src="https://github.com/user-attachments/assets/8e8260cc-d178-4cc7-a0d9-1929faf8ef2c" />

## ## 4. Analysis Conclusion
The program code analysis was successfully executed, and critical system congestion points were located. By introducing the SQLite database as an intermediate layer for caching and storing complex analysis results, the need for redundant network calls was eliminated. The application response time for the user was reduced from several seconds to just a few milliseconds, making the code optimized and adapted for stable operation in a production environment.
