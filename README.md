# 🧱 ZETRIS

Žiarivý tetris na tmavomodrom gradiente — jednoduchá PWA hra pre iPhone, stavaná pre 6‑ročné
dieťa: pomalé tempo, ovládanie gestami priamo na hracej ploche (úplne bez tlačidiel),
plynulé animácie a marker, kam kocka dopadne.

Celá hra je jeden `index.html` bez závislostí — hracia plocha je roztiahnutá na **100 % šírky
displeja** (10 stĺpcov, počet riadkov sa prispôsobí výške telefónu) a kreslí sa ostro
v plnom rozlíšení displeja (retina).

## Ako spustiť na iPhone a pridať na plochu

1. Zapni **GitHub Pages**: na GitHube *Settings → Pages → Deploy from a branch →*
   vetva `main`, priečinok `/ (root)` → Save.
2. O chvíľu hra beží na `https://zayomedia.github.io/test/`.
3. Otvor túto adresu v **Safari** na iPhone.
4. Klepni na **Zdieľať** (štvorček so šípkou) → **Pridať na plochu** → **Pridať**.
5. Hotovo — na ploche je ikonka Zetris, hra sa spúšťa na celú obrazovku
   a vďaka service workeru funguje **aj úplne offline** (aj v lietadlovom režime).

> Núdzová alternatíva bez hostingu: ulož si `index.html` do aplikácie Súbory
> a otvor ho — hra funguje aj tak, len bez ikonky na ploche.

## Ovládanie — len gestá, žiadne tlačidlá

| Gesto | Akcia |
|---|---|
| ťahaj prstom do strán | kocka nasleduje prst (posúvanie) |
| ťukni kdekoľvek na plochu | otočenie kocky |
| rýchlo švihni prstom dole | rýchle zasunutie kocky naspodok |

Pomalé potiahnutie dole kocku nezhodí — zasunutie spustí len rýchly švih,
aby dieťa nezhadzovalo kocky omylom. Návod na gestá je aj na úvodnej obrazovke.

Na klávesnici (počítač): šípky = pohyb a otočenie, medzerník = zasunutie, `P` = pauza.

## Funkcie

- 🌌 **žiarivé farby na tmavomodrom gradiente** — super jednoduché zaoblené kocky
  bez rámikov a čiar, padajúca kocka jemne svieti; čisté menu v štýle Apple
- 🌀 **plynulé animácie** — hladké otáčanie aj posúvanie kocky, kreslené
  pixel-perfect v natívnom rozlíšení displeja
- 🎆 **20 pompéznych efektov pri zmazaní riadku** — pri každom zmazaní sa náhodne
  spustí iný: ohňostroj, rakety, konfety, hviezdy, dúhová vlna, rázová vlna, kruhy,
  fontána, špirála, bubliny, meteory, rozbitie na úlomky, srdiečka, hviezdičky,
  laser, vír, zlatý dážď, pochvalný nápis, blesky alebo plamene
- 🐢 pomalé padanie pre malé deti (1,2 s na riadok, zrýchľuje len jemne)
- 👻 priesvitný **marker dopadu** vo farbe kocky ukazuje, kam zapadne
- 🧒 štedrý čas na doposunutie kocky po dopade
- 🏆 **skóre pre viacerých hráčov** — každý hráč má meno a svoj rekord,
  na konci hry sa ukáže rebríček (ukladá sa lokálne v telefóne)
- 🔊 zvuky: **dopad kocky** (buchnutie), **zmazanie riadku** (melódia),
  švih, otočenie, nová úroveň… (dajú sa vypnúť tlačidlom ♪);
  ak iPhone nehrá, skontroluj prepínač tichého režimu
- 📴 offline PWA — manifest + service worker, inštalácia na plochu

## Súbory

| Súbor | Účel |
|---|---|
| `index.html` | celá hra (HTML + CSS + JS v jednom súbore) |
| `manifest.webmanifest` | PWA manifest (meno, ikony, celoobrazovkový režim) |
| `sw.js` | service worker — cache pre offline hranie |
| `icon-*.png` | čiernobiele ikonky (180/192/512 px, generované skriptom) |
