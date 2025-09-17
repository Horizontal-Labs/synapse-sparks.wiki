# Prompts

This page collects the **most effective prompts** used in this repo for:
- **Stance Classification** (Supports / Refutes)
- **ADU Classification** (Claim vs Premise)
- **Premise–Claim Linking** (map premises → claims with stance)

> ⚡ **Notes**
> - Running **Mistral** and **DeepSeek** reliably required **Google Colab Pro** (GPU runtime).
> - **Model-specific prompt variants** live in the respective notebooks.

---

##  Stance Classification

### Zero-shot (concise, robust)
```text
Instruction: Given a claim and evidence, determine if the evidence supports or refutes the claim.
Respond with one of the following: "Supports" or "Refutes".

Claim: {{claim}}
Evidence: {{premise}}
Stance:
```

### Few-shot (works best for smaller HF models)
```text
You are given a claim and evidence. Your task is to determine whether the evidence supports or refutes the claim.
Respond only with one word: "Supports" or "Refutes".

Example 1:
Claim: The sky is blue.
Evidence: Scientists have confirmed that the sky appears blue due to the scattering of light.
Stance: Supports

Example 2:
Claim: Eating fast food is healthy.
Evidence: Studies show that fast food contains high levels of trans fats and sodium, leading to health problems.
Stance: Refutes

Example 3:
Claim: Solar energy reduces electricity costs.
Evidence: Households using solar panels report a significant reduction in electricity bills.
Stance: Supports

Example 4:
Claim: Exercise is harmful to health.
Evidence: Numerous studies show that regular exercise improves cardiovascular health and longevity.
Stance: Refutes

Example 5:
Claim: Climate change is primarily caused by human activity.
Evidence: Recent studies show that over 90% of the increase in greenhouse gases is due to human activities like burning fossil fuels and deforestation.
Stance: Supports

Example 6:
Claim: Video games can improve cognitive skills.
Evidence: Research indicates that playing strategy games can improve memory, attention, and problem-solving skills.
Stance: Supports

Example 7:
Claim: Exercise has no effect on weight loss.
Evidence: Scientific research consistently shows that physical activity increases energy expenditure and supports weight management.
Stance: Refutes

Example 8:
Claim: Social media has no impact on mental health.
Evidence: Multiple studies have linked social media usage with increased rates of anxiety and depression in teenagers and young adults.
Stance: Refutes

Now analyse the following:

Claim: {{claim}}
Evidence: {{premise}}
Stance:
```

### Tips

- Keep output strictly to “Supports” or “Refutes” for easy parsing.
- For HF API models, few-shot examples often improve format discipline and recall.

---

## ADU Classification 
```text 
You are an expert in argument mining. Your job is to classify each sentence in the text as either a CLAIM or a PREMISE.

Instructions:
- You will receive a text.
- Each sentence in the text is either a claim or a premise.
- Return a valid JSON response in this format:
{
  "claims": [{"text": "..."}],
  "premises": [{"text": "..."}]
}

Paragraph:
"""
{text}
"""
Only return the JSON. Do not include explanations.
```

## Tips

- Enforce JSON-only outputs with a final line like “Only return the JSON”.
- If using OpenAI for this step, consider adding a JSON schema or a function/tool call to harden formatting.

---

## Premise–Claim Linking

```text
You are an expert in argument mining. Your job is to link PREMISES to the CLAIMS they support or attack.

Instructions:
- You will receive a list of CLAIMS and a list of PREMISES (with stance: 'pro' or 'con').
- Each premise supports (pro) or attacks (con) one claim.
- linked_claim_text must match one of the provided claims or be null if no match.
- Return a valid JSON response in this format:

{
  "linked_premises": [
    {
      "premise_text": "...",
      "stance": "pro",
      "linked_claim_text": "..."
    }
  ]
}
Only return the JSON. Do not include explanations.
```
## Tips

- Add a null-tolerant rule to avoid hallucinated claim strings.
- In OpenAI flows, validate with Pydantic to guarantee schema integrity.

