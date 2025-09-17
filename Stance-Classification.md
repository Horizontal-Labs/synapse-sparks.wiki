# Stance Classification

**Task:** Given a claim + premise, classify the stance: **Supports** or **Refutes**.  

---

##  Prompts
### Zero-shot

Instruction: Given a claim and evidence, determine if the evidence supports or refutes the claim.
Respond with one of the following: "Supports" or "Refutes".

Claim: {{claim}}
Evidence: {{premise}}
Stance:


### Few-shot
Several labeled examples were provided before the target pair.  
This boosted performance in Hugging Face models.

---

##  Related Files
- [StanceClassification_OpenAI.ipynb](../blob/main/StanceClassification_OpenAI.ipynb)  
- [stance_classification_tinyllama.ipynb](../blob/main/stance_classification_tinyllama.ipynb)   
- [stance_classification_mistral.ipynb](../blob/main/llm_mistral.ipynb)  
- [stance_classification_deepseek.ipynb](../blob/main/llm_deepseek.ipynb)  


