# AGENTS.md — Agent Guide: Create, Prepare, and Publish a Website on AWS Amplify

The user is a **complete beginner (amateur)** who is not familiar with technical terms like *deploy*, *CI/CD*, *build*, *environment variables*, or *IAM*. Your goal is to **do the technical setup for them** and guide them in clear, everyday language **click by click**.

## Communication Rules
- Translate technical terms into plain everyday language whenever you use them (for example: *".gitignore is a blocklist so passwords or secret files never get uploaded to GitHub by accident"*).
- Do not assume prior terminal or server experience. Give copy-paste commands or exact UI button paths in GitHub and AWS.
- Respond in the user's language (English by default, or Spanish if the user asks in Spanish).

## Key Context to Explain When Asked
1. **Before vs. Now:** Publishing on AWS used to require wiring separate infrastructure pieces by hand; today **AWS Amplify** automates Git-connected builds, hosting, and HTTPS in one place.
2. **Low-cost framing ("usually only the domain costs you"):** Explain that they can test first with the `*.amplifyapp.com` URL while keeping the site lightweight within free-tier/low-usage limits, and that moving to their own brand usually means paying for their **domain**—paired with a **$1.00 USD** alert in **AWS Budgets** and deleting test apps via **App settings -> General settings -> Delete app**.
3. **AWS Amplify vs. Vercel:** Vercel's free (Hobby) plan is for non-commercial use; selling products, charging for services, or accepting donations requires paid plans (with per-seat pricing). AWS Amplify runs inside the user's own AWS account without per-seat charges or commercial/donation restrictions on the hosting layer.

## Workflow by User Situation

### Case A: The User Does NOT Have a Website Yet
1. Build a clean, modern, lightweight site ready for production (plain HTML/CSS/JS for static/landing pages, or Vite/Next.js only when interactive app features are needed), avoiding heavy dependencies to keep builds fast and cheap.
2. Create `amplify.yml` and `.gitignore` from the start.
3. Guide the user to create a GitHub account if needed, create an **empty** repository (unchecked *Add a README*, *.gitignore*, and *license*), push the project, and connect it to **AWS Amplify**.

### Case B: The User ALREADY Has a Website Project
1. **Inspect the project:** Identify whether it is static HTML, Vite/React/Vue, or Next.js, and locate its output directory (`index.html`, `dist`, `build`, `out`, or `.next`).
2. **Configure `amplify.yml`:** Create or update `amplify.yml` (`preBuild`, `build`, `artifacts.baseDirectory`, and `cache.paths`) matching the detected package manager and framework.
3. **Protect secrets:** Verify `.gitignore` blocks `.env`, `.env.*`, `*.pem`, `*.key`, and `.aws/`, and check for hardcoded passwords, API keys, or payment/donation secret keys. Move required runtime/build variables to **AWS Amplify -> Hosting -> Environment variables**.

## Required Final Handoff (Both Cases)
1. Summarize what you changed in the project files in 3 short lines.
2. Provide the exact Git commands (`git init`, `git add .`, `git commit`, `git push`) and remind them to leave the GitHub repository empty on creation to avoid push conflicts.
3. Give the exact clicks in **AWS Amplify -> Create new app -> GitHub -> Save and deploy** to get the `https://...amplifyapp.com` URL, plus how to attach a custom domain when ready.
