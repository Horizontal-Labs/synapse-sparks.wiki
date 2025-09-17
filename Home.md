# Synapse-Sparks Wiki

This repository hosts **LLM prompt experiments** for **Argument Mining**.  
The project explores tasks such as:

- **ADU Classification** (identify Claim vs. Premise)
- **Stance Classification** (Supports vs. Refutes)
- **Premise–Claim Linking** (map premises to claims with stance)

We use a combination of **Hugging Face API models** (TinyLlama, Mistral, DeepSeek) and **OpenAI GPT models**.  
> ⚡ *Note: Running larger Hugging Face models required **Google Colab Pro** for GPU acceleration.*

---

##  Wiki Contents

- [Models & Setup](./Models-&-Setup)  
- [ADU Classification](./ADU-Classification)  
- [Stance Classification](./Stance-Classification)  
- [Premise–Claim Linking](./Premise-Claim-Linking)
- [Prompts](./Prompts)
- [Results](./Results)  
- [How to Run the Code](./Running-the-Code)  

---

##  Quick Start
1. Run **ADU Classification** to detect Claims/Premises.  
2. Run **Stance Classification** to check Supports/Refutes.  
3. Use **Premise–Claim Linking** to connect arguments.  
4. Visualize with [Cytoscape.ipynb](../blob/main/Cytoscape.ipynb).
