# Model Policy

- Use only models from OpenAI's GPT family for every task in this repository.
- Never use Llama models or any other non-GPT model.
- This restriction applies to the primary agent, subagents, delegated work, model fallbacks, and any AI-backed tool whose underlying model can be selected.
- If a requested operation cannot be completed with an available GPT model, stop and tell the user instead of switching to a non-GPT model.
