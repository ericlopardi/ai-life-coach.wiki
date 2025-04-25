
# Spike: OpenAI API Evaluation

## Description

Explore the OpenAI platform and determine which APIs are best suited for the AI Life Coach app (e.g., GPT-4 Chat Completions). Evaluate pricing, rate limits, and response formats. Identify how the API will be used to generate journaling prompts, affirmations, and mental health support content.

---

## Acceptance Criteria

- [x] OpenAI API key is registered and tested
- [x] List of endpoints to use is documented
- [x] Example prompts and responses are collected

---

## API Key Setup

- Registered at: [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)
- Stored in backend `.env` file as:

```env
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxx
```
---

## Selected API: Chat Completions
### Why we chose this API:
- Designed for conversational, context-aware responses
- Flexible enough to handle journaling prompts, affirmations, and AI reflections
- Easier to control with structured system/user prompts
### Endpoint: 

```
POST https://api.openai.com/v1/chat/completions
```

### Why This is the Only Endpoint We'll Use:
- All our AI features — journaling prompts, affirmations, reflections, habit suggestions — are based on generating dynamic, conversational text responses.

### The Chat Completions API is designed exactly for that:

- It’s flexible enough to handle different types of prompts.

- You control the behavior by changing the messages you send (system + user prompts).

--- 

## Pricing Summary

| Model       | Input (1K tokens)| Output (1K tokens)|
|:------------|:-----------------|:------------------|
|GPT-4 turbo  | ~$0.01           | ~$0.03            |
|GPT-3.5 turbo| ~$0.0015         | ~$0.002           |

---

## Example Requests & Responses
### Journaling prompt:
![GPT-3 5_Turbo_SS](https://github.com/user-attachments/assets/37c71eb7-3d78-4820-a5cc-633820d63cdd)

--- 

## Conclusion
Chat Completions is the best fit for our app's needs. It offers flexible, fast, and cost-effective AI interactions for both free and premium users.
