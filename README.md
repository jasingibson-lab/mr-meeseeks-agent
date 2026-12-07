[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jasingibson-lab/mr-meeseeks-agent/blob/main/mr_meeseeks_agent.ipynb)
# Mr. Meeseeks AI Agent

A custom, cloud-hosted AI agent built using Hugging Face Transformers, Gradio, and DuckDuckGo Search. 

This project was built to explore the architecture of modern AI agents: combining a local language model, a graphical user interface, and external tools (web search) to create a functional chatbot with a distinct persona.

## 🚀 Features
* **Cloud-Hosted LLM:** Runs the HuggingFaceTB/SmolLM-1.7B-Instruct model on Google Colab's temporary cloud servers.
* **GPU Acceleration:** Detects and utilizes NVIDIA T4 GPUs on Google Colab to dramatically speed up text generation compared to CPU-only environments.
* **Live Web Search:** Automatically queries DuckDuckGo for real-time information if the user's prompt is longer than 3 words.
* **Dynamic Token Limits:** Calculates the maximum allowed response length based on the length of the user's prompt (up to a hard cap), preventing the model from rambling and saving compute.
* **Custom Persona:** Uses a configurable System Prompt to force the AI to adopt the persona of "Mr. Meeseeks" from *Rick and Morty*.
* **Context Window Management:** Implements a custom history-parsing function to handle Gradio's chat history formatting, preventing memory crashes during multi-turn conversations.

## 🧠 Engineering Challenges & Solutions

Building this agent surfaced several real-world AI engineering challenges:

1. **The "Goldfish Memory" Crash (Gradio History):**
   * **The Problem:** The agent would successfully answer the first message, but crash on the second. Gradio's newer updates format chat history as a list of dictionaries (`[{'role': 'user', 'content': 'hello'}]`). When passing this history to the Hugging Face text-generation pipeline, it threw a `TypeError` because the model expected a single text string, not a list of dictionaries.
   * **The Solution:** Implemented an `isinstance(content, list)` check within the chat loop. This dynamically extracts the raw text string from Gradio's dictionary format and manually reconstructs a clean, continuous string prompt (`System: ... \n User: ... \n Assistant: ...`) before feeding it to the model.

2. **Context Overload (Web Search):**
   * **The Problem:** Passing an entire webpage's text into a 1.7B parameter model causes it to hallucinate or time out.
   * **The Solution:** Truncated the DuckDuckGo search results to a maximum of 500 characters per result and limited it to the top 2 results. This ensures the model gets the context it needs without overwhelming its limited parameter space.

## 🛠️ Tech Stack
* **Python** (Core logic)
* **Hugging Face `transformers`** (Model loading and text generation pipeline)
* **Gradio** (Frontend UI and chat interface)
* **DuckDuckGo Search (`duckduckgo_search`)** (Web search integration)

## 💻 How to Run
1. Open the `.ipynb` file in Google Colab.
2. Click **Runtime** -> **Run all**.
3. Wait for the model to download (approx. 3.4GB).
4. Click the public Gradio link generated at the bottom of the cell to open the chat window.
