# flexstore-uptime

Keeps the FlexCommerce Lite Shopify app at https://flexstore-ug0m.onrender.com awake.

Render's free plan spins a web service down after 15 idle minutes. The app has to answer Shopify's webhooks within 5 seconds and load inside the Shopify admin, so a sleeping instance is a broken app. This repository holds one scheduled workflow that pings the app every 10 minutes, and a weekly commit that stops GitHub from disabling the schedule after 60 days of repository inactivity.

Nothing here is app code. The app itself lives in a private repository.
