# Generative AI & LLMs

Notebooks on working with Large Language Models through APIs: how LLMs work (tokens, temperature, context), prompt engineering, and building reliable LLM-powered code.

| Notebook | Topic |
|---|---|
| `01_LLM_Basics_Groq.ipynb` | Tokenization, temperature, context window, hallucination |
| `02_Prompt_Engineering_Groq.ipynb` | Zero-shot, few-shot, system prompts, role prompting, templates |
| `03_API_Streaming_JSON_Groq.ipynb` | API response metadata, streaming, JSON output, Pydantic validation, retry logic |

## 01_LLM_Basics_Groq.ipynb

Core LLM concepts, demonstrated with the Groq API (`openai/gpt-oss-120b`):

- **Tokenization:** how text (including Urdu) is split into tokens using `tiktoken`
- **Temperature:** same prompt at temperature 0 vs 1.2 (deterministic vs creative output)
- **Context window:** LLMs are stateless, so the full conversation history must be sent with every request
- **Hallucination:** the model invents a summary for a book that doesn't exist; a system prompt ("only answer if sure") reduces this

## 02_Prompt_Engineering_Groq.ipynb

Hands-on prompting techniques:

- **Bad vs good prompts:** Task + Context + Format
- **Zero-shot prompting:** sentiment classification with no examples
- **Few-shot prompting:** spam detection (English + Roman Urdu) using examples
- **System vs user prompts:** customer support agent with rules and constraints
- **Negative prompting:** university admission assistant with strict "never do" rules and a multi-turn conversation loop
- **Role-based prompting:** Python teacher persona
- **Step-by-step reasoning:** asking the model to think step by step
- **Prompt templates:** reusable templates with `str.format`

## 03_API_Streaming_JSON_Groq.ipynb

Using the LLM API reliably in real code:

- **Response metadata:** token usage (`prompt_tokens`, `completion_tokens`) and `finish_reason` (`stop` vs `length`)
- **Streaming:** printing the answer word by word as it is generated
- **Structured output:** extracting data from text as valid JSON using `response_format={"type": "json_object"}`
- **Validation with Pydantic:** checking types and catching invalid data with `BaseModel`
- **Retry logic:** `try / except` loops with `time.sleep` to handle failures
- **Student profile assistant:** sending JSON data to the model to generate a short introduction

## Setup

1. Create a free API key at [console.groq.com](https://console.groq.com)
2. In Google Colab, add it to Secrets (key icon) and load it with `userdata.get(...)`
3. `pip install openai tiktoken pydantic`

> Never hard-code API keys in notebooks.

## Tools

Python · OpenAI SDK (Groq endpoint) · tiktoken · Pydantic · Google Colab
