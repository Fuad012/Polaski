# Polaski portfolio

Static site: open `index.html` or deploy the folder to Vercel/Netlify/GitHub Pages.

## Edit
- Projects, services, skills: arrays at the top of the `<script>` in `index.html` (PROJECTS, SERVICES, SKILLS).
- Add a project: copy a record in PROJECTS. Use `type:"client"` for real work, `type:"concept"` for demos. Set `image` to a screenshot path, list only confirmed `tech`.
- Enquiry form: set `ENQUIRY_ENDPOINT` to a backend that accepts a JSON POST and returns 2xx once saved. Until set, the form shows a fallback with WhatsApp and email.
- Replace YOUR-DOMAIN.com in robots.txt and sitemap.xml, and add a canonical link tag once your domain is set.

## Screenshots
Homepage screenshots live in `images/`; replace them any time as `<slug>.jpg` (citynest, advent-homes, erandum-homes, oddwrld). Without a file, the deployed site tries a live capture of the project URL, then falls back to a placeholder.
