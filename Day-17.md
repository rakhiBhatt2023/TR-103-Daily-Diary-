### Day 17 - External API Integration

**Topic:** Weather & News APIs as Tools

**Work Done:**

- Learned how REST APIs work: endpoints, query parameters, headers, JSON responses and status codes.
- Created an account on OpenWeatherMap and generated an API key, then stored it in the `.env` file.
- Created a news API key (NewsAPI / GNews) and stored it securely in the `.env` file.
- Used the `requests` library to call the weather API and parsed the temperature, humidity and conditions from the JSON.
- Wrapped the weather API call in a custom tool with a `city` input parameter.
- Built a news tool that fetches the top headlines by topic or country.
- Formatted the API response into short, clean text so the LLM can use it easily.
- Handled errors such as invalid city name, wrong API key, rate limits, timeouts and empty results.
- Bound both tools to the LLM and tested queries like "What is the weather in Delhi?" and "Give me the latest news on AI".
- Tested a combined query that needs both tools in one request.

**Concepts Covered:**

- **REST API:** A way for programs to exchange data over HTTP using endpoints and JSON.
- **API key:** A secret token used to authenticate requests to an external service.
- **Query parameters:** Values added to the URL to filter or customize the API request.
- **Response parsing:** Extracting only the useful fields from the API's JSON output.
- **Rate limiting:** A limit on how many requests an API allows in a given time.
- **Real-time data:** Live information that the LLM does not have in its training data.

**Learning:**

- Learned how agents fetch real-time data by calling external APIs through tools.
- Understood the importance of error handling and clean output formatting in API-based tools.

---
