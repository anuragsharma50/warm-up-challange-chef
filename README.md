# 🍳 Cooking To-Do List

A tiny AI micro-app that turns a description of your day into a personal cooking plan.

Built for the **PromptWars / Build with AI** challenge: a structured meal-planning flow.

## What it does

Enter a bit about your day and it generates:

- 🍽️ **Meal plan** — Breakfast / Lunch / Dinner with a reason each fits your day
- 🛒 **Grocery list**
- 🔄 **Substitutions** — cheaper or easier ingredient swaps
- 💰 **Budget feasibility** — cost estimate + a `within / tight / over` verdict

## Stack

A single `index.html` file — HTML, CSS, and JavaScript inline. No build step, no dependencies, no server. It calls the [Gemini API](https://ai.google.dev/) directly from the browser.

## Getting started

1. Get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Open `index.html` in any modern browser.
3. Paste your API key (it's saved only in your browser's `localStorage`).
4. Fill in the form and click **Generate my cooking to-do list**.

## Notes

- Model: `gemini-2.0-flash`
- Budgets are shown in Indian Rupees (₹).
- Your API key never leaves your browser — requests go straight to Google's API.
