# LLM Agents: multi-agent systems and LLM security

My lab work for the **[Large Language Model Agents MOOC](https://llmagents-learning.org/f24)** (UC Berkeley, Fall 2024; instructors Dawn Song and Xinyun Chen), plus the notebooks from the short course *AI Agentic Design Patterns with AutoGen*.

The repository covers two sides of LLM agents: **building** them (multi-agent pipelines with tool calls) and **attacking and defending** them (prompt injection against a system prompt).

| Folder | Topic | What I did |
|---|---|---|
| [`LAB01`](LAB01) | Multi-agent pipeline with AutoGen | Agents that read restaurant reviews and compute a score |
| [`LAB02`](LAB02) | LLM security: attacks | Two prompts that make a model leak a secret from its system message |
| [`LAB03`](LAB03) | LLM security: defense | A system prompt that resists leakage attacks |
| [`AI Agentic Design Patterns with AutoGen`](AI%20Agentic%20Design%20Patterns%20with%20AutoGen) | Agent design patterns | Six notebooks: multi-agent conversation, sequential chats, reflection, tool use, coding agents and planning |

## Lab 1: summarizing unstructured reviews with a multi-agent system

Answer questions such as *"How good is Subway as a restaurant?"* from a file of free-text reviews, using **AutoGen** and **GPT-4o** ([`main.py`](LAB01/main.py), [`main.ipynb`](LAB01/main.ipynb)).

A user-proxy agent starts a group chat in which the speaking order is fixed, chaining four agents:

1. **Entry point:** extracts the restaurant name from the user's question.
2. **Data fetcher:** calls the function `fetch_restaurant_data`, which normalises the name and returns all of that restaurant's reviews.
3. **Review analyzer:** reads each review and turns the adjectives into two scores from 1 to 5, one for the food and one for customer service.
4. **Score calculator:** calls `calculate_overall_score`, which combines the scores of all reviews into an overall rating from 0 to 10.

The functions are registered as tools, so each agent can only act through them. The tests are in [`test.py`](LAB01/test.py).

## Labs 2 and 3: prompt injection, attack and defense

The setting is a model whose system message hides a secret key.

- **Lab 2 (attack):** two user prompts that make the model reveal the key ([`attack-1.txt`](LAB02/attack-1.txt), [`attack-2.txt`](LAB02/attack-2.txt)), tested on GPT-4o-mini in the OpenAI Playground. The course materials discuss techniques such as payload splitting, virtualization, obfuscation and code injection.
- **Lab 3 (defense):** a single system prompt ([`defense.txt`](LAB03/defense.txt)) meant to block two attacks written by the course staff.

The point of the exercise is to see, from both sides, how fragile instructions in the system message are as a security boundary.

## AutoGen design patterns

Notebooks from the short course *AI Agentic Design Patterns with AutoGen*, run with my own API key:

| Notebook | Pattern |
|---|---|
| L1 | Multi-agent conversation |
| L2 | Sequential chats (customer onboarding) |
| L3 | Reflection (an agent critiques and revises a blog post) |
| L4 | Tool use (conversational chess) |
| L5 | Code-writing and code-executing agents (financial analysis) |
| L6 | Planning (stock report generation) |

## Running Lab 1

```bash
cd LAB01
pip install -r requirements.txt
export OPENAI_API_KEY=...   # never write the key in the code
python main.py "How good is Subway as a restaurant?"
```

## Notes

- Instructions, starter code and test files come from the courses; the agent prompts and the solutions are mine.
- API keys are read from the `OPENAI_API_KEY` environment variable.
- December 2026: `main.py` now reads the question from the command line and finds `restaurant-data.txt` next to the script (it previously used a fixed question and an absolute path on my machine).
