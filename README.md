# MatSmart – första fungerande versionen

En statisk webbapp byggd med HTML, CSS och vanilla JavaScript. Ingen server, inloggning eller betald tjänst krävs.

## Starta lokalt
Öppna `index.html` i en modern webbläsare. För bästa PWA-/mobiltest kan du starta en lokal statisk server, exempelvis:
`python -m http.server 8000`
Öppna sedan `http://localhost:8000`.

## Funktioner
- Välj butikskedjor och ange en specifik butik.
- Filtrera recept med flera samtidiga filter.
- Visa recept, ingredienser och steg-för-steg.
- Skapa och byt ut sju middagar.
- Ange budget och se uppskattad kostnad.
- Skapa inköpslista, bocka av och lägga till/ta bort varor.
- Importera verifierade erbjudanden från JSON.
- Spara lokalt i webbläsaren och exportera data.

## Viktigt om erbjudanden
Appen innehåller **inga förifyllda live-erbjudanden**. Erbjudandevyn är tom tills användaren importerar en JSON-fil. Det är avsiktligt: vi hittar inte på kampanjpriser och påstår inte att data är live.

Format:
```json
{
  "offers": [
    {
      "name": "Produktnamn",
      "store": "Willys",
      "regularPrice": 30,
      "offerPrice": 20,
      "discount": 33,
      "validUntil": "2026-12-20",
      "storeName": "Willys butik",
      "emoji": "🥦",
      "sourceUrl": "https://butikens-officiella-sida.se"
    }
  ]
}
```
`store` måste vara ett av: ICA, Willys, Lidl, Coop, Hemköp, City Gross.
Obligatoriska fält: `name`, `store`, `offerPrice`. Ange ordinarie pris och giltighetsdatum när de finns.
Importera bara data som du har rätt att använda. Undvik att kringgå inloggningar, spärrar eller tekniska skydd.

## Data och prisberäkningar
Recepten är en liten lokal grundkatalog. Kostnad per portion är **ungefärliga planeringsvärden**, inte livepriser eller beräknade kvitton. Näringsvärden är ungefärliga. Appen använder dem för receptfilter och budgetplanering, inte medicinsk rådgivning. Inköpslistan samlar ingredienser men mängderna är grundade på en portion per recept.

## Aktuella datakällor – status
- Primat beskriver ett API med dagsaktuella butiksspecifika priser och erbjudanden för ICA, Coop, Willys, Hemköp, Lidl och City Gross. API:t kräver en nyckel som hämtas via registrering. Kontrollera aktuella användarvillkor, gratisnivå, kommersiell användning, attribution, rate limits och rätt att återpublicera produktbilder/priser innan integration. Den här versionen skickar inte data till Primat och lagrar ingen API-nyckel.
- Butikernas egna erbjudandesidor är länkade i appen. En länkad sida innebär inte att MatSmart har hämtat eller verifierat kampanjdata.
- Att en källa är publik betyder inte automatiskt att automatiserad insamling eller återpublicering är tillåten.

## Publicera gratis
1. Skapa ett GitHub-konto om du inte redan har ett.
2. Skapa ett publikt repository, t.ex. `matsmart`.
3. Ladda upp filerna i den här mappen.
4. Gå till repository Settings → Pages.
5. Under Build and deployment välj `Deploy from a branch`, branch `main`, folder `/ (root)`, spara.
6. GitHub Pages ger en kostnadsfri adress under `https://dittnamn.github.io/matsmart/` för publika repositories enligt GitHubs aktuella villkor.

Du kan även publicera på Cloudflare Pages eller Netlify med deras kostnadsfria nivåer, men kontrollera aktuella gränser och villkor.

## Live-erbjudanden med Primat (valfritt, gratisnivå)
Appen har en direkt anslutning till Primat API v3:
1. Skapa/aktivera konto och skapa en **publishable key** som börjar `primat_pk_` hos https://primat.nu/api.
2. Tillåt den exakta webbplatsorigin som appen körs på i Primats nyckelinställningar.
3. I MatSmart → Inställningar → Live-data: klistra in nyckeln och ange ort eller postnummer.
4. Välj önskade butikskedjor och tryck Hämta nu under Erbjudanden.

Primats publicerade gratisnivå anger 60 anrop/minut och 2 000 rader/dag. Publishable-nycklar är avsedda för klientappar, men är synliga för besökare och kan förbruka din kvot. Appen använder bara läsning och visar attributionen ”Prisdata från primat.nu”. API:t kan ge kampanjrader utan produktbild på gratisnivån; därför används en neutral symbol i stället för en låtsad bild. Butiksvalen matchas mot närliggande butiker som API:ets platsresolver returnerar. Exakt butikssökning och täckning kan variera.

Primats API-villkor anger att data inte får återdistribueras som dataset eller speglas som pris-API. MatSmart använder därför datan i själva användarupplevelsen, inte som nedladdningsbar rådatatjänst. Läs alltid de aktuella villkoren innan publik/kommersiell lansering. En privat `primat_live_`-nyckel ska aldrig placeras i webbläsaren.
