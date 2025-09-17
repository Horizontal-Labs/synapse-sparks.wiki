# Premise–Claim Linking

**Goal:** Map premises to their corresponding claims and assign a stance (**pro / con**).  

---

##  Method
- Uses **OpenAI GPT models** with structured prompts.  
- **Pydantic** validation ensures clean JSON.  
- Handles unmatched premises gracefully.  

---

##  Example Output (`output.json`)
```json
{
  "linked_premises": [
    {
      "premise_text": "EVs have zero tailpipe emissions.",
      "stance": "pro",
      "linked_claim_text": "Electric vehicles are better for the environment."
    }
  ]
}
```

##  Related Files

- [LLM_Linking.ipynb](../blob/main/LLM_Linking.ipynb)
