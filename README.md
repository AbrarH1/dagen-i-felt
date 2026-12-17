# Dagen i felt

## Om prosjektet

Dagen i felt er en interaktiv, mobiltilpasset prototype utviklet for bedrifter med ansatte som arbeider ute i felt. Formålet med løsningen er å effektivisere kommunikasjonen mellom feltarbeidere og kontoransatte, forenkle registreringen av arbeidsoppdrag og sikre bedre oversikt over arbeidsdagen.

Prototypen er utviklet som en del av et gruppeprosjekt ved Høyskolen Kristiania, med Scrum som utviklingsmetodikk.

## Forhåndsvisning

### Innlogging og testmodus

![Innlogging](screenshots/innlogging.png)

### Dagsoversikt for feltarbeidere

![Dagsoversikt](screenshots/dagsoversikt.png)

### Kontoroversikt

![Kontoroversikt](screenshots/kontoroversikt.png)

## Funksjonalitet

- Oversikt over dagens arbeidsoppdrag.
- Visning av oppdragsdetaljer og kontaktinformasjon.
- Registrering og oppdatering av oppdragsstatus.
- Registrering av nye kundehenvendelser.
- Kontoroversikt med status og oppfølgingsbehov.
- Rollebasert tilgang til informasjon.
- Separasjon av bedriftsdata.
- Informasjon om personvern og deling av opplysninger.
- Integrert testmodus for gjennomføring av brukertester.

## Teknologier

Prototypen er utviklet ved hjelp av følgende teknologier:

- **HTML5** – struktur og innhold.
- **CSS3** – design, layout og responsiv tilpasning.
- **JavaScript** – funksjonalitet, navigasjon, validering og håndtering av data.
- **Google Fonts (Inter)** – typografi.

Prototypen benytter ingen eksterne JavaScript-rammeverk.

## Installasjon og oppstart

1. Last ned eller klon prosjektet fra GitHub.
2. Åpne `index.html` i en nettleser, for eksempel Google Chrome.
3. Velg en av de tilgjengelige demobrukerne.
4. Utforsk prototypens funksjonalitet.

Det kreves ingen installasjon av ytterligere programvare, database eller lokal server.

## Brukerroller

Prototypen inneholder to fiktive bedrifter: Nordlys Bygg AS og Fjellbu Elektro AS.

| Bruker | Bedrift | Rolle |
|---|---|---|
| Emil Haugen | Nordlys Bygg AS | Feltarbeider |
| Line Bakke | Nordlys Bygg AS | Kontorleder |
| Sara Lie | Fjellbu Elektro AS | Feltarbeider |
| Ole Moen | Fjellbu Elektro AS | Daglig leder |

Feltarbeidere har tilgang til egne arbeidsoppdrag, mens kontoransatte har tilgang til en samlet oversikt over oppdrag og kundehenvendelser innenfor egen bedrift.

## Separasjon av bedriftsdata og personvern

Prototypen demonstrerer hvordan bedriftsdata kan separeres for å begrense tilgangen til kundeopplysninger og arbeidsoppdrag på tvers av bedrifter.

Ved forsøk på å åpne et oppdrag som tilhører en annen bedrift, vises en melding om begrenset tilgang.

Løsningen er utformet med fokus på dataminimering og personvern. Prototypen benytter ikke GPS-sporing, og registrering av telefonnummer ved kundehenvendelser krever bekreftelse på at kunden har samtykket til å bli kontaktet.

## Brukertesting

Prototypen inneholder en integrert testmodus med seks forhåndsdefinerte testoppgaver:

- **T1** – Finne dagens første arbeidsoppdrag.
- **T2** – Registrere et fullført arbeidsoppdrag og interesse for tilbud.
- **T3** – Registrere en ny kundehenvendelse.
- **T4** – Identifisere et oppdrag som trenger oppfølging.
- **T5** – Finne informasjon om personvern.
- **T6** – Teste separasjon av bedriftsdata.

Testmodusen registrerer tidsbruk, antall trykk og utfallet av hver testoppgave. Resultatene kan kopieres for videre dokumentasjon og analyse.

## Begrensninger

Dette prosjektet er en funksjonell frontend-prototype og ikke et produksjonsklart system.

- Alle kundeopplysninger og bedriftsdata er fiktive.
- Innlogging og tilgangskontroll er simulert i JavaScript.
- Det er ikke implementert en backend eller database.
- Endringer lagres midlertidig og forsvinner ved oppdatering av nettsiden.
- Telefonsamtaler, SMS og kartfunksjonalitet er simulert.
- Automatiske påminnelser og sletting av kundeopplysninger er ikke implementert.

## Prosjektgruppe

Utviklet som en del av et gruppeprosjekt ved Høyskolen Kristiania, høsten 2026.

- Jonas Holen
- Abrar Hussain
- Ferhat Mustafa
-Danial Tariq Asif
-Seyed Abbas Sajadi
- Isam Ahmed
- Abdul Hasib Rizwan
- Muhammad Asad Nawab Baig

## Prosjektstatus

Ferdigstilt prototype for demonstrasjon, brukertesting og evaluering av løsningens funksjonalitet og brukeropplevelse.
