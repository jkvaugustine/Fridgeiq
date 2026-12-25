# FridgeIQ

Mobile-first smart kitchen app: food inventory, expiry alerts, shopping list with estimated bill, family profiles, AI label scan, AI chef and diet plans.

## Run
Open `index.html` in a browser, or deploy this folder to Netlify (drag and drop, or connect the Git repo; no build step).

## What works where
- Everywhere: register/login (device lock only), family setup, fridge, expiry alerts, shopping and bill, history, profile, light/dark theme. Data is saved in the browser.
- Only inside Claude artifacts: AI label scan, AI chef, diet plans, photo storage, database sync (they use `window.claude`).

## Not built yet
Nutrition, meal planner, push notifications, real cloud accounts (planned: Supabase), Android app (planned: Capacitor).

## Notes
The login is a hashed-password lock on one device, not a server account.
