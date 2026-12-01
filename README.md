# Togio

<img src="bilder/togio-logo.jpg" alt="Togios logotyp" width="425">

**Ett hem. Ett team.**

**Sebastian Pavez · Fullstackutveckling · Produktutveckling · Interaktionsdesign**

Togio är en familjeapp från Ionii som hjälper familjer och par att fördela hushållsarbete och se vem som bidrar i vardagen. Hushållet kan planera ansvar, registrera utförda sysslor och följa upp både egna insatser och hjälp från andra.

[Arkitektur](ARKITEKTUR.md) · [Teknik och designval](TEKNIK.md) · [Status och verifiering](STATUS.md)

## Produktcase

Jag utvecklar Togio från produktidé och användarflöden till mobil- och webbgränssnitt, backend och datamodell. En central fråga i arbetet är hur appen kan visa både vem som håller ihop ett återkommande ansvar och vem som faktiskt gör arbetet.

Ta tvätten som exempel. En person kan ansvara för tvätten under veckan. Om någon annan hänger tvätten får den personen insatsen och poängen. Historiken visar samtidigt att bidraget var hjälp inom någon annans ansvar. Familjen kan alltså följa upp planeringen och se hjälpen även efter att ansvaret har bytt person.

<img src="bilder/togio-familj.jpg" alt="Togios familjeillustration med vuxna, barn och husdjur" width="650">

*Familjeillustration från Togios välkomstvy.*

## Från hushåll till veckouppföljning

- **Skapa hushållet.** Lägg till profiler, bostadens rum och husdjur. Uppgifterna styr vilka färdiga sysslokort som visas.
- **Fördela ansvar.** Välj ansvariga personer, sysslor och perioder. Enskilda återkommande uppgifter kan också planeras.
- **Registrera en insats.** Tryck på ett kort för att registrera sysslan. En felregistrering kan ångras från dagens historik.
- **Följ veckan.** Veckoöversikten visar utförda insatser och planerat arbete. Veckans tillbakablick lyfter också hjälp inom hushållet, och periodöversikten visar utveckling över månad och år.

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
