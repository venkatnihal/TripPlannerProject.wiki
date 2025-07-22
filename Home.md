Welcome to the TripPlannerProject wiki!

This Wiki serves as a comprehensive guide for the Trip Planner Agent, developed using CrewAI.

Overview

The `TripPlannerProject` aims to provide an intelligent agent capable of planning detailed travel itineraries, including flights, accommodations, and activities, based on user-defined parameters like destination, dates, and budget.

main Features

* Intelligent Trip Planner: Leverages Large Language Models (LLMs) to generate personalized itineraries.
* API Integration: Connects with real-world travel APIs for up-to-date flight, hotel, and activity information.
* Modular Design: Built with CrewAI, allowing for distinct agents and tools.

Getting Started (for Users/Developers)

 1. Local Setup

To run this project locally, follow these steps:

* Clone the repository:**
    ```bash
    git clone [https://github.com/venkatnihal/TripPlannerProject.git](https://github.com/venkatnihal/TripPlannerProject.git)
    cd TripPlannerProject
    ```
* Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    # On Windows: .\venv\Scripts\activate
    # On macOS/Linux: source venv/bin/activate
    ```
* Install dependencies:**
    ```bash
    pip install -e .
    # Or: pip install -r requirements.txt
    ```
* Configure API Keys:**
    * Obtain API keys from your chosen travel service providers (e.g., OpenAI, Google Flights API, Expedia, etc.).
    * Create a `.env` file in the root of your project (e.g., `C:\Users\venka\TripPlannerProject\.env`).
    * Add your API keys to this file (e.g., `OPENAI_API_KEY="sk-..."`, `FLIGHT_API_KEY="your_key"`).
    * **Important:** This file is in `.gitignore` and should never be committed to Git.

 2. Running the Trip Planner Agent

(Assuming you have a `crew_app.py` or similar file in your main project)

* **Make sure your virtual environment is active.**
* **Execute the main application:**
    ```bash
    python crew_app.py
    ```
    (Adjust `crew_app.py` to your actual main script name)

 Tool Details (`TripPlannerTool`)

The core functionality is encapsulated in the `TripPlannerTool`, located at `src/trip_planner_tool/tool.py`. This tool:
* Interacts with flight APIs via `_search_flights`.
* Interacts with accommodation APIs via `_search_accommodations`.
* Interacts with activity APIs via `_suggest_activities`.

 Contributing

We welcome contributions! Please refer to our [Contributing Guide](CONTRIBUTING.md) (if you create one later) for details.

---
_Last Updated: [Current Date, e.g., July 22, 2025]_
