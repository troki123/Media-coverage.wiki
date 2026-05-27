### 17.5.2026
* AI summary functionality has been moved into the GeminiSummarize class
* api_key, client, primary_model, and fallback_model are now class variables
* The implementation of the Gemini model selection logic, including response retrieval, has been moved into the _generate_with_fallback(self, prompt) method.
* The get_summary method accepts a string parameter containing the article text. It includes a local variable called structured_prompt to obtain the desired response format from Gemini. The method calls _generate_with_fallback(), and if a response is received, it returns the response as text; otherwise, it returns "Response was not received"
### 17.4.2026
* Created a new sub-issue
* Updated the projects dokumentation
### 15.4.2026
* We had a project team meeting
* Made a pull request for the updated code file where we added another exception for when  an 503 error could occour do to data overflow
### 8.4.2026
* We created our file for the Ai code and got access to the Gemini Api KEY
* We preformed tests with Gemini api so it cound run smothly, we fixed and updated the code a bit
* We made two new sub-issues
### 3.4.2026
* Had our first meeting in regards to our task in the project
* Planned how we are going to finish our task