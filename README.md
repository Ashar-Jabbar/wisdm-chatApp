# Wisdm | AI Fashion Specialist

Wisdm is a chat app where you talk to an AI wardrobe stylist. Ask about outfits, clothing, accessories and fragrances, and Wisdm puts a full look together with approximate prices and where to buy each item. Anything outside fashion gets a polite redirect.

**Live link:** `https://YOUR-APP.vercel.app` (replace with your Vercel deployment URL)

## Features

- **System prompt (role):** the chatbot is "Wisdm", a fashion and style specialist. It answers questions about outfits, clothing, accessories and perfumes, handles small talk (greetings, its name, what it can do), and politely declines everything else.
- **Conversation memory:** the previous chats are loaded from MongoDB and sent to the AI with the new message (`messages`), so Wisdm remembers your name, budget and earlier suggestions. Each visitor has their own private conversation (an anonymous cookie id).
- **Model selector:** a dropdown in `home.ejs` to choose a Gemini model. The selected model is used to generate the reply, shown on each answer, and remembered in the browser.
- **Two themes:** *Eclipse* (black, grey, white, neon blue) and *Solstice* (white, cream, yellow, brown). One button toggles them and shows the current theme name.
- Markdown replies (tables for item / price / where to buy), sanitised with DOMPurify.
- Message times use the viewer's own system date and time.

## Tech stack

- Node.js and Express 5
- EJS templates
- MongoDB with Mongoose
- Vercel AI SDK (`ai`) with the Google provider (`@ai-sdk/google`) and Gemini models
- `marked` and `DOMPurify` for rendering replies
- Plain HTML and CSS (no framework)

## Environment variables

Names only (see `.env.example`):

- `GOOGLE_GENERATIVE_AI_API_KEY`
- `MONGO_URI`

## Run locally

```bash
npm install
cp .env.example .env     # then fill in your own values
npm run dev
```

Open http://localhost:3000

## Deploy on Vercel

1. Push this project to a GitHub repository named `chat-app`.
2. In Vercel, create a new project and import that repository.
3. Add `GOOGLE_GENERATIVE_AI_API_KEY` and `MONGO_URI` as environment variables.
4. In MongoDB Atlas, allow network access from anywhere (`0.0.0.0/0`).
5. Deploy, then put the live URL at the top of this file.

## Notes

- Prices and shops come from the model's general knowledge, so Wisdm gives approximate ranges and does not browse live prices.
- Pro models may need a paid Google API key. If a model is unavailable, the app shows a message and you can pick another one.
