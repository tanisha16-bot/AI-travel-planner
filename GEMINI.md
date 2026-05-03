# AI Travel Planner Plus - Project Context

This project is an advanced AI-powered travel planning application that generates personalized itineraries using a multi-agent system powered by Google Gemini and the Agno (formerly Phidata) framework.

## Project Overview

- **Purpose:** To automate the process of travel research, planning, weather analysis, and logistics optimization to create comprehensive, personalized travel itineraries.
- **Main Technologies:**
  - **Frontend:** Streamlit
  - **AI Orchestration:** Agno (Agent framework)
  - **LLM:** Google Gemini (gemini-2.5-flash)
  - **Search:** DuckDuckGo (via `duckduckgo-search`, no API key required)
  - **Weather:** Open-Meteo API (free, no API key required)
  - **Utilities:** `beautifulsoup4` (scraping), `icalendar` (ICS generation), `requests`.

## Architecture

The application uses a **Multi-Agent Architecture** with 5 specialized agents:

1.  **Researcher Agent:** Uses DuckDuckGo to search for destinations, activities, and accommodations.
2.  **Weather Agent:** Analyzes weather data from Open-Meteo to provide daily summaries and packing tips.
3.  **Logistics Agent:** Plans optimal routes and transportation modes between activities.
4.  **Planner Agent:** Synthesizes all information into a time-structured day-by-day itinerary.
5.  **Activities Agent:** Extracts activities from the itinerary and finds booking links (Viator, GetYourGuide, etc.).

## Building and Running

### Prerequisites
- Python 3.8+
- Gemini API Key

### Installation
```bash
pip install -r requirements.txt
```

### Running the Application
```bash
streamlit run travel_agent.py
```
The application will be available at `http://localhost:8501`.

## Development Conventions

- **Agent Framework:** Uses the `agno` library. Agents are defined with specific roles and instructions.
- **Async Execution:** Uses `ThreadPoolExecutor` with timeouts (`run_agent_with_timeout`) to prevent hanging on slow API calls.
- **Token Management:** Implements `truncate_content` to stay within LLM token limits and reduce costs.
- **Search Logic:** `duckduckgo_search` enriched with `BeautifulSoup` for better snippet quality.
- **Logging:** Contains a `debug_log` function for internal debugging (currently hardcoded to a specific local path).

## Key Files

- `travel_agent.py`: The main entry point containing the Streamlit UI and agent logic.
- `requirements.txt`: Python dependencies.
- `Readme.md`: Comprehensive documentation for users.
- `TUTORIAL.md`: Detailed guide explaining the architecture and concepts.
- `GEMINI.md`: (This file) Instructional context for Gemini CLI.

## Testing
There are currently no automated tests. Verification is performed by running the Streamlit app and observing the generation process.

## TODOs / Future Enhancements
- [ ] Multi-destination trip planning.
- [ ] Hotel booking integration.
- [ ] Flight price checking.
- [ ] Interactive map visualization.
- [ ] GitHub MCP Integration for faster processing.
