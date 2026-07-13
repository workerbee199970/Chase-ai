CHASE AI — NETLIFY SETUP

WHAT THIS IS
A genuine AI-powered Chase assistant. The browser sends questions to a Netlify Function. The API key stays on Netlify and is never placed in index.html.

DEPLOYMENT
1. Create an OpenAI API account and API key.
2. Upload this entire folder to a Git repository connected to Netlify. Netlify Functions generally require a normal project deployment; do not upload only index.html.
3. In Netlify, open: Project configuration > Environment variables.
4. Add OPENAI_API_KEY and mark it as containing a secret value.
5. Optional: add OPENAI_MODEL. The function defaults to gpt-5-mini.
6. Optional and recommended: add SITE_ORIGIN with the exact live site origin, such as https://example.netlify.app, to restrict browser access.
7. Redeploy the site.
8. Test pricing, unknown-question, prompt-injection, and contact-information scenarios before publishing.

SECURITY CHECKLIST
- Never paste the API key into index.html, JavaScript sent to the browser, GitHub, email, screenshots, or chat messages.
- Set an API usage budget and alerts in the API provider dashboard.
- Restrict CORS using SITE_ORIGIN.
- Add rate limiting or a CAPTCHA before a public marketing launch.
- Keep answers short with max_output_tokens.
- Keep store:false unless you intentionally want API response storage.
- Review logs without storing unnecessary customer personal data.
- Rotate the API key immediately if it is exposed.

KNOWLEDGE UPDATES
The approved information base currently lives inside netlify/functions/chase.mjs under CHASE_INSTRUCTIONS. Update only approved facts. For a larger information base, move to OpenAI File Search/vector stores rather than sending every document on every request.

IMPORTANT
This starter does not yet email lead summaries, save intake submissions, provide a dashboard, or enforce provider-level rate limits. Those are separate production additions.
