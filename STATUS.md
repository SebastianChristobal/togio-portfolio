# Status och verifiering

[Till presentationen](README.md)

Verifiering i den lokala utvecklingsversionen den 1 december 2026.

| Område | Underlag | Kvarvarande kontroll |
|---|---|---|
| Server och behörigheter | `npm run test:auth` passerade med 15 tester. De omfattar bland annat konton, inbjudningar, hushållsgränser, ansvar, tillbakablick och Vercel-adaptern. | Den publicerade miljön behöver verifieras separat. |
| Sysslor och planering | `node scripts/test-household.cjs` passerade. Testsviten omfattar återkomst, registrering, ångring, dubblettskydd och återhämtning vid skrivfel. | Fullständig manuell genomgång på telefon återstår för denna verifiering. |
| Periodöversikt | `node scripts/test-period-summary.cjs` passerade. Testsviten omfattar datumgränser, årsskifte, summering per person och tidigare medlemmar. | Periodvyerna behöver verifieras manuellt i gränssnittet. |
| Pilotregistrering | Projektets dokumentation beskriver genomförda integrationstester mot en tillfällig MongoDB-databas. | Leverans till riktiga mejladresser och hela registreringsflödet i drift återstår att verifiera. |
| Android | Projektet har en EAS-profil för en internt distribuerad APK. | Installation och notisleverans på fysisk telefon verifierades inte i denna genomgång. |

## Planerad utveckling

Gemensamma veckomål, egna sysslokort och lösenordsåterställning hör till den fortsatta utvecklingen. Den här portföljen visar projektets funktioner och de kontroller som ligger till grund för statusen.
