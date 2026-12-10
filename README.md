# Zero to Web: Launching a Website Today Is Simpler and Cheaper (AWS Amplify + Your Domain)

> **Language:** **English (Primary)** | [Español (Secundario)](./README.es.md)

This guide is built for **complete beginners** and designed to be handed directly to your AI coding agent (such as Antigravity, Cursor, Claude Code, Copilot, or ChatGPT). You do not need to know how to program, understand server administration, or decode jargon like *"deploy"*, *"build"*, or *"CI/CD"*.

The core message of this repository is straightforward: **putting a website online today is much simpler and more cost-effective than it used to be**. If you start lightweight and stay within available free tiers or low-usage limits, **the main thing that usually costs you money when building your own brand is your domain name** (for example, `yourproject.com`), while Git-connected builds, hosting, and automatic HTTPS run inside your own **AWS Amplify** account.

---

## 1. What Does "Publishing" or "Deploying" a Website Mean?
* **On your computer:** When you build or edit a site locally, only you can view it in your browser.
* **Publishing or "deploying":** Making your website reachable on the internet via a public link (`https://...`) so anyone on a phone or computer can open it.
* **Automatic updates:** When you connect a GitHub repository to AWS Amplify, pushing changes to GitHub triggers a new build and updates your live site automatically.

---

## 2. What Existed Before vs. Why AWS Amplify Is Easier Now
* **Before Amplify:** Putting a website on AWS often meant wiring separate moving parts by hand—provisioning compute or storage/CDN resources, configuring network and access permissions, setting up SSL/TLS certificates, and maintaining deployment scripts.
* **Now with AWS Amplify:** It brings Git-based builds, web hosting, global delivery, and automatic `https://` together in one workflow so you can start lean without heavy upfront infrastructure.

---

## 3. Is Only the Domain Costing You? How to Keep Costs Low
* **Step 1 — Test first without buying a domain:** AWS Amplify gives you a default `https://...amplifyapp.com` URL so you can test your site first. Keeping a lightweight site within AWS free-tier/low-usage limits helps avoid unnecessary spend early on.
* **Step 2 — Add your custom domain when ready:** Once you want your own branded address, registering your domain (such as `.com`, `.org`, `.xyz`, or a country domain) and connecting it to Amplify is typically your main fixed cost.
* **Two simple cost guardrails:**
  1. Set a **$1.00 USD** alert in **AWS Budgets** so AWS emails you if estimated or actual charges cross that threshold.
  2. If you were only running a test and no longer need it, delete the app under **App settings -> General settings -> Delete app**.

---

## 4. AWS Amplify vs. Vercel (Commerce, Donations, and Seats)
* **Why check Vercel before monetizing:** Vercel's free (**Hobby**) plan is restricted to non-commercial use. If your site sells products, charges for services, runs subscriptions, or includes **donation buttons**, you need to review paid plans (which also charge per team member/seat).
* **Why AWS Amplify fits commercial or donation projects well:** Your project lives in your own AWS account without per-seat team pricing and without blocking commercial projects or donation flows (while keeping payment/donation secrets out of exposed client code).

---

## 5. Complete Guide Chapters (English)
* [01. What Is AWS Amplify, What Came Before, and When It Fits](./guide/01-what-is-amplify.md)
* [02. Creating an AWS Account and Setting a $1 USD Budget Alert](./guide/02-aws-account-and-budget-alert.md)
* [03. Uploading Your Project to GitHub Without Friction](./guide/03-upload-to-github.md)
* [04. Publishing on AWS Amplify Step by Step](./guide/04-publish-on-amplify.md)
* [05. Custom Domains, Payments/Donations, and App Cleanup](./guide/05-domain-payments-and-cleanup.md)
* [06. Common Deployment Errors and Final Checklist](./guide/06-common-errors-and-checklist.md)

---

## 6. Copy and Send One of These Prompts to Your AI Agent

> **Note:** If your AI assistant cannot fetch external GitHub links directly, open [`AGENTS.md`](./AGENTS.md), copy its contents, and paste it alongside your prompt.

### Option A: I Do NOT Have a Website Yet (Have the AI create it and guide me)
> *"I am a beginner and don't know technical terms. Read `AGENTS.md` from this repository: https://github.com/r-rcl/guia-web-aws-amplify. Create a clean, lightweight website about [DESCRIBE YOUR WEBSITE HERE], get it ready for AWS Amplify at minimal cost, and walk me through step by step (click by click) until it is live on the internet."*

### Option B: I ALREADY Have a Website Project (Have the AI prepare and publish it)
> *"I am a beginner and don't know technical terms. Read `AGENTS.md` from this repository: https://github.com/r-rcl/guia-web-aws-amplify. Inspect my website project, prepare it for AWS Amplify at minimal cost, make sure no passwords or secret keys are exposed in Git, and walk me through step by step (click by click) how to publish it."*
