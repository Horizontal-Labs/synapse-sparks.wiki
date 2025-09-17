# Models & Setup

We used two main types of models:

### Hugging Face API Models
- **TinyLlama/TinyLlama-1.1B-Chat-v1.0**  
- **mistralai/Mistral-7B-Instruct-v0.1**  
- **deepseek-ai/deepseek-llm-7b-chat**  

> ⚡ Running Mistral and DeepSeek required **Google Colab Pro** for GPU runtime.

###  OpenAI GPT Models
- Used mainly for **Premise–Claim Linking** because they return **structured JSON** (validated via Pydantic).

---

##  Setup Notes
- Hugging Face API requires a token → [docs](https://huggingface.co/docs/api-inference).  
- Google Colab setup with GPU recommended.  
- Outputs saved in `output.json` for downstream visualization.

---
