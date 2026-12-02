# Kalkyl & offert – instruktioner för Claude Code

Ett kalkyl- och offertverktyg för små hantverksföretag med 1–5 anställda. Hantverkaren räknar internt på alla poster, och kunden får en offert med fyra poster: Arbetskostnad, Material, Servicebil och Sophantering. Offerten har ROT-avdrag och juridiska villkor. Appen startade som ett verktyg för ett badrumsjobb och ska bli en produkt som säljs.

Gränssnitt, offerttexter, commit-meddelanden och dokumentation skrivs på **svenska**.

## Filer

| Fil | Innehåll |
|---|---|
| `index.html` | Hela appen i en fil: HTML, CSS och JS. Ingen byggprocess. |
| `sw.js` | Service worker. Hämtar alltid från nätet först och använder cachen offline. Registreras bara på https. |
| `manifest.webmanifest`, `icon-*.png` | Gör appen installerbar som PWA. |
| `LÄS MIG.md` | Användar- och driftdokumentation. Uppdatera den vid ändringar som användaren märker. |

## Arkitektur i `index.html`

Ett skriptblock längst ner, inneslutet i `{ }`. De viktigaste delarna:

- **`DEF()`**: standardkalkylen (badrum 9,3 m²) med parametrar `p`, offertfält `o` och sektioner `sec` med rader.
- **`norm(x)`**: fyller på saknade fält och **migrerar gamla sparade kalkyler**. Alla framtida migreringar läggs här. Ett exempel finns: betalningsvillkoret flyttades från villkorstexten till fältet `o.betdagar`.
- **`dims()`**: rummets mått. Rummet är L-format: längd, bredd och ett urtag i ett hörn, angivet i mm. Ger golvyta, omkrets och väggyta.
- **`calc()`**: all beräkning.
  - Egen tid kostar `p.timkost` och debiteras med `p.timpris`.
  - Material får påslaget `pMat` och UE-poster påslaget `pUE`.
  - `marg` är ett påslag på alla poster.
  - Servicebilens antal dagar räknas från egna timmar.
  - ROT kan delas på 1 eller 2 personer med andel och tak per person.
- **Kundposter:** typen styr vilken kundpost en rad hamnar i via `kpost()`.
  - `Arbete` och `UE arbete` → Arbetskostnad. Det är underlaget för ROT.
  - `Material` och `UE material` → Material.
  - `Servicebil` och `Sophantering` → sig själva.
- **`offertBody(c)`**: kundofferten.
  - Juridiska texter finns i `PRIS` (pristyp enligt konsumenttjänstlagen), `rotTxt` (ROT-villkor) och `anger` (ångerrätt vid avtal utanför affärslokal).
  - `bilagor(c)` skapar specifikationsbilagor per kundpost. `fitRound()` avrundar raderna så att de summerar exakt till offertens belopp.
  - Utseendet ligger i `OCSS` och delas av förhandsvisning och utskrift.
- **Formulär:**
  - `PF` innehåller parametrarna.
  - `OF` innehåller offertfälten, renderade med `fld`/`oField`. Ett femte element i en post är ett villkor för om fältet visas.
  - `FF` innehåller företagsuppgifterna, som ligger globalt i `DB.firma`.
- **Rendering:** `render()` bygger om DOM:en vid strukturella ändringar. `update()` räknar om och uppdaterar siffror utan att tappa fokus. `changed()` anropas efter varje ändring och sköter ångra, autoversion och sparning.
- **Lagring:**
  - **`localStorage`** under nyckeln `DBKEY = 'badrumskalkyl:v1'`.
  - **Sparfil:** en valfri fil (File System Access API, Chrome/Edge). Handtaget sparas i IndexedDB `kalkyl-fil`. `persist()` skriver till båda.
  - **Säkerhetskopia och sparfil** använder samma format, `payload()`. Inläsning sker med `mergeData()`, där den nyaste versionen av varje kalkyl vinner.
- **Historik:**
  - Ångra och gör om ligger bara i minnet (`UNDO`/`REDO`).
  - `snapshot()` sparar versioner per kalkyl: automatiskt när en kalkyl öppnas och var tionde minut, plus egna namngivna versioner.
  - Borttagna kalkyler ligger i papperskorgen `DB.trash` i 30 dagar.
- **Mobil (≤600 px):**
  - Sektionerna och parameterkortet är hopfällbara, och `OPEN`-mängden styr vilka som är öppna.
  - Kalkylraderna visas som kort via CSS grid på `.stack`.
  - Sekundära knappar ligger under "Fler val".

### Datamodell

```
DB = { jobs: { [id]: { id, name, upd, S, versions: [{ts,label,manual,tot,S}] } },
       cur, mall, mallPrev, trash: [...], firma: {namn, org, adress, tel, epost, bankgiro, momsreg, fskatt, logo(dataURL)} }
S  = { ts, p: {lang, bred, ulang, ubred, hojdmm, oppningar, spill, timpris, timkost, pMat, pUE, marg, bil, folk, dag, moms, rot, rotPers, rotPct, rotTak},
       o: {titel, kund, pnr, adress, bostad, fastighet, brfOrg, lgh, kund2, pnr2, andel, nr, datum, giltig, betdagar, pristyp, utanfor,
           bil_Arbetskostnad, bil_Material, bil_Servicebil, bil_Sophantering, bilPris, beskr, villkor},
       sec: [{ id, n, rows: [{ id, n, t, a, u, pr, on, l, l0, r, r0 }] }] }
```

