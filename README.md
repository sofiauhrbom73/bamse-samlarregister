# Bamse – mitt samlarregister

En mobilanpassad webbapp för att registrera och följa en samling av den svenska serietidningen **Bamse**. Registret omfattar årgångarna 1973–2026 och kan användas i webbläsaren på dator och mobil.

Appen finns på [bamse-samlarregister.web.app](https://bamse-samlarregister.web.app/).

## Funktioner

- Visa tidningarna årgång för årgång eller i en filtrerbar samlingslista.
- Markera nummer som **äger**, **saknar** eller **ej bedömt**.
- Registrera skick, beskrivning och egna uppgifter om utgivare, tryckformat och utgåvor eller varianter.
- Jämföra katalogens originalomslag med ett eget foto. Saknade bilder visas med appens Bamse-reservbild.
- Länka omslagsbilden mellan två nummer, till exempel för ett dubbelnummer som 4/5.
- Se statistik över samlingen och kompletta årgångar.
- Skriva ut listor och exportera eller importera en JSON-säkerhetskopia.

## Om årgångarna

Registret börjar 1973, då Bamse fick en egen serietidning. Tidigare publicering i *Allers* ingår inte.

Nummeruppgifterna för 1973–1998 är kontrollerade mot Seriesams Guide. Uppgifterna för 1999–2026 är preliminära och visas som sådana i appen. Antalet poster i en preliminär årgång ska därför inte tolkas som en slutgiltigt verifierad katalog.

## Omslagsbilder och kataloguppgifter

Originalomslag visas från Seriesams Guide där en bild finns tillgänglig. Listvyn visar originalomslaget bredvid den egna registrerade bilden. Om ett originalomslag saknas eller inte kan hämtas visas en reservbild och markeringen **Ej hittat**. Appen länkar även vidare till externa omslagsgallerier för kompletterande information.

Externa omslagsbilder hämtas direkt från respektive bildkälla och lagras inte i Firebase. Egna foton kan läggas till i registret. Kataloguppgifter som utgivare, tryckformat och kända utgåvor eller varianter visas där information finns; uppgifterna kan kompletteras eller ändras i appen.

> **Säkerhet:** Firebase-konfigurationen i `index.html` identifierar webbappen och är synlig för besökare. Den är inte ett lösenord. Skyddet för registerdata ska ligga i Firebase Authentication och Firestore Security Rules.

## Utveckling och publicering

Appen är en statisk webbapp byggd med HTML, CSS och JavaScript. Den har inget byggsteg. Öppna `index.html` lokalt för att granska gränssnittet; Firebase-funktionerna kräver att appen körs från en godkänd webbdomän.

Förutsättning: Firebase CLI är installerat och du är inloggad med ett konto som har åtkomst till Firebase-projektet.

```bash
firebase login
firebase deploy --only hosting:bamse-samlarregister --project vavstugen-kvarnhuset
```

Hosting publicerar appen på `bamse-samlarregister.web.app`. Hosting-deployen ändrar inte Firestore-reglerna. Distribuera regler separat endast när de har ändrats och kontrollera först att rätt lokal `firestore.rules` används:

```bash
firebase deploy --only firestore:rules --project vavstugen-kvarnhuset
```

## Säkerhetskopia

Välj **Exportera säkerhetskopia** i appen för att ladda ner en JSON-fil. Använd **Importera register** för att läsa in en tidigare exporterad fil. Förvara säkerhetskopian på en säker plats.
