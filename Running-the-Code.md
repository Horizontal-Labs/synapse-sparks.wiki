# Running the Code

This project was designed for **Google Colab**.  

---

##  Steps
1. Clone or open the repo in Colab.
2. Install dependencies (`openai`, `pydantic`, `huggingface_hub`).
3. Run notebooks in this order:
   - **ADU Classification** → [ADUClassification_OpenAI.ipynb](../blob/main/ADUClassification_OpenAI.ipynb)
   - **Stance Classification** → [StanceClassification_OpenAI.ipynb](../blob/main/StanceClassification_OpenAI.ipynb)
   - **Premise–Claim Linking** → [LLM_Linking.ipynb](../blob/main/LLM_Linking.ipynb)
4. (Optional) Visualize with [Cytoscape.ipynb](../blob/main/Cytoscape.ipynb).

---

##  Notes
- Use **Colab Pro** for Mistral/DeepSeek.  
- Hugging Face API requires token setup.  
- Outputs stored in `output.json`.  
