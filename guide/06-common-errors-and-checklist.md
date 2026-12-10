# 6. Common Deployment Errors and Final Checklist

## Common Issues and Fixes
* **Build fails:** Often caused by a wrong build command, dependency mismatch, or incorrect output folder in `amplify.yml`. Paste the build log into your AI agent to fix it.
* **First `git push` rejected:** Often happens if you checked *Add a README file* when creating the GitHub repo. Starting with an empty repository avoids this conflict.
* **Stale page content:** Confirm the latest Amplify deployment succeeded and test in a private browser window.

## Quick Launch Checklist
- [ ] **$1.00 USD** alert configured in **AWS Budgets**.
- [ ] `.gitignore` in place and no `.env` or secret keys committed to GitHub.
- [ ] `https://...amplifyapp.com` URL tested in browser.
- [ ] Custom domain connected (when moving to your own brand).
- [ ] Test app deleted via **Delete app** if no longer needed.
