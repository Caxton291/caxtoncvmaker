# Caxton Resume Maker

Responsive guided CV builder with 5 visual styles, live preview, browser auto-save, optional profile photo, complete Word export and print-to-PDF.

## CV fields supported
Personal/contact information; optional nationality, date of birth, gender and marital status; photo; career objective; professional summary; multiple education entries (institution, qualification, course, dates, grade and details); multiple work entries (employer, role, location, dates and duties); skills; multiple certificates; projects; volunteering; awards; memberships; languages; interests; multiple referees; declaration.

The `.docx` is generated from the entered data rather than a screenshot of the preview. Repeated entries are included. The optional photo is embedded in the Word file where supported.

## Run locally
1. Extract this ZIP.
2. Open the folder in VS Code.
3. Right-click `index.html` and choose Open with Live Server (install the extension if needed).
4. Keep internet access available for the docx library loaded from unpkg.

## GitHub Pages
1. Create a public repository, e.g. `caxton-resume-maker`.
2. Upload `index.html`, `style.css`, `app.js`, and `README.md` into the repository root.
3. Commit to `main`.
4. Repository Settings → Pages → Deploy from a branch.
5. Select `main` and `/(root)`, then Save.
6. The site URL will be `https://YOUR-USERNAME.github.io/caxton-resume-maker/`.

## Notes
- Data is saved in LocalStorage on the current browser/device only; there is no account or cloud sync.
- Photo limit is 1.5 MB.
- Word export uses docx from unpkg and requires internet.
- PDF export uses the browser print dialog; choose Save as PDF.
- Optional sensitive details should only be included when relevant and appropriate. Users should tailor each CV to the vacancy.


## AI CV Assistant (preconfigured for public visitors)

The website automatically calls the Supabase Edge Function. Visitors do not need to enter a Supabase URL, publishable key, or Gemini API key.

### Secure setup
- The browser contains only the Supabase project URL and its public publishable key. A publishable key is intended for public client-side use.
- The Gemini API key must remain in Supabase Edge Function secrets as `GEMINI_API_KEY`.
- The Edge Function source is `supabase/functions/caxton-ai-cv/index.ts`.
- Deploy that function to the Supabase project used by this website.
- In Supabase, turn OFF the function's built-in JWT verification because this project uses a `sb_publishable_...` key, which is not a JWT. The function still receives the public key in the `apikey` header.
- Never put `GEMINI_API_KEY` in `app.js`, GitHub, or any public repository.

### Publish checklist
1. In Supabase Edge Function secrets, confirm `GEMINI_API_KEY` is saved.
2. Deploy the included `caxton-ai-cv/index.ts` to the existing function named `caxton-ai-cv`.
3. Set JWT verification OFF for that function.
4. Upload the website files (`index.html`, `style.css`, `app.js`) to the root of the public GitHub repository.
5. Test the AI feature from the public GitHub Pages URL.

### Public-use warning
This is a public endpoint. Anyone who can access the website can make AI requests, so the Gemini project's free-tier quota can be consumed by visitors or automated traffic. Before advertising the site widely, add server-side rate limiting, abuse protection, and/or a usage cap. Do not rely on hiding the function URL or the publishable key as protection.

## Version 4 – Word document layout
The Word export prints profile details vertically, with one labelled field per paragraph. Education, experience, certifications, projects and referees are also laid out as separate labelled lines.
