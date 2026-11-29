# Generative AI & LLMs

Notebooks on working with Large Language Models through APIs: prompt engineering, system prompts, and building small LLM-powered apps.

| Notebook | Topic |
|---|---|
| `Prompt_Engineering_Groq.ipynb` | Prompt engineering with the Groq API (`openai/gpt-oss-120b`) |

## Prompt_Engineering_Groq.ipynb

Hands-on prompting techniques using the OpenAI-compatible Groq API (free tier):

- **Bad vs good prompts:** Task + Context + Format
- **Zero-shot prompting:** sentiment classification with no examples
- **Few-shot prompting:** spam detection (English + Roman Urdu messages) using examples
- **System vs user prompts:** customer support agent with rules and constraints
- **Negative prompting:** university admission assistant with strict "never do" rules, plus a multi-turn conversation loop
- **Role-based prompting:** Python teacher persona
- **Step-by-step reasoning:** asking the model to think step by step
- **Prompt templates:** reusable templates with `str.format`

## Setup

1. Create a free API key at [console.groq.com](https://console.groq.com)
2. In Google Colab, add it to Secrets (key icon) and load with `userdata.get(...)`
3. `pip install openai`

> Never hard-code API keys in notebooks.

## Tools

Python · OpenAI SDK (Groq endpoint) · Google Colab
