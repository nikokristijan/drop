# drop – teaser stranica

Jedna statična stranica u obliku zaključanog ekrana mobitela. Posjetitelj
"očisti" obavijesti (Feed, Stories, Screen Time...) i na kraju ostane jedna:
**"Prvi drop stiže uskoro."** s poljem za e-mail. Uz to je skriveno 7 tajni
(baterija, svjetiljka, kamera, sat, Mama, ikona lokota, Konami kod).

Nema build koraka, nema ovisnosti. Cijela stranica je `index.html` + `assets/`.

```
index.html          glavna stranica (CSS i JS su unutra)
assets/fonts/       Libre Franklin + DM Mono (self-hosted, OFL licenca)
assets/favicon.svg  monogram iz naljepnica
assets/og.jpg       slika za dijeljenje linka (Instagram bio, WhatsApp...)
variants/           alternativne verzije, rade samostalno
  start.html          crna pozadina + XP "start" tipka i prozor
  secrets.html        isto + 6 skrivenih stvari (screensaver, bsod, Konami...)
  stickers.html       holografski list naljepnica koje se skidaju
```

## 1. Spoji prikupljanje e-mailova (obavezno prije objave)

Dok to ne napraviš, stranica radi u **demo načinu**: adresa se sprema samo u
browser posjetitelja i nigdje se ne šalje.

Otvori `index.html`, nađi na početku `<script>` bloka:

```js
const CONFIG = { endpoint: '' };
```

i upiši URL svog servisa. Stranica šalje `POST` s JSON-om
`{ "email": "...", "source": "drop.hr", "variant": "...", "secrets": [...], "ts": "2026-..." }`.
Polje `secrets` su tajne koje je posjetitelj našao prije prijave (zgodno za
vidjeti tko su najveći fanovi). Skriveno `hp_field` polje služi kao zamka za botove.

Najbrže opcije:

- **Formspree** (free): napravi formu, kopiraj `https://formspree.io/f/xxxxxxx`.
- **Buttondown / Mailchimp / Brevo**: koristi njihov API ili form endpoint ako
  želiš odmah slati newsletter s iste liste.
- **Google Apps Script** koji upisuje red u Google Sheet (besplatno, 15 linija koda).

Isto vrijedi za svaku datoteku u `variants/` ako ih objaviš.

## 2. Objava

Bilo koji statični hosting: Netlify / Vercel / Cloudflare Pages (povuci mapu u
dashboard), GitHub Pages, ili FTP na postojeći hosting. Postavi domenu i
provjeri da `index.html` leži u rootu.

Nakon što znaš domenu, u `<head>` zamijeni `https://drop.hr/assets/og.jpg`
pravim URL-om (scraperi traže apsolutni link).

## 3. Što možeš mijenjati

- **Obavijesti**: polje s popisom obavijesti u JS-u (naslov, tekst, aplikacija).
- **Završna kartica**: tekst "Prvi drop stiže uskoro." i poruke uspjeha/greške.
- **Privola**: dodaj kratku napomenu o privatnosti i link na politiku (GDPR) ispod polja za e-mail.

Stranica poštuje `prefers-reduced-motion`.
