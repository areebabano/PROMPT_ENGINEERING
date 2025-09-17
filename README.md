# 🔹 Prompt Engineering
## ✔ What is Prompt Engineering?

Prompt engineering is the art and science of designing inputs (prompts) for AI models like GPT so they produce relevant, accurate, and useful outputs.
<br>
Think of it like asking the right question in the right way.

### A good prompt:

- Reduces errors

- Gets you structured and clear answers

- Saves time by avoiding back-and-forth corrections

## ✔ Why Prompt Engineering is Important?

- Models are probabilistic (they predict the next word). So the way you ask matters.

- Example:

    - ❌ "Tell me about TypeScript" → might give a generic answer.

    - ✔ "Explain TypeScript for a beginner with simple examples and avoid technical jargon" → gives a beginner-friendly explanation.

## ✔ Prompt Structure Framework (Golden Rule)

A powerful framework is:

Role + Task + Context + Format + Constraints

1. Role → Who should the AI act as?

- Example: “You are an expert TypeScript teacher.”

2. Task → What exactly should it do?

- Example: “Explain the concept of classes.”

3. Context → What background info is needed?

- Example: “Assume the student has basic JavaScript knowledge.”

4. Format → In what form should the answer be?

- Example: “Give the answer in bullet points with code examples.”

5. Constraints → Any restrictions or rules?

- Example: “Keep the explanation under 200 words and use simple English.”

## ✔ Example Prompt (Bad vs Good)

### ❌ Bad Prompt:

    Explain inheritance.

### ✔ Good Prompt:

    You are an expert TypeScript teacher.
    Explain the concept of inheritance in TypeScript for a student who knows only basic JavaScript.
    Provide a short explanation (under 200 words), and include one simple code example.

This second prompt guides the AI much better.

## ✔ Types of Prompting

1. Zero-Shot Prompting → No examples, just instruction.

- “Translate this text to Urdu: Hello, how are you?”

2. Few-Shot Prompting → Give some examples first, then ask.

- “Translate English to Urdu. Example: Good morning → صبح بخیر. Now translate: How are you?”

3. Instruction-based Prompting → Very detailed instructions.

- “Write a LinkedIn post in professional tone, max 100 words, start with a question, and add 2 emojis.”

4. Role-based Prompting → Assign a role to the model.

- “You are a financial advisor. Suggest a budgeting strategy for a student.”

---

✨ Key Tip: The clearer your prompt, the better the AI performs.
It’s like programming — your prompt is the code, and the output is the program’s result.