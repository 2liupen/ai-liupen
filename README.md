# AI Liupen — free starter

This project is a mobile-friendly AI chat website. It uses Cloudflare Pages Functions as a secure server-side proxy to the Gemini API. The API key is never placed in browser code.

## Deploy for free

1. Create a new **public or private GitHub repository** named `ai-liupen`.
2. Upload `index.html` and the `functions` folder from this project to the repository root.
3. Create/sign in to a Cloudflare account and open **Workers & Pages → Create → Pages → Connect to Git**.
4. Connect the `ai-liupen` GitHub repository. Use the default build settings; leave the build command empty and the output directory as `/`.
5. After the first deployment, open the Pages project settings → **Variables and Secrets** and add a secret named `GEMINI_API_KEY` with your key from Google AI Studio.
6. Redeploy the Pages project. Open the provided `pages.dev` address and test a chat.

## Important
- Cloudflare and Gemini free-tier availability, limits, and eligibility can change. Check their current terms before relying on them.
- Do not paste the API key into `index.html`, GitHub source files, or a public chat.
- This starter intentionally does not store conversations on a server or require user accounts. Chat history is held only in the current browser tab and will be lost on refresh.
- If the Gemini model name in the Worker is no longer available to your account, change it to a currently supported model in Google AI Studio.
