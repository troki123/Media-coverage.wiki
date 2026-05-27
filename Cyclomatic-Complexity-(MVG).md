MVG sample:

```
logger = logging.getLogger(__name__)
class GeminiSumarize:
    def __init__(self):
        # api_key="API_KEY_HERE"
        api_key = os.environ.get("GOOGLE_API_KEY")
        self.client = genai.Client(api_key=api_key)
        self.primary_model = "gemini-2.5-flash"
        self.fallback_model = "gemini-2.5-flash-lite"

    def _generate_with_fallback(self, prompt: str):
        try:
            logger.info(f"Sending prompt to primary model: {self.primary_model}")

            response = self.client.models.generate_content(
                model=self.primary_model,
                contents=prompt
            )
            return response, self.primary_model
        except Exception as e:
            if "503" in str(e):
                logger.warning(f"503 Error on {self.primary_model} — switching to fallback model...")
                try:
                    response = self.client.models.generate_content(
                        model=self.fallback_model,
                        contents=prompt
                    )
                    return response, self.fallback_model
                except Exception as e2:
                    logger.error(f"Fallback model {self.fallback_model} also failed: {e2}", exc_info=True)
                    return None, None
            else:
                logger.error(f"Unexpected Gemini API error: {e}", exc_info=True)
                return None, None
    def get_summary(self,  article_text: str = None) -> str:
        """
        structured_prompt = (
            ...
        )
        """
        structured_prompt = "Napravi mi samo jedan cvijet, ali sa ASCII znakovima"
        response, koristen_model = self._generate_with_fallback(structured_prompt)
        if response and response.text:
            logger.info(f"Successfully generated summary using model: {koristen_model}")
            return response.text + "\n" + str(datetime.now(timezone.utc).strftime("%d-%m-%Y"))
        else:
            logger.error("Failed to get response text from Gemini.")
            return "Gemini AI is too busy. Try again later."

```


From P to 1,
From 1 to 2,
From 2 to 3 (Evaluating the condition),
From 3 to 4 (If the condition evaluates to True),
From 3 to 6 (If the condition evaluates to False / via else),  
From 4 to K (Function exits via return)From 6 to K (Function exits via return),


<img width="1052" height="1820" alt="mermaid-diagram-2026-05-27-134608" src="https://github.com/user-attachments/assets/1b1a5b89-71dc-4b73-a1d4-963bc62059af" />

Using the Graph Formula
The formula based on graph theory is:
  M = E - V + 2P
Where:E (Number of edges): 7 (P→1, 1→2, 2→3, 3→4, 3→6, 4→K, 6→K)
V (Number of nodes): 7 (P, 1, 2, 3, 4, 6, K)
P (Number of connected components): 1   
M = 7 - 7 + 2 * 1 = 2

Using Predicate Nodes (Decision Points)
The alternative formula counts the number of decision points in the code:
  M = 1 + number of branching conditions
In this specific function, there is exactly one conditional branch (if response and response.text:).  
M = 1 + 1 = 2

<img width="1036" height="424" alt="image" src="https://github.com/user-attachments/assets/f8d351ed-14b2-4d7d-bf4b-49a93f94c37c" />


