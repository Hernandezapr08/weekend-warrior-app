# Weekend Warrior

A jobs, customers, invoicing, and expense tracker. Static app, no build step, no backend.

## Deploy

1. Push this folder to a new GitHub repo (see commands below).
2. Go to vercel.com, sign in with GitHub, click "Add New Project", and import this repo.
3. Leave all settings as default (no framework, no build command) and click Deploy.
4. Vercel gives you a live URL immediately; add a custom domain under Project Settings → Domains if you have one.

## Push to GitHub

```
git remote add origin https://github.com/YOUR_USERNAME/weekend-warrior.git
git push -u origin main
```

## Notes

- Data is stored in the browser's local storage, per device/browser. It does not sync across devices.
- The app is installable (PWA): open the deployed URL on your phone or desktop and use "Add to Home Screen" / the browser's install prompt.
