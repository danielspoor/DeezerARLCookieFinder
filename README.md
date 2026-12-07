# Deezer ARL Cookie Finder

Chrome-extensie voor Deezer Downloader. Zodra je in Chrome bij Deezer bent ingelogd, zet de extensie je ARL-cookie automatisch in Deezer Downloader.

Werkt in Chrome op Windows, macOS en Linux. Overal gaat het installeren hetzelfde.

## Installeren

1. Download `DeezerARLCookieFinder.zip` bij [Releases](https://github.com/danielspoor/DeezerARLCookieFinder/releases/latest).
2. Pak de zip uit. Je krijgt de map `DeezerARLCookieFinder`.
   - **Windows:** rechtsklik op de zip en kies Alles uitpakken.
   - **Mac:** dubbelklik de zip.
   - **Linux:** `unzip DeezerARLCookieFinder.zip`
3. Zet de map op een vaste plek, bijvoorbeeld in Documenten. Chrome laadt de extensie uit deze map, dus laat hem staan.
4. Ga in Chrome naar `chrome://extensions` en zet Ontwikkelaarsmodus aan (rechtsboven).
5. Klik Uitgepakte extensie laden en kies de map `DeezerARLCookieFinder`.

## Gebruik

Log in Chrome in op deezer.com en open Deezer Downloader. De extensie stuurt de ARL door als die nieuw is of als Deezer Downloader de opgeslagen ARL niet meer accepteert. Log je later opnieuw in bij Deezer, dan wordt de nieuwe ARL meteen doorgestuurd.

Klik op het icoon in Chrome voor de status. Met Nu bijwerken stuur je de ARL meteen door.

## Bijwerken

De extensie kijkt elke dag of er een nieuwe versie is. Is die er, dan staat in de popup een melding met de knop Download.

1. Download de nieuwe zip en pak hem uit.
2. Vervang de inhoud van je map `DeezerARLCookieFinder` door die van de nieuwe map.
3. Klik in `chrome://extensions` bij Deezer ARL Cookie Finder op het pijltje om te herladen.

## Overstappen van de installer (versie 1.0.5 of ouder)

1. Verwijder de extensie in `chrome://extensions`.
2. Installeer de nieuwe versie zoals hierboven.
3. Optioneel: ruim de oude installatie op door de map te verwijderen.
   - **Windows:** `%LOCALAPPDATA%\DeezerARLCookieFinder`
   - **Mac:** `~/Library/Application Support/DeezerARLCookieFinder`
   - **Linux:** `~/.local/share/DeezerARLCookieFinder`

## Verwijderen

Verwijder de extensie in `chrome://extensions` en gooi de map weg.
