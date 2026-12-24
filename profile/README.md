<p align="center">
<a href="https://pushimo.com/">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/hero-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/hero-light.svg" alt="Pushimo push notifications: alerts from Stripe, GitHub, Claude, WordPress, Docker and n8n arrive on a phone" width="100%">
</picture>
</a>
</p>

<h1 align="center">Push notifications from any app or server</h1>

<p align="center">
<a href="https://pushimo.com/">Pushimo</a> is a <b>push notification API</b> with ready-made apps. Your code, websites and tools send the alert.<br>Your phone and computer show it in seconds.
</p>

<p align="center">
<a href="https://pushimo.com/signup/"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-start.svg" alt="Create a free Pushimo account" width="264"></a>
<a href="https://pushimo.com/docs/"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-docs.svg" alt="Read the push notification API documentation" width="264"></a>
<a href="https://github.com/pushimo/pushimo-community"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-community.svg" alt="Join the Pushimo community on GitHub" width="264"></a>
</p>

## Send a push notification with one request

[Create a free account](https://pushimo.com/signup/), connect [the app](https://pushimo.com/download/), copy your API key and run:

```sh
curl https://api.pushimo.com/v1/push \
  -H "Authorization: Bearer $PUSHIMO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source": "Server", "title": "Backup finished", "message": "All files are safe."}'
```

That is the whole setup. See what the [push notification API service](https://pushimo.com/push-notification-api-service/) can do, or follow the [step-by-step API guide](https://pushimo.com/push-notification-api/).

## Official SDKs

Open source, one per language. Each button opens the GitHub repository.

<p align="center">
<a href="https://github.com/pushimo/pushimo-javascript"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-javascript.svg" alt="JavaScript and TypeScript push notification SDK" width="264"></a>
<a href="https://github.com/pushimo/pushimo-python"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-python.svg" alt="Python push notification SDK" width="264"></a>
<a href="https://github.com/pushimo/pushimo-php"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-php.svg" alt="PHP push notification SDK" width="264"></a>
<a href="https://github.com/pushimo/pushimo-laravel"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-laravel.svg" alt="Laravel push notification package" width="264"></a>
<a href="https://github.com/pushimo/pushimo-symfony"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-symfony.svg" alt="Symfony push notification bundle" width="264"></a>
<a href="https://github.com/pushimo/pushimo-go"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-go.svg" alt="Go push notification SDK" width="264"></a>
<a href="https://github.com/pushimo/pushimo-dotnet"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-dotnet.svg" alt=".NET push notification SDK" width="264"></a>
</p>

## No code needed

Install one of these, connect it, and choose your alerts.

<p align="center">
<a href="https://pushimo.com/wordpress/"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-wordpress.svg" alt="WordPress push notification plugin for site owners" width="264"></a>
<a href="https://github.com/pushimo/pushimo-prestashop"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-prestashop.svg" alt="PrestaShop order notification module" width="264"></a>
<a href="https://github.com/pushimo/pushimo-magento2"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-magento.svg" alt="Magento 2 order notification extension" width="264"></a>
<a href="https://pushimo.com/github-push-notifications/"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-github-app.svg" alt="GitHub push notifications for failed workflows, reviews and mentions" width="264"></a>
<a href="https://github.com/pushimo/pushimo-laravel-dashboard"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-laravel-dashboard.svg" alt="Laravel notification dashboard" width="264"></a>
<a href="https://pushimo.com/ai-tools/"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-ai-tools.svg" alt="Push notifications from Claude and other AI tools" width="264"></a>
</p>

## What people use it for

- **Servers:** [Docker container down](https://pushimo.com/docker-container-down-notifications/), [Uptime Kuma alerts](https://pushimo.com/uptime-kuma-notifications/), [Grafana alerts](https://pushimo.com/grafana-alerts-notifications/), [Proxmox backups](https://pushimo.com/proxmox-backup-notifications/)
- **Stores:** [WooCommerce new orders](https://pushimo.com/woocommerce-new-order-notifications/), [WordPress order notifications](https://pushimo.com/wordpress-order-notification-plugin/), [Stripe payments](https://pushimo.com/stripe-payment-notifications/)
- **Automation:** [n8n](https://pushimo.com/n8n-push-notifications/), [Zapier](https://pushimo.com/zapier-push-notifications/), [Make](https://pushimo.com/make-com-push-notifications/), [any webhook](https://pushimo.com/webhooks-to-push-notifications/)
- **Home and devices:** [Home Assistant](https://pushimo.com/home-assistant-push-notifications/), [Arduino and ESP32](https://pushimo.com/arduino-esp32-push-notifications/)
- **Email:** [turn any email into a push](https://pushimo.com/mail-to-push/)

Every guide is on the [integrations page](https://pushimo.com/integrations/).

**Copy a working example from GitHub:** [website downtime alerts](https://github.com/pushimo/website-downtime-alerts) · [GitHub Actions failure notification](https://github.com/pushimo/github-actions-failure-notification) · [Uptime Kuma push notifications](https://github.com/pushimo/uptime-kuma-push-notifications) · [Proxmox backup notifications](https://github.com/pushimo/proxmox-backup-notifications)

## Get the app

<p align="center">
<a href="https://play.google.com/store/apps/details?id=com.pushimo.pushimo"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-google-play.svg" alt="Get the Pushimo Android app on Google Play" width="264"></a>
<a href="https://apps.microsoft.com/detail/9pfj5571dwj7"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-microsoft.svg" alt="Get Pushimo Desktop for Windows from the Microsoft Store" width="264"></a>
<a href="https://chromewebstore.google.com/detail/pushimo-push-notification/aelmpgklkmhbbhjadafaahodmankkobc"><img src="https://raw.githubusercontent.com/pushimo/.github/HEAD/profile/assets/button-chrome.svg" alt="Add the Pushimo extension from the Chrome Web Store" width="264"></a>
</p>

<p align="center">The iPhone app is coming. <a href="https://pushimo.com/notify/?app=ios">Tell me when it is ready</a>.</p>

## Questions

**Is Pushimo free?** Yes. The API Free plan sends 100 push notifications a month and the WordPress plugin has its own free plan with 1,000. Compare the [plans and prices](https://pushimo.com/pricing/).

**Do I need to build a mobile app?** No. You install the Pushimo app and your alerts arrive there.

**Is it for marketing messages?** No. Pushimo sends alerts to you and your own devices, not to your visitors.

**Where do I get help?** Ask in [GitHub Discussions](https://github.com/orgs/pushimo/discussions), read the [FAQ](https://pushimo.com/faq/) or [contact us](https://pushimo.com/contact/).

---

<p align="center">
<a href="https://pushimo.com/">Website</a> · <a href="https://pushimo.com/features/">Features</a> · <a href="https://pushimo.com/pricing/">Pricing</a> · <a href="https://pushimo.com/docs/">Documentation</a> · <a href="https://pushimo.com/blog/">Blog</a> · <a href="https://pushimo.com/status/">Status</a> · <a href="https://github.com/orgs/pushimo/repositories">All repositories</a>
</p>
