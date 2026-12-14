# 🏠 Upland Rent Tracker

**Never lose UPX to the uncollected-earnings cap again.**

In Upland, your property earnings stop accumulating once they hit your status
cap (40 UPX for Uplanders). Collect too late and the rent in between is simply
gone. This little tool does the maths for you:

- 📈 Shows how much rent has accrued since your last collection
- ⏰ Tells you the exact date and time your cap will be full — collect before then
- ✅ One click on *"I collected"* adds the accrued rent to your balance and restarts the timer
- 🏘️ Property list with monthly rent, purchase price and yield per year
- 💾 Everything is stored locally in your browser (localStorage) — no account,
  no login, no server, and JSON export/import for backups
- 🌍 Available in 8 languages: English (default), Deutsch, Español, Français,
  Italiano, 中文, हिन्दी (Hindi) and Русский (Russian) — switch at the top of
  the page, your choice is remembered

**▶️ Use it right in your browser:** <!-- add your GitHub Pages link here after publishing -->

## How it works

Daily rent = monthly rent × 12 ÷ 365. Accrued earnings grow from your last
collection until they reach your cap. Caps by status (Upland announcement,
2023): Visitor 12 · Uplander 40 · Pro 500 · Director 12,000 ·
Executive 280,000 · Chief Executive 8,000,000 UPX. If the caps ever change,
there is a custom-cap field in the settings.

## Run it yourself

It's a single `index.html` file with no dependencies. Download it, open it in
any browser, done — or fork this repo and enable GitHub Pages
(*Settings → Pages → Deploy from branch*).

## Rules-friendly by design

This is a calculator, not a bot. It never logs into Upland, never automates
anything and never touches your account — you type in your numbers by hand and
collect in the game yourself. That keeps it fully within the Upland
Constitution (Article IV) and the Terms of Service.

## Support

If this tool saved you some UPX, a small donation is very welcome:
**[Donate via PayPal](https://www.paypal.me/MLehnen611)**

Unofficial fan tool, not affiliated with Upland.
