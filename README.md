# Jumbo Bestelplatform – Vercel versie

Dit project is klaar om op Vercel te deployen.

## Lokaal starten
1. `npm install`
2. `npm run dev`

## Deployen op Vercel
1. Upload deze map naar GitHub of upload de zip in Vercel.
2. Vercel detecteert automatisch Next.js.
3. Deploy.

## Belangrijk
Deze versie gebruikt nog `localStorage` in de browser.
Dat betekent:
- goed voor demo, testen en tonen
- niet geschikt voor echte gedeelde live data tussen verschillende gebruikers/devices

Voor echte live werking moet dit nog gekoppeld worden aan een backend zoals Supabase of Firebase.
