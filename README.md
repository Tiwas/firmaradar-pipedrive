# Firmaradar for Pipedrive

Vis **Firmaradars berikede norske selskaps-intelligens** direkte på en **Organization**
i Pipedrive — risikoscore, FIV-status (foretak i vanskeligheter), AML/PEP-inngang,
selskapsdata og regnskapstall — fra ett organisasjonsnummer, uten å bygge norske
registerintegrasjoner selv.

Connectoren legger til et **JSON-panel** på Organization-detaljvisningen. Du styrer selv
hvilke felt panelet viser, og hvilket Pipedrive-felt organisasjonsnummeret leses fra.

> **BETA — et proof of concept fra vår side.** Firmaradar er en
> **API/MCP-first-plattform**, og kjernen vår er å produsere berikede norske
> selskapsdata. Denne connectoren viser at systemet vårt faktisk leverer dataene rett inn
> i Pipedrive — men den **faktiske implementeringen** (hvilke felt og arbeidsflyter som
> passer din virksomhet) er noe vi vil validere sammen med kunder.
>
> Derfor søker vi **pilotkunder**. Har du et reelt behov for å berike Pipedrive-dataene
> dine, jobber vi veldig gjerne tett med deg — og vi tar **gjerne imot innspill på hvilke
> felt du vil ha med** (vi viser i dag risiko, FIV, AML, selskapsdata og regnskap, men har
> også eierskap/UBO, roller, ansatte, kunngjøringer m.m.). [Åpne et
> issue](https://github.com/Tiwas/firmaradar-pipedrive/issues) eller kontakt oss via
> [firmaradar.no](https://firmaradar.no).
>
> Gratis å installere; krever et aktivt Firmaradar-API-abonnement (ingen API-nøkkel å lime
> inn — tilkoblingen autentiseres via OAuth).

---

## Slik setter du det opp

**1. Koble Firmaradar til Pipedrive.**
I Firmaradar: *Integrasjoner → Utvidelser → Pipedrive →* **«Koble til Pipedrive»**.
Godkjenn tilgangsforespørselen i Pipedrive. Dette installerer panelet og binder
Pipedrive-selskapet til Firmaradar-kontoen din (OAuth — ingen nøkkel utveksles).

**2. Lag et felt for organisasjonsnummer i Pipedrive.**
*Innstillinger → Datafelt → Organization →* **+ Egendefinert felt**, type **Tekst**, navn
f.eks. `Org.nr`.

> ⚠️ **Husk å gjøre feltet synlig:** kryss av for **«Organization add view»** (vises i
> opprett-/detaljvisningen) når du oppretter/redigerer feltet. Ellers dukker feltet ikke
> opp på organisasjonen, og du får ikke fylt inn org.nr.

**3. Pek connectoren på feltet.**
Tilbake i Firmaradar (*Integrasjoner → Utvidelser → Pipedrive*): lim inn **felt-nøkkelen**
til Org.nr-feltet (Pipedrive bruker 40-tegns nøkler — du finner den under datafelt-
innstillingene), og velg hvilke panelseksjoner som skal vises. Lagre.

**4. Fyll inn org.nr og åpne en organisasjon.**
Skriv det 9-sifrede organisasjonsnummeret i Org.nr-feltet på en Organization, og åpne den.
Firmaradar-panelet fylles med risikoscore, FIV-status, regnskapstall og selskapsdata —
pluss en **«Åpne dyp analyse i Firmaradar»**-knapp til full konsern-/eierskapsvisning.

Connectoren bruker ditt eksisterende Firmaradar-API-abonnement og dine aktive utvidelser —
felt du ikke har tilgang til vises aldri (aldri stille «lav risiko» eller falsk
AML-status). Uten et aktivt API-abonnement vises panelet, men feltene fylles ikke.

---

## Hva panelet viser i dag

**Risiko:** risikoscore (0–100), risikonivå, FIV-status. **KYC/AML:** inngang til full
AML-/PEP-rapport. **Selskap:** selskapsform, bransje (NACE), stiftelsesdato, MVA-status.
**Regnskap:** omsetning, driftsresultat, driftsmargin, soliditet, likviditetsgrad.

Mangler du et felt? Det er hele poenget med pilotfasen — si fra, så legger vi det til.

## Hva ligger i repoet

| Fil | Hva |
|-----|-----|
| `json-panel-schema.json` | JSON-panel-schemaet (lastes opp i Pipedrive Developer Hub) |
| `app-manifest.draft.json` | App-konfigurasjon (scopes, panel, OAuth-callback) — referanse |

## Lisens

Apache-2.0. Selve Firmaradar-tjenesten og -dataene leveres under egne vilkår — se
[firmaradar.no](https://firmaradar.no).