Fälten i en rad:
- `t` är typen.
- `a` är antal och `pr` är à-pris.
- `l` är en automatisk mängd, till exempel `{b:'vaggS', f:1}`. `l0` är originalet som ⟲ återställer.
- `r: 'tim' | 'bil'` hämtar priset från parametrarna.
- `on: false` betyder att raden inte är med i offerten.

## Får inte ändras utan migrering

- **`DBKEY` och sparfilsformatet (`payload()`, `app:'badrumskalkyl', version:1`).** Användarnas kalkyler ligger i dem, och Windows-programmet ska läsa in befintliga sparfiler och säkerhetskopior i samma format.
- **Interna siffror syns aldrig för kunden.** Det gäller vår kostnad, påslag, timkostnad och marginal.
- **Arbete och material hålls alltid isär** på offerten och i bilagorna, eftersom ROT bara gäller arbetskostnaden.
- **Juridiska texter** bygger på Skatteverkets och Konsumentverkets regler i december 2026: ROT 30 %, tak 50 000 kr per person och år, och 75 000 kr för rot och rut tillsammans. De ska granskas av en jurist innan appen säljs, och kontrolleras när reglerna ändras.

## Så testar vi

- Starta en lokal server, till exempel `python -m http.server 8765`, och öppna appen i Chrome.
- Kontrollera både dator (1280 px) och mobil (390 px), och att konsolen inte visar några fel.
- Viktiga flöden att prova:
  - ändra parametrar och kontrollera summorna;
  - bocka ur rader och sektioner;
  - ny, kopierad och borttagen kalkyl, och papperskorgen;
  - ångra och historik;
  - säkerhetskopia ut och in;
  - delad ROT;
  - bilagor, där radernas summa ska vara lika med offertens belopp;
  - skriv ut som PDF och kontrollera sidbrytningarna.
- Tidigare har vi kört Playwright med Chrome headless för skärmbilder och automatiska kontroller.

## Läge i december 2026

- **GitHub Pages:** kollegan använder i dag webbappen på `https://sebtos25.github.io/Offert-verktyg/`. Därför måste repot vara **publikt tills vidare**. GitHub Pages får dessutom inte användas för kommersiell försäljning.
- **Cloudflare Pages:** ett projekt är kopplat till repot och publicerar `main` automatiskt. Adressen finns i Cloudflare-panelen. Sajten ska bli nedladdningssida och uppdateringsserver för Windows-programmet.

## Affärsbeslut

- **Målgrupp:** hantverksföretag med 1–5 anställda.
- **Pris:** 1 000 kr exkl. moms som engångsavgift. Ingen månadskostnad. Nya funktioner säljs senare som moduler.
- **Lagring hos kunden:** ingen server, ingen inloggning och ingen kunddata hos oss. Därför blir vi inte personuppgiftsbiträde.
- **Licensnyckel som kontrolleras offline:** den signeras av oss och verifieras med en publik nyckel i appen. Den innehåller företagsnamn och vilka moduler som är upplåsta.
- **Alltid gratis:** buggfixar och regeländringar, till exempel ny ROT-procent.

## Nästa steg, i den här ordningen

1. **Windows-program med Tauri v2**, inte Electron.
   - Återanvänd `index.html` som gränssnitt.
   - Spara `DB` som fil i Dokument (till exempel `Dokument\Kalkyl\Kalkyler.json`) via Tauris filsystemplugin. `localStorage` får bara vara cache.
   - Första gången programmet startas ska det gå att importera en befintlig sparfil eller säkerhetskopia. Det är så kollegan flyttar över.
   - Spara offerten som PDF via en "Spara som"-dialog.
   - Service workern ska inte registreras i programmet. Den registreras bara på https, så det fungerar redan.
2. **Bygget:**
   - Lokalt med `npm run tauri build`.
   - I GitHub Actions på `windows-latest`.
   - Först en osignerad testversion.
3. **Automatiska uppdateringar** med Tauris uppdateringsplugin. Installationsfiler och `latest.json` ska ligga på ett publikt ställe, till exempel Cloudflare-sajten, eftersom repot ska bli privat.
4. **Licensnyckel och modulsystem.**
5. **Kodsignering** med Microsoft Artifact Signing innan försäljningen börjar.
6. **När kollegan kör programmet och allt finns med:** gör repot privat och stäng av GitHub Pages.

### Senare

- Mallar för fler jobbtyper än badrum.
- En startguide för företagsuppgifter, timpris och logga.
- Licensvillkor och integritetspolicy, och juridisk granskning.
- Mac-version.
- Test på iPhone/Safari, där sparfilen inte fungerar.
