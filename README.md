# AI-Engineering

A hands-on learning repository covering **Machine Learning**, **Deep Learning**, **Generative AI** and **Agentic AI**, from linear regression to CNNs, Hugging Face Transformers, LLM APIs, LangGraph agents and n8n workflows. Each notebook or project focuses on a core concept, built step by step.

## 📁 Repository Structure

| Folder | What's inside |
|---|---|
| [`ML/`](./ML) | Linear & logistic regression, decision trees, cross-validation, feature engineering, hyperparameter search |
| [`DL/`](./DL) | Perceptron, ANN / MLP, CNN, transfer learning, BERT fine-tuning, Hugging Face pipelines |
| [`GENAI/`](./GENAI) | LLM basics, prompt engineering, streaming, structured JSON output, Pydantic validation |
| [`LANGGRAPH/`](./LANGGRAPH) | LangGraph agents: tool calling, memory, streaming |
| [`N8N/`](./N8N) | No-code AI workflows built with n8n |
| [`N8N`](./DeployGuard) | Predicts deployment failure risk: PyTorch model, FastAPI, n8n alerts and a web app | [Live app](https://deployguard.ai.studio/) |

## ⭐ Highlights

| Notebook / Project | What it does | Result |
|---|---|---|
| `DL/Transfer_Learning_VGG16_FMNIST.ipynb` | Pretrained VGG16 (frozen conv layers + custom classifier) on Fashion-MNIST | 90.25% test accuracy |
| `DL/Fine_Tuning_BERT_IMDB.ipynb` | Fine-tunes `bert-base-cased` for IMDB sentiment classification with Hugging Face `Trainer` | Trained on 25k reviews |
| `DL/HuggingFace_Pipelines_Demo.ipynb` | Encoder, decoder and encoder-decoder models (BERT, DistilBERT, GPT-2, T5, BART) | Inference demos |
| `GENAI/02_Prompt_Engineering_Groq.ipynb` | Zero-shot, few-shot, system and role prompting with the Groq API | Prompting techniques |
| `GENAI/03_API_Streaming_JSON_Groq.ipynb` | Streaming, structured JSON output, Pydantic validation, retry logic | Reliable LLM API usage |
| `LANGGRAPH/01_LangGraph_Agent_Chatbot.ipynb` | Agent with web search, math and Gmail tools, plus conversation memory | Tool-using chatbot |
| `N8N/Career-Scholarship-Matcher` | AI Career & Scholarship Matcher workflow | n8n automation |
| `ML/03_LogisticRegression.ipynb` | EDA, IQR outlier handling, encoding and logistic regression for credit default prediction | — |

## 🧠 Topics Covered

**Machine Learning:** Linear Regression, Logistic Regression, Decision Trees, Cross-Validation, Feature Engineering, GridSearchCV & RandomizedSearchCV

**Deep Learning:** Perceptron & logic gates, ANN, Multi-Layer Perceptron (MLP), CNN, Transfer Learning, Fine-tuning, Transformers (encoder / decoder / encoder-decoder)

**Generative AI:** Tokenization, temperature, context window, hallucination, prompt engineering (zero-shot, few-shot, system prompts, templates), streaming, structured JSON output, Pydantic validation

**Agentic AI:** LangGraph state graphs, tool calling, agent loops, conversation memory, streaming, no-code workflows with n8n

## 🛠️ Tech Stack

Python · PyTorch · torchvision · Hugging Face Transformers & Datasets · Groq API · LangGraph · LangChain · Tavily · n8n · tiktoken · Pydantic · scikit-learn · pandas · NumPy · matplotlib · seaborn

## 🚀 Getting Started

```bash
git clone https://github.com/AAMINABIBI/AI-engineering.git
cd AI-engineering
pip install pandas numpy matplotlib seaborn scikit-learn torch torchvision transformers datasets openai tiktoken pydantic langgraph langchain langchain-groq langchain-tavily jupyter
jupyter notebook
```

GPU-based notebooks were run on Google Colab. GenAI notebooks need a free Groq API key (see `GENAI/README.md`). The LangGraph notebook is written for Google Colab and uses Colab secrets (see `LANGGRAPH/README.md`). Datasets are either loaded inside the notebook or expected in the same folder as the notebook.

## 🗺️ Roadmap

- [ ] Add evaluation metrics (confusion matrix, precision/recall) to DL notebooks
- [ ] Use data augmentation to reduce overfitting in transfer learning
- [ ] Fine-tune a pretrained model on a custom dataset
- [ ] Build a RAG (Retrieval-Augmented Generation) project
- [ ] Add a confirmation step before the LangGraph agent sends email
- [ ] Add `requirements.txt`

## 👩‍💻 Author

**Aamina Bibi** · Frontend Developer (MERN) & Computer Science graduate
Portfolio: [aaminabibi.github.io/Portfolio](https://aaminabibi.github.io/Portfolio)

> These notebooks are for learning purposes.
