# Rudrax Studios — Landing Page

Static landing page (plain HTML, CSS and JS, no build step). Kept separate from the Goli Hodi game repo.

```
index.html    page markup
styles.css    all styles
main.js       nav, scroll reveals, counters, card tilt, ember particles
favicon.svg   logo mark
vercel.json   Vercel config (static, no build)
```

## Run locally

```powershell
python -m http.server 5180
```

Open http://127.0.0.1:5180.

## Deploy to Vercel

Push this folder to its own Git repo and import it at vercel.com/new (Framework preset: **Other**, no build command), or from this folder:

```powershell
npx vercel --prod
```

## Before going live

- Replace `hello@rudraxstudios.com` with your real address.
- Point the social links (`href="#"` in the Contact section) at your profiles.
- Update the placeholder projects (Trishul, Patang) and the job roles.
