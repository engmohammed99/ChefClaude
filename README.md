# ChefClaude 🍳

ChefClaude is a fun and interactive React application that helps you discover new recipes based on the ingredients you have on hand. Powered by AI, ChefClaude suggests creative and delicious meals tailored to your kitchen's inventory.

## 🚀 Features

- **Ingredient Tracker**: Easily add and manage a list of ingredients you have available.
- **AI-Powered Recipes**: Get personalized recipe suggestions using advanced AI models like Claude 3 (Anthropic) or Mistral (Hugging Face).
- **Markdown Support**: Recipes are beautifully rendered in markdown format for easy reading.
- **Responsive Design**: A modern, clean interface that works great on any device.

## 🛠️ Tech Stack

- **Frontend**: [React](https://react.dev/) (v19)
- **Tooling**: [Vite](https://vitejs.dev/)
- **AI Integration**: 
  - [@anthropic-ai/sdk](https://www.npmjs.com/package/@anthropic-ai/sdk)
  - [@huggingface/inference](https://www.npmjs.com/package/@huggingface/inference)
- **Styling**: Vanilla CSS
- **Formatting**: [react-markdown](https://github.com/remarkjs/react-markdown)

## 🏗️ Getting Started

### Prerequisites

You will need an API key from either Anthropic or Hugging Face to use the recipe generation feature.

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up your environment variables (see [ai.js](ai.js) for details):
   - `ANTHROPIC_API_KEY`
   - `HF_ACCESS_TOKEN`
4. Start the development server:
   ```bash
   npm run dev
   ```

## ⚠️ Important Note

This project is intended for educational purposes. Make sure you don't commit your API keys to any repositories or deploy them in a way that exposes them to the client-side without a proper backend.

---
*Happy Cooking!* 👨‍🍳