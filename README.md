# MDS AI Research

A mobile-first AI research workspace by MDS Orbit.

## Features in this first frontend release
- Responsive dark interface designed for phones and desktop
- AI Chat, Web Search and Website Research workspaces
- Research history stored locally in the browser
- English-first interface with room for Hindi and Hinglish support

## Important: live AI connection
This commit is the frontend foundation. Live Gemini chat and MDS Agent Team search/research are not connected yet. A secure server-side API proxy must be deployed before requests can be sent.

**Never put Gemini API keys or MCP bearer tokens in `index.html`, browser JavaScript, or a public GitHub repository.** Keep secrets in server environment variables.

## Publish with GitHub Pages
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Wait for the Pages deployment to finish. The site URL will be shown in Settings → Pages.
