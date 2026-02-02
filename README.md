AI-Powered Multi-Agent Personal Assistant

A production-oriented multi-agent AI system built using LangGraph and local LLMs via Ollama, designed to help engineers and students plan goals, research information, execute tasks, maintain long-term memory, and verify outputs through self-reflection.

Problem Statement

Engineers and students often manage multiple parallel activities such as learning new technologies, researching topics, executing technical tasks, and making decisions.
Single-agent AI assistants lack structured planning, persistent memory, and reliability mechanisms.

This project addresses these limitations by implementing a state-based multi-agent architecture where specialized agents collaborate autonomously, powered by locally hosted LLMs for privacy, cost-efficiency, and deployment flexibility.

Core Features

Autonomous goal decomposition using a Planner Agent

Multi-agent orchestration with LangGraph

Local LLM inference using Ollama

Long-term semantic memory via vector embeddings

Tool-based task execution (scripts, APIs)

Output verification and hallucination detection

Modular, extensible architecture

Agents Overview
Agent	Responsibility
Planner Agent	Converts user goals into structured task plans
Research Agent	Retrieves grounded, relevant information
Execution Agent	Executes code, scripts, and APIs
Memory Agent	Stores and retrieves long-term contextual memory
Critic Agent	Validates correctness and confidence
Architecture
User Input
   ↓
Planner Agent
   ↓
LangGraph State Machine
   ↓
Research / Execution / Memory Agents
   ↓
Critic Agent (Validation)
   ↓
Final Output + Memory Update

Tech Stack

LangGraph – multi-agent orchestration

LangChain – LLM tooling and prompt management

Ollama – local LLM inference

Open-source LLMs (LLaMA, Mistral, etc.)

FAISS / Vector Database – long-term memory

FastAPI – backend API

Python

Project Structure
ai-multi-agent-personal-assistant/
├── agents/            # Agent implementations
├── orchestration/     # LangGraph workflows
├── tools/             # External tools
├── memory/            # Vector memory
├── api/               # FastAPI layer
├── config/            # Prompts & settings
├── tests/             # Tests
└── README.md

Setup (Local)
1. Install Ollama

Download and install Ollama from:
https://ollama.com

Pull a model:

ollama pull llama3

2. Clone Repository & Install Dependencies
git clone https://github.com/your-username/ai-multi-agent-personal-assistant.git
cd ai-multi-agent-personal-assistant
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

3. Environment Configuration

Create a .env file:

OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3

Current Status

 Repository structure

 System design

 Planner Agent

 Research Agent

 Execution Agent

 Memory Agent

 Critic Agent

 API deployment

Intended Use Cases

Learning planner for students

Research assistant for engineers

Task automation with persistent memory

Decision support with self-verification