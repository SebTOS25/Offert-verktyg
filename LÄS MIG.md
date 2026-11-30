# Kalkyl & offert – installerbar app

En fristående webbapp. Den behöver ingen server, inget konto och ingen Claude. Den kan installeras som skrivbordsapp i Chrome och Edge.

## Filer

| Fil | Vad den gör |
|---|---|
| `index.html` | Hela appen: kalkyl, offert, lagring |
| `manifest.webmanifest` | Gör att appen kan installeras (namn, ikon, färg) |
| `sw.js` | Gör att appen fungerar offline och hämtar nya versioner automatiskt |
| `icon-192.png`, `icon-512.png` | Appikonen |

## Publicera (en gång)

Appen måste ligga på en https-adress för att kunna installeras.

**GitHub Pages (rekommenderas, med versionshistorik)**
1. Skapa ett nytt repo på github.com, till exempel `kalkyl`.
2. Klicka på **Add file → Upload files** och ladda upp alla filer i den här mappen.
3. Gå till **Settings → Pages**. Välj **Deploy from a branch**, branch `main` och mapp `/ (root)`, och spara.
4. Efter någon minut ligger appen på `https://<ditt-användarnamn>.github.io/kalkyl/`.

**Netlify (snabbast)**
1. Gå till app.netlify.com/drop.
2. Dra in mappen. Du får en adress direkt.
3. Skapa ett konto och gör anspråk på sidan, annars försvinner den efter en tid.

## Installera hos användaren

1. Öppna adressen i Chrome eller Edge.
2. Klicka på **Installera som app** i appen, eller på installationsikonen i adressfältet.
3. Gå längst ner på fliken Kalkyl och klicka på **Skapa ny sparfil**. Lägg filen i OneDrive eller Dokument. Efter det skrivs alla kalkyler dit automatiskt.

## Så sparas data

- **I webbläsaren:** sparas automatiskt vid varje ändring. Appen ber webbläsaren att inte rensa den.
- **I sparfilen på datorn:** en kopia av allt skrivs dit automatiskt. Försvinner något ur webbläsaren läses det tillbaka från filen nästa gång appen startar. Ibland ber webbläsaren om lov igen, och då klickar man på **Återanslut sparfilen**.
- **Ångra och historik:** Ångra (Ctrl+Z) och Gör om gäller ändringar sedan kalkylen öppnades. Under **Historik** sparas versioner automatiskt när en kalkyl öppnas och var tionde minut, och man kan spara egna namngivna versioner. Borttagna kalkyler ligger i papperskorgen i 30 dagar, och den föregående mallen kan också återställas.
- **Säkerhetskopia:** knappen laddar ner en fil manuellt, till exempel inför ett datorbyte.

Du som utvecklare ser inga av användarens kalkyler. De finns bara på hans dator.

## Uppdatera appen

1. Ändra `index.html` och ladda upp den till samma ställe.
2. Användaren får den nya versionen automatiskt nästa gång han öppnar appen med internet.
3. Hans kalkyler påverkas inte.

**Ändra aldrig** `DBKEY` i `index.html` (`badrumskalkyl:v1`) och byt inte adress. Då hittar appen inte de sparade kalkylerna. Om adressen måste bytas läser användaren in sin sparfil eller säkerhetskopia på den nya adressen.

## Var saker finns i koden

- **Standardposter och priser för en ny kalkyl:** funktionen `DEF()`. Användaren kan också spara en egen mall i appen.
- **Parametrar i rutnätet:** listan `PF`.
- **Offertens innehåll och utseende:** `offertBody()` och `OCSS`.
- **Juridiska texter på offerten:** pristyperna i `PRIS`, ROT-villkoren i `rotTxt` och ångerrätten i `anger`, alla i `offertBody()`. Kontrollera dem mot Skatteverket och Konsumentverket när regler ändras, till exempel ROT-procent och tak.
- **Företagsuppgifter och logga:** sparas gemensamt för alla kalkyler i `DB.firma` (formuläret `FF`).
- **Beräkningarna:** `calc()`.
