# Så fungerar Togio

[Till presentationen](README.md)

Togio delar gränssnitt och navigation mellan mobil och webb. Servern hanterar identitet, hushållstillhörighet och gemensamt data. Vald profil och påminnelseinställningar hanteras på enheten.

## Från plan till historik

1. **Hushållet beskriver sitt hem.** Rum, husdjur och andra hushållsegenskaper styr urvalet av kort för till exempel städning, djurskötsel och trädgård.
2. **En vuxen planerar arbete.** Ansvarsområden består av sysslokort och kan fördelas för olika perioder och veckodagar. Servern kontrollerar att tilldelningar för samma uppgift och mål inte överlappar.
3. **En person registrerar en syssla.** Historiken sparar utförare, tid och poäng. Vid koppling till ett ansvar sparas även vem som hade ansvaret vid registreringstillfället.
4. **Hushållet följer upp.** Veckovyer visar utförda insatser och hjälp. Ett senare byte av ansvarig person ändrar inte vem som utförde eller ansvarade för en tidigare registrerad syssla.

## Identitet och delning

Ett konto hör till ett hushåll med rollstyrd åtkomst. Hushållets ägare kan bjuda in en vuxen eller ett barn via en mejladressbunden länk. Barnkonton får ändra sin egen profil och sina egna insatser. Servern kontrollerar roller och hushållstillhörighet även när en begäran kommer direkt till API:t.

Pilotregistreringen använder ett väntande tillstånd före aktivering. När användaren bekräftar sin mejladress samordnas kontoskapande och eventuell anslutning till hushållet i en MongoDB-transaktion.

## Hur data sparas

Profiler, planering och historik synkas via servern. Revisionskontroller används för att upptäcka samtidiga ändringar av hushållsdata. Ångring tar bort den aktuella insatsen och dess poäng. Med MongoDB kan samma hushåll delas mellan användare och enheter. Lokala serverflöden kan även använda JSON-lagring. Pilotregistreringen använder MongoDB.
