# AI Agent System for Code Generation

This project aims to create a system of AI agents that can turn an idea into a deployable program. The system uses Taiga as an interface for managing tasks, n8n for orchestrating the workflow between different agents, and LM Studio to serve local language models.

## Technology Stack

*   **Taiga:** An open-source project management tool used as the user interface for defining tasks and tracking the progress of the AI agents.
*   **n8n:** A workflow automation tool that orchestrates the communication and data flow between Taiga and the AI agents.
*   **LM Studio:** A tool for running and serving local language models, which act as the "brains" of the AI agents.

## Setup

This guide will walk you through setting up the necessary components to get the AI agent system up and running.

### 1. Taiga Setup

1.  **Install Taiga:** Follow the official Taiga documentation to set up a local instance or use their cloud offering.
2.  **Create a Project:** Create a new project in Taiga to manage the tasks for your AI agents.
3.  **Get API Credentials:** You will need to get API credentials to allow n8n to interact with your Taiga instance.

### 2. LM Studio Setup

1.  **Install LM Studio:** Download and install LM Studio from the official website.
2.  **Download a Language Model:** Download a suitable language model for your tasks.
3.  **Start the Local Server:** Start the local server in LM Studio to make the language model available via an API.

### 3. n8n Setup

1.  **Install n8n:** Install n8n using the recommended method for your operating system.
2.  **Import the Workflow:** Import the provided n8n workflow file (`n8n/workflow.json`) into your n8n instance.
3.  **Configure Credentials:** Configure the necessary credentials for Taiga and the local language model in n8n.

## How it Works

1.  **Task Creation:** A new task is created in Taiga, describing the desired program or feature.
2.  **n8n Orchestration:** n8n detects the new task in Taiga and triggers the AI agent workflow.
3.  **AI Agent Processing:** The AI agents, powered by the local language model, process the task, generate the necessary code, and update the task in Taiga with the results.
