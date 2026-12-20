# i-dag.html – mat- og treningsplan

All kommunikasjon på norsk. Korte, direkte svar. Ikke gjett: sjekk kode og filer før du konkluderer (f.eks. ikke avfei en feil som "cache" uten å ha søkt i koden).

> Sammendraget er laget fra notater fra august–september 2026. Ukeplaner, mål og status kan være utdatert – sjekk mot filene og spør Rob.

## Hva appen er
- `i-dag.html`: én-fils PWA med dagsvisning (dagens middag + treningsøkt), **Innkjøp** (handleliste + kantine-estimator) og **Plan** (løpshistorikk, prognoser, kurve for ukevolum).
- Ligger i roten av dette repoet, publisert på https://rob83dh.github.io/Oppskrifter/i-dag.html
- `verktoy/publiser.py` rører ikke `i-dag.html`. Endringer her må committes og pushes for seg.

## Flask-server
- **Kjører på Mac mini** fra `~/Apps/idag` (venv `~/Apps/venv`), port 5050, via launchd `~/Library/LaunchAgents/no.robhusholdning.idag.plist` (KeepAlive, passord satt i plisten). Databasen der er den levende; siste uke i den er uke 40 (28.09–04.10.2026).
- Adresse (bare i Tailscale-nettet, HTTPS via `tailscale serve`): https://robert-sin-mac-mini.tail4d253c.ts.net:8443. Restart: `launchctl kickstart -k gui/$(id -u)/no.robhusholdning.idag`.
- `~/Apps/idag` er git-repoet `rob83dh/idag-server` (**privat**). `idag.db`, `.secret_key`, `.strava.env`, logger og xlsx er utelatt i `.gitignore`. Commit og push endringer der.
- Backup: `backup_db.sh` kjøres kl. 03:15 hver natt (launchd `no.robhusholdning.idag-backup`) og legger `idag-ÅÅÅÅ-MM-DD.db` i iCloud Drive/`idag-backup`. Beholder 30 dager. Logg: `~/Apps/idag/backup.log`.
- Innlogging: vanlig skjema på `/login?neste=<sti>`; skriptet bruker header `X-Stille: 1` for stille auto-innlogging.
- `i-dag-server/` i repoet er en eldre kopi fra Mac Air. Endre i `~/Apps/idag`, ikke her.

## Ukeplaner i databasen (fra desember 2026)
- Appen viser uka som inneholder dagens dato, ellers den neste planlagte. Flere uker kan derfor legges inn på forhånd.
- Planer legges inn med skript i `~/Apps/idag/planer/` (se `treningsplan_2026-12-20.py`: periodeplan i `plan_uker` + detaljerte uker 52–6). Skriptene erstatter uker med samme startdato.
- Fra 20.12.2026 lages **bare treningsplan, ikke mat**, til Rob sier noe annet. Matdelen i dagsvisningen skjules når uka ikke har måltider.
- Periodeplanen startet på nytt i uke 52 fra faktisk nivå (25–35 km/uke). Asia-ferie 8.1–13.2.2027 (Tokyo, Taipei, Hong Kong, Bangkok, Koh Ngai, Kuala Lumpur, Singapore; reiseruta står i `~/asia2027/build.py`): 20–36 km/uke, byturer og hotellgym, uker 1–6 er lagt inn i detalj. **Winterrun er tatt ut** (Rob er på Koh Ngai). Fra uke 7: 46 → 64 km, topp 70 km i april, sjekkpunkt for 5:30-målet ved langtur 30 km i uke 13.
- Rob har aldri løpt over 54,7 km på en uke (2026). I uker over 60 km er styrke kuttet til én økt (bein).

## Strava-synk (`~/Apps/idag/strava.py`, desember 2026)
- Egen Strava-API-app «I dag» (klient-ID 310010). Nøklene ligger i `~/Apps/idag/.strava.env`, tokens i tabellen `strava_token`. Koble på nytt: `/strava/koble` (alle tre tilganger må stå på, ellers feiler aktivitetskallene med 401).
- Bakgrunnstråd henter nye økter hvert 20. min fra 2026-08-01 og regner tid i pulssoner fra pulsstrømmen, med sonene fra Strava-profilen (0–115, 115–143, 143–158, 158–172, 172+). Lagres i `strava_aktiviteter`.
- Endepunkter: `/api/strava/status`, `POST /api/strava/synk`, `/api/strava/aktiviteter?fra=&til=`, `/api/strava/uker` (km, antall, lengste tur og soner per ISO-uke).
- I appen: «Fra Strava»-kort per dag, pulssoner siste fire uker og løpt km mot plan i Plan-fanen, og «Løpt så langt» fra Strava.
- Til søndagsgjennomgangen: bruk disse endepunktene (eller Strava-connectoren) for avvik mot plan.
- Hele mappa står i `.gitignore` og skal **aldri** pushes: den har `.secret_key`, `idag.db` (SQLite med uker, oppskrifter og matvareregister), `Matvareregister.xlsx` og logger med IP-adresser. Repoet er offentlig.
- `app.py` + `schema.sql` + `requirements.txt`. Oppsett og migreringsrekkefølge står i `i-dag-server/README.md`. Start: `IDAG_PORT=5050 python3 app.py`. Sett `IDAG_PASSORD` før porten åpnes mot internett.
- Endepunkt for dashboardet: `/api/okter?fra=dato&til=dato`. Frontend: `static/i-dag.html`.
- Ukeskript: `sett_inn_uke.py`, `sett_inn_uke40.py`, `last_inn_uke7/8.py`, `uke39.json`. Siste uke i databasen er uke 40 (28.09–04.10.2026); nye uker må legges inn.
- **Stier må rettes** før bruk: `launchagents/no.robhusholdning.idag.plist` peker til `/Users/Robert/Desktop/Claude/ukesplan mat og trening`, `com.rob83dh.idag.plist` til `/Users/rob/idag-server`, og `last_inn_*`/`sett_inn_uke40.py` har `cd ~/Desktop/Claude/...`.
- `i-dag-server/oppskrifter.md` og `oppskrifter.html` er kopier fra september. Den gjeldende samlingen ligger i roten av repoet.
- Feilloggen viser at serveren var åpen mot internett og ble skannet av roboter (oktober). Ha innlogging på før den åpnes igjen. Ekstern adresse var http://robhusholdning.duckdns.org:5050. På Mac mini er Tailscale et alternativ.

