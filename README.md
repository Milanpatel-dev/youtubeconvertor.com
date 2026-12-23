# YouTubeConvertor Studio (`youtubeconvertor.com`) — Netlify Static Site

Ready-to-deploy static website folder for **Netlify + GitHub**:
- **Unique Banner:** `assets/app-banner.jpg`
- **Unique Fonts & Emblem:** `favicon.svg`, `manifest.webmanifest`, Google Fonts
- **Live Ringtone Previews:** Fetched from `https://converteraudio.com/api/public-hub`
- **Google Tag & Analytics 4:** `GTM-K9FMBG3Z` / `G-RSCKW6BR96`
- **Knowledge Base:** `580` pre-rendered static Q&As across 6 topics (`/faq/`) + 4 guides (`/blog/`)
- **AI Search & SEO:** `robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`, `.well-known/ai.txt`, `ai/*.json`, `rss.xml`, Schema.org JSON-LD

## Deploy to Netlify from GitHub
1. Upload this `youtubeconvertor.com/` folder to its own GitHub repository (or set **Base directory** in Netlify to `netlify-sites/youtubeconvertor.com`).
2. In Netlify site settings:
   - **Build command:** *(leave empty)*
   - **Publish directory:** `.`
3. Add custom domain `youtubeconvertor.com` and `www.youtubeconvertor.com` in Netlify Domain Management.
