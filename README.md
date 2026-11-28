# Spesidaler

Lagrer inntekter som kommer til underveis i sykefraværet, og som Spleis ikke har en vedtaksperiode for. Spleis henter inntektene herfra når den beregner utbetalingen.

I dag er det tilkomne inntekter som saksbehandleren registrerer i Speil, som lagres her.

## Apper

| App | Hva den gjør |
|---|---|
| `spesidaler-api` | Eier databasen. Har et HTTP-API for å lagre inntektsendringer og hente inntekter for et tidsrom. |
| `spesidaler-async` | Lytter på rapiden, sender inntektsendringer og behov videre til `spesidaler-api` og publiserer svarene på rapiden. |
| `opprydding-dev` | Sletter personer fra databasen i dev. |

## Hva appen gjør

- **Inntektsendringer:** Når Spesialist melder at en saksbehandler har lagt inn, endret eller fjernet inntekter, lagrer Spesidaler endringene. Deretter sender den meldingen videre på rapiden med datoen den første endringen gjelder fra, slik at Spleis vet hvor langt tilbake den må beregne på nytt.
- **Inntekter for beregning:** Når Spleis spør etter inntekter, svarer Spesidaler med inntektene som gjelder for personen. Behovet har et tidsrom, og appen svarer bare med inntekter i det tidsrommet.

## Integrasjoner

- **Mottar** inntektsendringer fra Spesialist og behovet `InntekterForBeregning` fra Spleis på rapiden.
- **Kaller** `spesidaler-api` fra `spesidaler-async`. Bare `spesidaler-async` har tilgang til API-et.
- **Sender** inntektsendringene videre til Spleis og svarer på behovet på rapiden.

## Database

Databasen heter spesidaler, men det er spesidaler-api som eier den. For å koble til databasen må du skrive

`nais postgres grant spesidaler-api`

og

`nais postgres proxy spesidaler-api`

## Henvendelser

Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

### For NAV-ansatte

Interne henvendelser kan sendes via Slack i kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).
