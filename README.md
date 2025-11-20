# AI Decision Council

This project implements an advanced AI-driven decision-making workflow using **LangGraph** and **Google Gemini**. It simulates a "council" of specialized AI agents that collaborate, debate, and refine a proposal through multiple rounds of iteration to produce a high-quality, well-reasoned decision or solution.

## Overview

The system is designed as a state graph where different nodes represent distinct AI personas (agents). These agents work together to answer a user's question or solve a problem. The workflow includes a feedback loop where proposals are critiqued, scored, and refined until they meet a quality threshold.

### The Council Agents

1.  **Context Builder**: Analyzes the user's request to define key decision criteria and context.
2.  **Strategist**: Generates a high-level strategic proposal or solution.
3.  **Critic**: Identifies risks, flaws, and logical fallacies in the proposal.
4.  **Researcher**: Simulates gathering external evidence and precedents to support or refute the arguments.
5.  **Analyst**: Weighs the proposal, critique, and evidence to assign a numeric quality score (0-100).
6.  **Rebuttal**: If the score is low, provides specific guidance to the Strategist for the next round of improvements.
7.  **Synthesizer**: Compiles the final approved proposal into a coherent recommendation.
8.  **QA (Quality Assurance)**: Performs a final validation of the response for clarity and consistency.

## Workflow

1.  **Input**: The process starts with a user question.
2.  **Drafting**: The Strategist creates an initial proposal.
3.  **Review**: The Critic and Researcher provide feedback and evidence.
4.  **Scoring**: The Analyst scores the current proposal.
5.  **Decision Gate**:
    *   **Pass (Score >= 75)**: The proposal moves to the Synthesizer and QA for final output.
    *   **Fail (Score < 75)**: The Rebuttal agent generates guidance, and the workflow loops back to the Strategist for another round.
    *   **Max Rounds**: If the maximum number of rounds (default: 5) is reached, the current best version is accepted to prevent infinite loops.

## Prerequisites

*   Python 3.x
*   Jupyter Notebook
*   A Google Cloud Project with the Gemini API enabled.

## Installation

1.  Clone this repository.
2.  Install the required Python packages:
    ```bash
    pip install langchain langgraph langchain-google-genai jupyter
    ```
    *(Note: You may need additional dependencies based on your specific environment setup.)*

## Configuration

1.  Create a `sample.env` file in the root directory (or use the existing one) and add your API keys:
    ```env
    GOOGLE_API_KEY='your_google_api_key_here'
    LANGSMITH_API_KEY='your_langsmith_key_here' # Optional, for tracing
    LANGSMITH_TRACING=true
    ```
    *Note: The code looks for `sample.env` to load the `GOOGLE_API_KEY`.*

## Usage

1.  Open the `decisioncouncil.ipynb` notebook in VS Code or Jupyter Lab.
2.  Run the cells to initialize the agents and the graph.
3.  Execute the workflow with your specific question or problem statement.

## Project Structure

*   `decisioncouncil.ipynb`: The main Jupyter Notebook containing the agent definitions, graph logic, and execution code.
*   `ai_council_graph.txt`: A text representation of the graph structure.
*   `sample.env`: Template for environment variables.
