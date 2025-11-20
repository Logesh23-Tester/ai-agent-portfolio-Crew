# AI Agent Swarm - Portfolio Project

## Overview
This project demonstrates a fully autonomous AI Agent Swarm built using **CrewAI** and **Google Gemini 3**. The system orchestrates multiple AI agents to perform complex research and reporting tasks without human intervention.

## Features
- **Autonomous Research**: A dedicated Researcher Agent scours the web for the latest information.
- **Intelligent Analysis**: An Analyst Agent processes data and compiles structured reports.
- **Gemini 3 Integration**: Powered by Google's latest Gemini 3 model for high-speed reasoning.
- **Custom Environment**: Built with a robust Python environment using `litellm` and `google-generativeai`.

## Tech Stack
- **Framework**: [CrewAI](https://crewai.com)
- **Model**: Google Gemini 3 (via `google-generativeai`)
- **Language**: Python 3.10+
- **Orchestration**: Antigravity Workflow

## How to Run
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Logesh23-Tester/ai-agent-portfolio.git
    cd ai-agent-portfolio
    ```

2.  **Install Dependencies:**
    ```bash
    pip install uv
    uv pip install "crewai[google-genai,tools]" python-dotenv litellm
    ```

3.  **Configure Environment:**
    Create a `.env` file in the root directory and add your API keys:
    ```env
    GOOGLE_API_KEY=your_key_here
    SERPER_API_KEY=your_key_here
    MODEL=gemini/gemini-2.0-flash
    ```

4.  **Run the Agent:**
    ```bash
    python -m ai_agent_development.main
    ```

## Project Structure
- `src/ai_agent_development/crew.py`: Defines the agents and tasks.
- `src/ai_agent_development/main.py`: Entry point for execution.
- `src/ai_agent_development/config/`: Configuration files for agents and tasks.

## Author
**Logesh** - [GitHub Profile](https://github.com/Logesh23-Tester)