## Makro-pipeline – i `i-dag-server/`
Filer: `varer.py`, `makro.py`, `matching_regler.py`, `skalering.py`, `matvaretabellen.py`, `test.py`, `kjor.py`. `rapport.py` mangler (finnes bare i Claude-prosjektet). Versjonene her er fra 7. september. En senere ombygging (82 tester) ligger eventuelt bare i prosjektet.
- Bygger på Matvaretabellen 2026. Fasittestene (40+ caser, sist 82 tester) må passere før en beregning regnes som gyldig.
- Kjente feil som er rettet, og som ikke må komme tilbake:
  - "løk" ble matchet inne i "hvitløksfedd" → sorter STK_G-nøklene med lengste først.
  - "paprikapulver" ble tolket som fersk paprika → egen regel med høyere prioritet.
  - mozzarella uten "-kule" ble ikke matchet.
- Panering (mel/panko under "Krydret mel"/"Til vending") regnes med 35 % utbytte.
- Tørre/revne ingredienser målt i volum regnes om med reell tetthet.
- Utbytte for kjøtt med bein: oksehale 45 %, ribbe 65 %, lammeskank 65 %, kyllingvinger 59 %.

## Krav til JS i i-dag.html (ellers krasjer appen uten feilmelding)
- Hver oppskrift i `U["oppskrifter"]` må ha variantene "1", "2" og "3".
- Hvert måltid må ha enten `oppskrift` eller `deler`.
- `IDAG` og `n` settes inne i `.then()` etter at `lastInnFraServer()` er ferdig, ikke før.

## Ukerytme (søndag)
Måle vekt og midje → gå gjennom avvik forrige uke mot Strava → lage neste uke: dagbok, middagsplan, treningsplan, makroer og ny `i-dag.html`. Ny `i-dag.html` er en fast del av dette, uten at Rob må be om det.

## Regler for middagsplan
- Sjekk alltid `Matvareregister.xlsx` først (beholdning, faste pakningsstørrelser, eksisterende planer), og foreslå deretter. Ikke regn ut og rett i etterkant.
- Minst 4 av 7 middager skal ha proteinet fra fryser/tørrvarelager. Trengs det et innkjøp, merk det heller enn å droppe retten.
- Alle middager skal ha en ekte oppskrift fra Robs egen samling, ikke fra eksterne sider.
- 1 porsjon kjøttdeig = **alltid 200 g**.
- Ensformige hverdagsmiddager er greit. Dobbeltbatch med kjøttdeig mandag, rester onsdag.
- Mangler det saus: skyr + sriracha, uten makroberegning.

## Ernæring
- Ca. 2500 kcal / 170 g protein per dag. Underskuddet tas fra fett, ikke karbohydrater.
- Skyr + proteinpulver kl. 15–16.
- Kantine-estimatoren bruker Robs egne enheter (tangklyper protein, skiver pålegg, antall + type varmrett).

## Trening
- Puls framfor fart: rolig tur 125–145 (5:50–6:10/km), langtur 135–155 (5:30–5:50/km), tempo 175–188 (5:00–5:15/km). Strides og bakker styres på innsats/puls.
- Alle langturer skal ha et km-mål.
- SATS-intervalltimen er fast og skal ikke endres. Ikke to intervalldager i uka.
- Mønster (høst 2026): man bein · tir intervall/rolig · ons dobbeltøkt løp + boksing · tor fri · fre styrke superset · lør styrke bryst/rygg · søn langtur. Jobbpendling med løping (9 km hver vei) gir mesteparten av volumet.
- Hovedmål: Ecotrail Oslo 50 km 29. mai 2027, under 5:30 (forrige gang 6:13). Også Holmenkollstafetten etappe 1 08.05.27. (Winterrun 30.01.27 utgår – Asia-ferie.)
- Strava: serveren synker selv (se over), og Strava-connectoren er tilgjengelig i Claude Code.

## Ønsket videre
- Skrive rett til GitHub (`rob83dh/Oppskrifter`), så den manuelle nedlastingen og opplastingen av `i-dag.html` hver uke forsvinner.
