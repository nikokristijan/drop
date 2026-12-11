# drop – teaser stranica

Jedna statična stranica: iPhone na crnoj pozadini (okvir, Dynamic Island, statusna traka,
zaključani ekran s widgetima i obavijestima). Posjetitelj "očisti" obavijesti i na kraju ostane
jedna: **"Prvi drop stiže uskoro."** s poljem za e-mail. Na mobitelu okvira nema, ekran je puni.

Obavijesti su napisane kao prave: grupirane poruke (stack koji se otvara dodirom, "Prikaži manje"), Mail s podnaslovom, banka, dostava, kalendar, vrijeme... Vremena se sama osvježavaju ("sad", "2 min", "1 h"), a nekoliko sekundi nakon učitavanja stigne nova poruka. Geometrija kartica (radijus 24, razmaci, tipografija) usklađena je s iOS komponentama iz Framework7 i Konsta UI.

Što radi: swipe ulijevo na obavijesti (Opcije / Očisti), ⓧ → "Očisti sve", povlačenje s dna
otključava (Face ID animacija) na početni zaslon s aplikacijama, a aplikacija **drop** s
bedžem "1" otvara istu prijavu. Control Center (klik na signal/wifi ili povlačenje
s vrha) ima zrakoplovni način (bez veze prijava ne prolazi), svjetlinu, tihi način, štednju baterije...
Tipke sa strane rade (tihi prekidač, glasnoća, uključivanje).

Skrivene stvari (nigdje se ne broje): Dynamic Island, svjetiljka, kamera i okidač, baterija,
widgeti, sat (3 klika), Mama (poruka i poziv iz Telefona), tipka za uključivanje, dugi pritisak
na ikonu (jiggle mode + pokušaj brisanja drop aplikacije), Konami kod i još poneka.
Pronađene se šalju uz e-mail u polju `secrets`.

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

## Poklon: pozadine za mobitel

Nakon prijave (u kartici na zaključanom ekranu ili u aplikaciji **drop**) otključava se poklon.
Prijava na zaključanom ekranu pošalje obavijest "Poklon za tebe 🎁" koja vodi u aplikaciju,
a u aplikaciji se pojavi galerija: dodir na sliku postavlja je kao pozadinu *na tom mobitelu u
stranici*, a gumb "Preuzmi" skida pravu datoteku. Odabrana pozadina i prijava pamte se u browseru.

Trenutne pozadine su **demo**. Zamijeni ih pravima u `assets/wallpapers/`:

```
assets/wallpapers/drop-01-plava.jpg   puna slika, preporuka 1290 x 2796 px (iPhone Pro Max)
assets/wallpapers/thumb-01-plava.jpg  mala verzija za galeriju, 360 x 780 px
```

Imena i popis su u konstanti `WALLS` u `index.html` (npr. dodaj peti red s `f: '05-ime'`).
Napomena: stranica je statična, pa su datoteke tehnički dostupne svakome tko zna URL.
Ako poklon mora biti strogo iza prijave, treba ga posluživati preko servisa koji provjerava adresu.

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
