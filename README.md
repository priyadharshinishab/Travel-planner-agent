# Travel-planner-agent
This project was developed during the Modern AIML Workshop conducted by IBM Experts at Kurukshetra'26, Anna University.
Project Architecture

The system follows an Agentic AI workflow where a language model acts as a reasoning engine and dynamically decides when to call external tools.

Workflow:

User Query → LLM Reasoning → Tool Selection → External Data Retrieval → Final Travel Plan

The assistant processes the user request, selects the most appropriate tool, retrieves information, and integrates the results to generate a complete itinerary.

The project uses LangGraph, a graph-based orchestration framework, to manage interactions between the AI model and the tools.
Technologies Used

The project combines several modern AI development frameworks and APIs:

Core Technologies

LangChain – Framework for building LLM applications

LangGraph – Graph-based AI agent orchestration

OpenAI GPT-4.1 – Large Language Model for reasoning and response generation

Google Colab – Development environment for running the notebook

External Tools and APIs

DuckDuckGo – Used for retrieving restaurant and event information

Wikipedia – Used for retrieving location and cultural information

Open-Meteo – Used for retrieving weather forecasts

GitHub Models API – Used to access the language model for inference
Key Features

The AI Travel Planner includes several intelligent features:

Personalized Travel Planning
The assistant generates customized travel plans based on user inputs such as interests, budget, transportation preferences, and trip duration.

Tool-Augmented AI Reasoning
The model can dynamically call tools to retrieve information about weather conditions, tourist attractions, restaurants, and nightlife events.

Multi-step Decision Making
The assistant follows a reasoning loop where it analyzes the query, retrieves information using tools, and integrates the results to produce a final response.

Structured Travel Itinerary
The final output includes daily travel activities, recommended locations, dining suggestions, cultural experiences, and estimated budget allocation.
A user planning a trip to New York City for one week can specify interests such as art, food, and nightlife, along with a budget. The AI assistant retrieves weather information, recommends museums and cultural locations, suggests restaurants, and proposes nightlife activities.

Example recommendations include visiting the Museum of Modern Art, exploring galleries in Chelsea, experiencing Brooklyn’s food scene, and attending nightlife events in Manhattan.
Learning Outcomes

This project demonstrates several advanced AI engineering concepts:

Building LLM-powered AI agents

Integrating external APIs with language models

Implementing tool-based reasoning workflows

Designing graph-based AI systems using LangGraph

Developing practical Agentic AI applications
