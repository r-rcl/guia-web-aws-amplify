# 5. Custom Domains, Payments/Donations, and App Cleanup

## Connecting a Custom Domain
Once you buy your domain (for example `yourname.com`), open your Amplify app -> **Hosting -> Custom domains**, add the domain, and follow the DNS records shown in the console until active.

## Payments and Donations Safely
* Link or integrate trusted payment/donation providers.
* **Never** place secret/private keys inside frontend HTML, CSS, or browser JavaScript. Put needed configuration variables under **Hosting -> Environment variables**.

## Deleting a Test App
If you were only testing and no longer need the app, go to **App settings -> General settings -> Delete app** and confirm so no test app remains active.
