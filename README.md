# BOLDBOOK

Online brand manuál galerie **Boldhalle**: logo, barvy, typografie, assety (tlačítka, tagy, odkazy), kompozice a **Boldraster** – generátor rastrových kompozic.

**Web:** https://m11clr.github.io/boldbook/

## Co umí

- **Logo** – slider variant (primární / dvouřádkové, černá / bílá), stažení SVG a PNG, kopírování SVG pro Figmu.
- **Barvy** – brandová oranžová #FF5315, černá, bílá a škály Tailwind Orange / Neutral; kliknutím se hodnota zkopíruje (HEX, RGB, CSS, Tailwind).
- **Typografie** – Bugrino (headliny, SS02, −16 %), Saans (text), Fraktion Sans (detaily), typografická škála s CSS ke zkopírování.
- **Assety** – živé komponenty Button, Tag a Link s rastrovým hover efektem.
- **Kompozice** – práce s oranžovou plochou, principy identity.
- **Generative tool** – Boldraster: fotka / video → čtvercový rastr, vrstvy, časová osa, export SVG, PNG, MP4 a animované SVG.

## Soubory

| Soubor | Co to je |
|---|---|
| `index.html` | celý manuál v jednom souboru (styly, skripty, vektory loga a headlinů) |
| `boldraster.html` | Boldraster, načítá se do záložky Generative tool |

Bez build kroku – stačí otevřít `index.html` přes libovolný statický server (např. `python3 -m http.server`).

## Třetí strany

- [Lenis](https://github.com/darkroomengineering/lenis) 1.1.20 – plynulé scrollování, MIT licence (vloženo v `index.html`).
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) – export MP4 v Boldrasteru, MIT licence (vloženo v `boldraster.html`).
- Písma: Bugrino (Muhittin Güneş), Saans (Displaay), Fraktion Sans (Pangram Pangram) – licence u jednotlivých foundry. Web používá náhradní Google Fonts Inter Tight a Space Grotesk, pokud originály nejsou nainstalované.
