# Fuzzy Logic Algorithm — Crop Yield Simulator

This repository contains a simple client-side Fuzzy Logic Crop Yield Simulator implemented in a single HTML file (`FuzzyLogic.html`). It demonstrates a Mamdani fuzzy inference system (membership functions, rules, aggregation, centroid defuzzification) and includes a small assistant chatbot fallback.

Contents:
- `FuzzyLogic.html` — main simulator UI and logic
- `corn.ico` — favicon used by the site
- `index.html` — redirect to `FuzzyLogic.html` for default Vercel routing
- `vercel.json` — Vercel configuration for static deployment

Deploy to Vercel
1. If you use the Vercel web UI, import this repository and set the root to the repository root — Vercel will serve `index.html` which redirects to `FuzzyLogic.html`.
2. Or using the Vercel CLI:

   vercel login
   vercel --prod

Notes
- The simulator runs entirely client-side; no server component is required.
- If you want the chatbot to use the Gemini API, edit `FuzzyLogic.html` and add your Google API key to the `apiKey` variable in the `sendMessage()` function. For security, prefer using server-side proxying for production keys.

License
This project is provided as-is for educational purposes.
