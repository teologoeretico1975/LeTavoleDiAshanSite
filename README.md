# Percy Studio — sito

Sito di Percy Studio (https://www.percystudio.it), con la pagina di *Le Tavole di Ashan*, la privacy policy e la pagina tester. Italiano e inglese. Statico, servito da GitHub Pages dal ramo `main`.

## Marchio (dal 15 dicembre 2026)

Manuel ha unificato marchio e social sotto **Percy Studio**: questo sito è la casa dello studio, PercyStudioShop è la sua bottega su Etsy, Tarot Battle e Le Tavole di Ashan sono giochi dello studio. **Percy**, il maghetto col cappello viola e il d20 d'oro, è il volto di tutto e prende il posto del monogramma P anche qui.

- **Stato al 26 dicembre 2026**: Tarot Battle è uscito il 22 dicembre e la home (IT e EN) ha il pulsante «Gioca su itch.io». Il restyling con Percy non è ancora partito: il sito resta com'è (monogramma P, verde acqua, Familjen Grotesk e Source Serif 4) ed è previsto per gennaio, da proporre a Manuel prima di farlo. Contatti su info@percystudio.it, privacy su privacy@percystudio.it.
- Cosa cambierà, da proporre a Manuel prima di farlo: Percy in testa alla pagina e come favicon, colori e caratteri della bibbia di brand (`assets/palette/` e `docs/BRAND_BIBLE.md` di `percystudio-brand`), slogan allineato a «Games with a story inside. Figures you can hold.» (oggi «Logic games with a story inside»), un link alla bottega Etsy.
- Riferimento unico: il repository privato della bibbia di brand `teologoeretico1975/percystudio-brand` (<https://github.com/teologoeretico1975/percystudio-brand>): gerarchia e regole nel `README.md`, colori e caratteri in `assets/palette/` (`palette.css` pronto da usare), loghi e Percy (anche favicon) in `assets/`. Per il restyling i file si prendono da lì.
- I link al sito si scrivono sempre con `www`.

## Struttura

```
index.html            Home dello studio (IT)
en/index.html         Home dello studio (EN)
ashan/index.html      Le Tavole di Ashan (IT)
en/ashan/index.html   Le Tavole di Ashan (EN)
privacy.html          Privacy policy (IT + EN, stesso URL)
tester.html           Programma tester (IT + EN, noindex)
sitemap.xml           Sitemap per i motori di ricerca (da aggiornare a ogni nuova pagina)
robots.txt            Esclude tester.html e indica la sitemap
css/studio.css        Stile dello studio (chiaro/scuro automatico)
css/ashan.css         Stile del gioco, privacy e tester (scuro)
js/                   board.js (scacchiera in home), lang.js, contact.js
assets/images/        hero.jpg, og.jpg, screenshot_*.webp
```

`privacy.html` e `tester.html` restano agli stessi indirizzi di prima: il primo è l'URL registrato nella scheda Google Play, il secondo è nelle istruzioni ai tester.

## Email

L'indirizzo non è scritto in chiaro nell'HTML: compare al clic su "Mostra email" (`js/contact.js`, con i valori in `data-u` e `data-d`).

## Dominio

Dominio personalizzato in `CNAME`. Impostazioni: Settings → Pages.

## Google Search Console

La proprietà di dominio `percystudio.it` è verificata con un record TXT `google-site-verification=…` nella zona DNS su Aruba, accanto ai record SPF e DMARC. Non va rimosso: Google lo ricontrolla periodicamente.

La sitemap è `https://www.percystudio.it/sitemap.xml`, già inviata in Search Console. Usa gli indirizzi con `www` (come in `CNAME`) e indica per ogni pagina la versione nell'altra lingua. Non si aggiorna da sola: ogni nuova pagina pubblica va aggiunta a mano. `tester.html` resta fuori dalla sitemap ed è esclusa in `robots.txt`.
