* Explination of how the code works
## AI-summary
Our code sends a prompt to a Gemini AI model to generate a response (in this case, ASCII art of a flower). If the main model fails due to a 503 error, it automatically retries using a lighter backup model. Finally, it prints the result if successful or an error message if not.

How does our function do that ? It defines a function that first tries calling gemini-2.5-flash. If an exception occurs, it checks whether the error is a 503 (service unavailable). If so, it retries the same request using gemini-2.5-flash-lite. The function returns the first successful response or None if both attempts fail, and the main script then prints the output accordingly.
## API fetch data summary
