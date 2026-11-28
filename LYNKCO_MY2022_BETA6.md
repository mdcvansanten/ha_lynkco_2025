# MY2022 beta.6: aanmeldlink terug op omleidingsscherm

**Nog niet geïnstalleerd op Home Assistant.** Deze afzonderlijke branch verandert jouw actieve beta.5 niet.

## Oorzaak
Na een vereiste heraanmelding kan Home Assistant het eerste (lege) inlogscherm overslaan of niet meer tonen, waarna alleen het invulveld voor de `msauth://`-URL verschijnt. Daar wordt momenteel niet de bijpassende Lynk-inloglink getoond.

## Reparatie
Beta.6 toont de actuele `auth_url` **ook op het scherm Plak omleidings-URL**, inclusief na een foutmelding. De URL blijft gekoppeld aan dezelfde PKCE-verifier die bij de tokenuitwisseling wordt gebruikt. Dit is uitsluitend een weergave- en aanmeldflowfix: API, auto-opdrachten, sensoren, helpers, dashboard en EV-automatisering zijn ongemoeid gelaten.

De oorzaak waardoor beta.5 überhaupt herauthenticatie vroeg is nog niet vastgesteld.

## Alleen controleren
```sh
cd /config
git clone --depth 1 --single-branch --branch lynkco-my2022-v0.6.3-beta6-login-link https://github.com/mdcvansanten/ha_lynkco_2025.git lynkco-beta6-prep
sh /config/lynkco-beta6-prep/install_beta6.sh --check
```

`--check` verandert niets aan de actuele integratie. Het controleert dat de actieve versie beta.5 is, de Python-syntax, offline regressietests en HA Core-configuratie.

## Alleen na geslaagde controle en bewuste keuze
```sh
sh /config/lynkco-beta6-prep/install_beta6.sh --apply
ha core restart
```

`--apply` maakt een nieuwe integratieback-up onder `/config/backups/lynkco-before-beta6-...`; automatische herstart is uitgeschakeld. Laat daarna de bestaande reauth-flow lopen. Klik geen upstream update uit Marketplace aan en verwijder de huidige integratie niet.

### Afvinkpunten
- [x] `--check` volledig afgerond zonder wijzigingen in HA; `ha core check` opnieuw bevestigd met `HA_CHECK_EXIT=0` (gebruikersuitvoer 28 november 2026).
- [x] Beta.6 syntax geslaagd; actieve basis beta.5 herkend (terminaluitvoer 24 november 2026).
- [x] Alle 13 offline regressietests geslaagd op Home Assistant (terminaluitvoer 24 november 2026).
- [x] `--apply` uitgevoerd: beta.6 geplaatst; 13/13 offline tests en Home Assistant-configuratiecheck vóór én na plaatsing geslaagd (gebruikersuitvoer 28 november 2026). Back-up: `/config/backups/lynkco-before-beta6-20261128-195112`. De herstart en praktijktests zijn nog open.
- [x] HA herstart na installatie beta.6 (gebruiker bevestigd 28 november 2026); aanmeldscherm nog niet gecontroleerd.
- [x] Beta.6 levert de bijpassende `auth_url` op stap `paste_redirect` in Home Assistant-configflow (`description_placeholders.auth_url` bevestigd door gebruiker, 28 november 2026).
- [ ] Controleren of de aanmeldlink ook zichtbaar is in de HA-gebruikersinterface (JSON bevat hem, weergave nog niet bevestigd).
- [x] Herautorisatie via de bijpassende link is gelukt (gebruiker bevestigd met 'yes! gelukt!!!'); **geen codes of tokens in de checklist vastgelegd**.
- [ ] Sensoren, laden en dashboard opnieuw gecontroleerd.
  - [x] Dashboard laadt en toont SOC 5,7%, bereik 5 km, laadstatus ready_to_charge, brandstof 51%, locatie Thuis, vergrendeld (screenshot 28-11-2026). Dit bevestigt niet zelfstandig de actualiteit van alle data of auto-commando's.
  - [ ] Gele tegel `Entiteit niet gevonden` bij Slim laden: bron-entiteit in dashboard/HA nader identificeren; nog niets aanpassen.
  - [ ] Exacte SOC entity_id controleren indien nodig; screenshot bevestigt wel dat SOC op dashboard beschikbaar is.

  - [x] `sensor.lynk_co_01_charging_status` beschikbaar: `ready_to_charge` (screenshot gebruiker 28-11-2026).
  - [x] `device_tracker.lynk_co_01_location` beschikbaar: `home` (screenshot gebruiker 28-11-2026).
  - [ ] `sensor.lynk_co_01_battery_level` opnieuw zoeken zonder overgenomen checkbox `[ ]` vóór de naam; derde screenshot toont nog geen resultaat.
  - [ ] Actualiteit van data, dashboard en voertuigbediening nog valideren.
- [ ] Oorzaak onverwachte herauth later via gefilterde logs onderzocht.

**Belangrijk:** Beta.6 lost alleen het ontbreken van de aanmeldlink op; het bewijs dat de originele token-refresh goed werkt in jouw account moet nog uit de praktijk komen.
