# Manasvi Munshi — Portfolio

Responsive React + Vite portfolio with a dark/light theme toggle, mobile-friendly navigation, a refreshed Plus Jakarta Sans + Space Grotesk font system, higher-contrast readable typography, supplied company/college/IEEE/Oracle logos, technology marks, real project screenshots, subtle hover/press motion, and an optional EmailJS contact form.

## Run locally

```bash
npm install
npm run dev
```

## Profile photo

Your supplied portrait is included at `public/profile.jpg`. Replace that file if you want to use a different image later. The hero portrait uses a responsive crop. The supplied logos and three live-project screenshots are stored in `public/assets/`. A neutral, designed financial-report illustration is used for the Financial Report RAG card until you provide a real screenshot.

## Research links

The Research section includes the supplied links for the research paper PDF, GitHub source repository, and research certificate. HyperVerge and iDigitize certificate links are attached to their respective experience entries. The Oracle logo is included in the credentials section. No Oracle credential URL was supplied, so the Oracle certificates are not linked yet.

## Configure contact form (EmailJS)

1. Create an EmailJS account and configure an email service.
2. Create a template with variables: `from_name`, `from_email`, `subject`, `message`, `to_email`.
3. Set the template recipient/to address to `{{to_email}}` (or directly to `manasvimunshi80@gmail.com`).
4. Copy `.env.example` to `.env` and fill in the three `VITE_EMAILJS_*` values.
5. Restart the dev server after editing `.env`.

The form falls back to a clear message and direct email link if EmailJS is not configured. A client-only form cannot guarantee server-side spam prevention.

## Deploy to Vercel

Import this folder/repository into Vercel. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`. Add the three `VITE_EMAILJS_*` environment variables in Vercel project settings.

## Before publishing

- Confirm whether School Knowledge Copilot should be described as a personal project or company assignment before publishing its card.
- Review the InSightEd listing and confirm your contribution/role, since the repository is under the Cypher-Rex organization.
- Verify live demo links and project summaries before sharing the site publicly.


## Contact details

The contact section includes the supplied phone number as a clickable telephone link.
