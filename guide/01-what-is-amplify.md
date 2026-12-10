# 1. What Is AWS Amplify, What Came Before, and When It Fits

## Before Amplify
Publishing a website on AWS previously meant stitching separate components together manually—compute or storage/CDN resources, network and permission rules, TLS/SSL certificates, and deployment steps. For beginners, that was slow and easy to misconfigure.

## AWS Amplify Today
Amplify connects your GitHub repository to an automated build and hosting pipeline that compiles your code, serves it over `https://`, and updates it whenever you push changes.

## When It Fits (and When to Consider Alternatives)
* **Good fit:** Landing pages, portfolios, small business sites, projects accepting payments or donations, or web apps where you want Git-based deploys without per-seat pricing or heavy upfront servers.
* **Consider other options if:** You need full OS-level root control on a dedicated/VPS server or an architecture outside AWS.
