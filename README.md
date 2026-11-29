# Bamse – mitt samlarregister

En enkel webbapp för en personlig samling av den svenska serietidningen Bamse.

## Vilka årgångar ingår?
Årslistan omfattar Bamsetidningen från 1973 till 2026. Bamse började som veckoserie i Allers 1966, och den egna serietidningen kom i januari 1973. Allers-numren ingår inte i denna årgångslista; de kan behöva ett separat register eftersom de inte är numrerade som Bamsetidningens årgångar. Se [Bamses historik](https://www.bamse.se/rune-andreasson/) och [Bamsetidningen](https://www.bamse.se/bamsetidningen/).

## Funktioner
- Årgångsvy för 1973–2026.
- Markera enskilda nummer som ägda.
- Markera alla eller avmarkera alla i vald årgång.
- Tydliga statusfärger: grönt = äger, rött = saknar efter att numret bedömts, grått = ej bedömt.
- Separat lista över alla tidningar med filter för år och status.
- Skick, anteckningar, eget omslagsfoto och bildlänk per nummer.
- Statistik, utskrift samt export/import av JSON-säkerhetskopia.
- Samma lagringsnyckel som tidigare version: `bamse-samlarregister-v1`.

## Viktigt om årgångarna
Årtal och nummer 1973–1998 är markerade som kontrollerade enligt det underlag som använts i projektet. 1999–2026 är fortfarande preliminära och behöver kontrolleras mot katalogen innan de kan betraktas som kompletta. Appen visar därför detta i årgångsvyn. Antalet poster är en arbetslista, inte ett påstående om att varje nummer är slutligt verifierat.

## Omslagsbilder
SVG-filerna i `covers/` är dekorativa platshållare, inte verkliga tidningsomslag; de visas inte i appen och utesluts från Firebase-publiceringen. Appen visar miniatyrer direkt från [Seriesams Guide](https://www.seriesam.com/guide/bamse.htm) där en bild finns (Seriesam anger att bilder får användas privat med källangivelse). För fler bilder länkar appen vidare till [Seriekatalogens galleri](https://www.seriekatalogen.se/magazine/bamse-varldens-starkaste-bjorn/covers) och, för årgångar från 2005, [Tidningsarkivet](https://www.tidningsarkivet.se/bamse/), som visar enskilda omslag när de finns. De externa omslagsbilderna laddas inte in eller kopieras till Firebase. Saknade miniatyrer visas med en enkel tidningssymbol utan text. Du kan också lägga till ett eget foto eller en bildlänk i registret.

## Lagring och inloggning
Samlingen synkas automatiskt till Cloud Firestore och finns kvar mellan webbläsare och enheter. `localStorage` behålls som lokal cache och befintliga poster förs över till Firestore första gången ett godkänt, verifierat konto loggar in. Kontona för Sofia och Ola kan båda läsa och ändra samlingen; andra adresser stoppas av Firestore-reglerna. E-post/lösenord och verifiering sköts av Firebase Authentication. Export/import finns kvar som valfri separat säkerhetskopia.

Bamseregistret använder samma Firestore-databas som vävstugan men sin egen samling, `bamseRecords`. Reglerna för vävstugans `looms` bevaras. Den aktiva databasens nuvarande fria kvot bör räcka för två användare med den här mängden data. Automatiska Firestore-säkerhetskopior är en separat betalfunktion; export är därför fortfarande användbar om man vill ha en extra kopia.

### Firebase-konfiguration och privata filer
Appen är en statisk HTML-fil utan byggsteg. Firebase Web-konfigurationen ligger därför i `index.html`. Värden som `apiKey`, `projectId` och `authDomain` är identifierare för webbappen och är synliga för besökare; de är inte lösenord. Säkerheten ska ligga i Firebase Authentication och Firestore-reglerna, aldrig i en hemlig nyckel i webbkoden.

Projektet behöver ingen `.env`-fil i nuläget. Hosting kör ingen byggprocess som läser miljövariabler, så en `.env` skulle inte automatiskt ändra konfigurationen i appen. `.gitignore` utesluter ändå `.env`-filer ifall privata lokala värden skulle behövas senare.

`firestore.rules` innehåller tillåtna e-postadresser och är därför undantagen från Git. Behåll en säker lokal kopia av filen. När reglerna ändras eller en ny dator ska användas behöver filen föras dit på ett säkert sätt innan regler kan publiceras med `firebase deploy --only firestore:rules --project vavstugen-kvarnhuset`. Lägg inte filen eller e-postadresserna i det publika GitHub-repot.

## Publicera med Firebase Hosting
Appen har en egen Firebase Hosting-sajt: `bamse-samlarregister.web.app`. Den ligger i Firebase-projektet `vavstugen-kvarnhuset`, men är separat från vävstugans sajt `weaving-studio.web.app`. `.firebaserc` mappar Hosting-målet till Bamse-sajten.

Logga in med Firebase CLI och kör kommandot från repots rot:

```bash
firebase login
firebase deploy --only hosting:bamse-samlarregister --project vavstugen-kvarnhuset
```

Appen är statisk och behöver inget byggsteg. `firebase.json` publicerar webbappen och utesluter Firestore-regler, konfigurationsfiler och platshållarillustrationerna. Hosting-deploy ändrar inte Firestore-reglerna; de publiceras separat med kommandot ovan.

## Säkerhetskopia
Välj **Exportera säkerhetskopia** om du vill spara en fristående JSON-fil. **Importera register** läser tillbaka en sådan fil.
