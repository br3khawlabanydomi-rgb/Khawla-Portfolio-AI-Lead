KHAWLA BANYDOMI — AI EDUCATION PORTFOLIO WEBSITE

QUICK START
1. Unzip this package.
2. Open index.html in a modern browser.
3. Keep the assets folder beside index.html.
4. To publish, upload the entire folder to Netlify, GitHub Pages, Vercel static hosting or your web host.

VISUAL EXPERIENCE
Includes your uploaded AI educator artwork, the AI study robot image, and a newly generated futuristic classroom image. The image gallery has hover animations and click-to-expand lightbox controls (click an image, press Escape or use the close button).

BUDDY AI CHAT
The site includes a working profile-based Buddy chat with quick prompts and answers grounded in the professional information supplied. It is a local FAQ-style assistant by default, not a live connection to a third-party Buddy AI service.

CONNECT A REAL AI MODEL
In index.html, find const CHAT_API_URL=''; and set it to your secure HTTPS server endpoint. The endpoint receives POST JSON: {"message":"...","profile":"..."} and should return JSON such as {"reply":"..."}. Keep all private API keys on the server; never place them in browser code. Configure the endpoint to use approved profile documents as its knowledge source and avoid inventing personal facts.

If you have a specific Buddy AI product account, use its official embed snippet/API instructions; products with similar names have different integrations. No personal email, phone number, certificates or unsupported achievements are published. Review all content and add approved contact links before making the site public.
