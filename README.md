# AI-Engineering

A hands-on learning repository covering **Machine Learning**, **Deep Learning** and **Generative AI**, from linear regression to CNNs, transfer learning, Hugging Face Transformers and LLM APIs. Each notebook focuses on one core concept, built step by step with Python.

## 📁 Repository Structure

| Folder | What's inside |
|---|---|
| [`ML/`](./ML) | Linear & logistic regression, decision trees, cross-validation, feature engineering, hyperparameter search |
| [`DL/`](./DL) | Perceptron, ANN / MLP, CNN, transfer learning, BERT fine-tuning, Hugging Face pipelines |
| [`GENAI/`](./GENAI) | LLM basics, prompt engineering, streaming, structured JSON output, Pydantic validation |

## ⭐ Highlights

| Notebook | What it does | Result |
|---|---|---|
| `DL/Transfer_Learning_VGG16_FMNIST.ipynb` | Pretrained VGG16 (frozen conv layers + custom classifier) on Fashion-MNIST | 90.25% test accuracy |
| `DL/Fine_Tuning_BERT_IMDB.ipynb` | Fine-tunes `bert-base-cased` for IMDB sentiment classification with Hugging Face `Trainer` | Trained on 25k reviews |
| `DL/HuggingFace_Pipelines_Demo.ipynb` | Encoder, decoder and encoder-decoder models (BERT, DistilBERT, GPT-2, T5, BART) | Inference demos |
| `GENAI/02_Prompt_Engineering_Groq.ipynb` | Zero-shot, few-shot, system and role prompting with the Groq API | Prompting techniques |
| `GENAI/03_API_Streaming_JSON_Groq.ipynb` | Streaming, structured JSON output, Pydantic validation, retry logic | Reliable LLM API usage |
| `ML/03_LogisticRegression.ipynb` | EDA, IQR outlier handling, encoding and logistic regression for credit default prediction | — |

## 🧠 Topics Covered

**Machine Learning:** Linear Regression, Logistic Regression, Decision Trees, Cross-Validation, Feature Engineering, GridSearchCV & RandomizedSearchCV

**Deep Learning:** Perceptron & logic gates, ANN, Multi-Layer Perceptron (MLP), CNN, Transfer Learning, Fine-tuning, Transformers (encoder / decoder / encoder-decoder)

**Generative AI:** Tokenization, temperature, context window, hallucination, prompt engineering (zero-shot, few-shot, system prompts, templates), streaming, structured JSON output, Pydantic validation

**[N8N](./N8N)** : no-code AI agent workflows built with n8n, starting with the AI Career & Scholarship Matcher.

## 🛠️ Tech Stack

Python · PyTorch · torchvision · Hugging Face Transformers & Datasets · Groq API (OpenAI SDK) · tiktoken · Pydantic · scikit-learn · pandas · NumPy · matplotlib · seaborn

## 🚀 Getting Started

```bash
git clone https://github.com/AAMINABIBI/AI-engineering.git
cd AI-engineering
pip install pandas numpy matplotlib seaborn scikit-learn torch torchvision transformers datasets openai tiktoken pydantic jupyter
jupyter notebook
```

GPU-based notebooks were run on Google Colab. GenAI notebooks need a free Groq API key (see `GENAI/README.md`). Datasets are either loaded inside the notebook or expected in the same folder as the notebook.

## 🗺️ Roadmap

- [ ] Add evaluation metrics (confusion matrix, precision/recall) to DL notebooks
- [ ] Use data augmentation to reduce overfitting in transfer learning
- [ ] Fine-tune a pretrained model on a custom dataset
- [ ] Build a RAG (Retrieval-Augmented Generation) project
- [ ] Add `requirements.txt`

## 👩‍💻 Author

**Aamina Bibi** · Frontend Developer (MERN) & Computer Science graduate
Portfolio: [aaminabibi.github.io/Portfolio](https://aaminabibi.github.io/Portfolio)

> These notebooks are for learning purposes.
