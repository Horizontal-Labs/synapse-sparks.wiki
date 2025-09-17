# Results — Stance Classification

We evaluated multiple models on the **stance classification**  during the initial days of experimenting.

---

## 📊 Accuracy and F1 Scores

| Model                              | Mode           | Accuracy | P_supports | R_supports | F1_supports | P_refutes | R_refutes | F1_refutes |
| ---------------------------------- | -------------- | -------- | ----------- | ----------- | ------------ | ---------- | ---------- | ----------- |
| google/flan-t5-base                | few-shot       | 0.618    | 0.60        | 0.968       | 0.741        | 0.80       | 0.167      | 0.276       |
| mistralai/Mistral-7B-Instruct-v0.1 | few-shot       | 0.54     | 0.66        | 0.16        | 0.25         | 0.52       | 0.92       | 0.66        |
| mistralai/Mistral-7B-Instruct-v0.1 | few-shot (alt) | 0.55     | 1.00        | 0.08        | 0.15         | 0.53       | 1.00       | 0.69        |
| TinyLlama/TinyLlama-1.1B-Chat-v1.0 | few-shot       | 0.58     | 0.578       | 0.531       | 0.553        | 0.582      | 0.627      | 0.604       |
| deepseek-ai/deepseek-llm-7b-chat   | few-shot       | 0.66     | 0.89        | 0.34        | 0.50         | 0.61       | 0.96       | 0.74        |
| deepseek-ai/deepseek-llm-7b-chat   | zero-shot      | 0.57     | 0.875       | 0.14        | 0.24         | 0.54       | 0.98       | 0.699       |
| google/flan-t5-large               | zero-shot      | 0.620    | 0.70        | 0.42        | 0.525        | 0.586      | 0.82       | 0.683       |
| mistralai/Mistral-7B-Instruct-v0.1 | zero-shot      | 0.57     | 0.564       | 0.62        | 0.590        | 0.578      | 0.52       | 0.547       |

---

## 🔹 Key Takeaways
- **FLAN-T5**: Best recall for “Supports.”  
- **DeepSeek**: Strongest overall F1.  
- **TinyLlama**: Balanced but weaker.  
- **OpenAI GPT**: Main advantage = structured JSON (used for linking, not benchmarked).  
