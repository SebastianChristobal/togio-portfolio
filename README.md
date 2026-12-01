# Togio

<img src="bilder/togio-logo.jpg" alt="Togios logotyp" width="825">

**Ett hem. Ett team.**

**Sebastian Pavez · Fullstackutveckling · Produktutveckling · Interaktionsdesign**

Togio är en familjeapp från Ionii som hjälper familjer och par att fördela hushållsarbete och se vem som bidrar i vardagen. Hushållet kan planera ansvar, registrera utförda sysslor och följa upp både egna insatser och hjälp från andra.

[Arkitektur](ARKITEKTUR.md) · [Teknik och designval](TEKNIK.md) · [Status och verifiering](STATUS.md)

## Produktcase

Jag utvecklar Togio från produktidé och användarflöden till mobil- och webbgränssnitt, backend och datamodell. En central fråga i arbetet är hur appen kan visa både vem som håller ihop ett återkommande ansvar och vem som faktiskt gör arbetet.

Ta tvätten som exempel. En person kan ansvara för tvätten under veckan. Om någon annan hänger tvätten får den personen insatsen och poängen. Historiken visar samtidigt att bidraget var hjälp inom någon annans ansvar. Familjen kan alltså följa upp planeringen och se hjälpen även efter att ansvaret har bytt person.

<img src="bilder/togio-familj.jpg" alt="Togios familjeillustration med vuxna, barn och husdjur" width="650">

*Familjeillustration från Togios välkomstvy.*

## Så ser Togio ut

| Välkomstvy | Inloggning | Min profil |
|---|---|---|
| <img src="bilder/valkomstvy.png" alt="Togios välkomstvy med val för att skapa konto eller logga in" width="230"> | <img src="bilder/inloggning.png" alt="Togios inloggningsvy med fält för mejladress och lösenord" width="230"> | <img src="bilder/profil-maskerad.png" alt="Togios profilvy med namn, avatarval och ingång till hushållsguiden" width="230"> |

Profilvyn bygger på en skärmbild från den lokala testversionen. Kontaktuppgifterna har maskerats i den bearbetade bilden.

### Hushållets vardag

<img src="bilder/hushallet.png" alt="Hushållets startsida med registrering av sysslor och veckans elva insatser" width="650">

*Startsidan samlar registrering av sysslor och en genväg till veckans översikt.*

| Hushållets ansvar | Dagens insatser |
|---|---|
| <img src="bilder/mitt-ansvar.png" alt="Ansvarsområden med ansvarig person och registrerad hjälp från andra" width="320"> | <img src="bilder/dagens-insatser.png" alt="Dagens summering med antal insatser, deltagare och nyligen utförda sysslor" width="320"> |
| Ansvarsvyn visar vem som ansvarar för varje område och vilka insatser andra har hjälpt till med. | Dagsvyn visar hur många som bidragit och vilka sysslor som registrerats. |

## Från hushåll till veckouppföljning

- **Skapa hushållet.** Lägg till profiler, bostadens rum och husdjur. Uppgifterna styr vilka färdiga sysslokort som visas.
- **Fördela ansvar.** Välj ansvariga personer, sysslor och perioder. Enskilda återkommande uppgifter kan också planeras.
- **Registrera en insats.** Tryck på ett kort för att registrera sysslan. En felregistrering kan ångras från dagens historik.
- **Följ veckan.** Veckoöversikten visar utförda insatser och planerat arbete. Veckans tillbakablick lyfter också hjälp inom hushållet, och periodöversikten visar utveckling över månad och år.

### Veckans tillbakablick

Familjen kan gå igenom veckan i fyra steg. Poängen i fördelningen bygger på registrerade sysslor och uppskattar deras belastning.

| Tillsammans | Fördelningen |
|---|---|
| <img src="bilder/veckan-tillsammans.png" alt="Veckans gemensamma insatser, poäng, deltagare och hjälptillfällen" width="360"> | <img src="bilder/veckan-fordelning.png" alt="Vuxnas andelar av de registrerade poängen samt insatser och hjälptillfällen per person" width="360"> |

| Extra applåd | Medaljer |
|---|---|
| <img src="bilder/veckan-extra-applad.png" alt="Preliminär poängplacering bland vuxna under en pågående vecka" width="360"> | <img src="bilder/veckan-medaljer.png" alt="Medaljsamling med utmärkelser för registrerade insatser och hjälp inom andras ansvar" width="360"> |

Placeringarna i exemplet är preliminära eftersom veckan fortfarande pågår. Medaljsamlingen visar även milstolpar som kan tjänas in över flera veckor.

## Teknisk plattform

| Del | Teknik och ansvar |
|---|---|
| Mobil och webb | React Native, Expo och TypeScript |
| Navigation | Expo Router med gemensamma flöden för mobil och webb |
| Server | Node.js och TypeScript med lokal server samt Vercel-adapter |
| Lagring | MongoDB för delat hushållsdata samt JSON-lagring för lokala flöden |
| Identitet | Konton, sessionskakor, hushållsroller och mejladressbundna inbjudningar |
| Mobiltest | Expo Application Services-konfiguration för intern Androiddistribution |

## Status

Togio är under utveckling. Den 1 december 2026 passerade 15 automatiserade servertester samt de lokala testsviterna för hushållslogik och periodsummering. [Statusöversikten](STATUS.md) beskriver vad som verifierades i den körningen och vilka kontroller som återstår.

## Om detta repo

Det här är ett presentationsrepo för Togio med produktberättelse, teknisk dokumentation och appens varumärkesmaterial.

[Min GitHub-profil](https://github.com/SebastianChristobal) · [Publiceringsavgränsning](PUBLICERING.md) · [Rättigheter](RATTIGHETER.md)
