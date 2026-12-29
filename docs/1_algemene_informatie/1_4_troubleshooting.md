---
layout: doc
title: 1.4. Troubleshooting
author: "Pek"
date_created: "26-08-2025"
date_updated: "29-12-2026"
updated_by: "Pek"
---
# 1.4. Troubleshooting

Deze pagina helpt je bij het oplossen van veelvoorkomende problemen bij het opstarten van Arma 3 of het joinen van onze server.

!!! info "Controleer dit eerst"
    1. Vink in Stepoff bij **Addons → Addon Groups** de juiste modset aan. Laat extra mods uit.
    2. Kies bij **Repositories** voor **Check for Updates** en download eventuele updates.
    3. Start TeamSpeak 3 met de TRE-plugin.
    4. Start Arma 3 zonder extra opstartparameters zoals `--noLogs`.

??? example "Waar vind ik de modset en de update in Stepoff?"
    **1 · Modset kiezen** — Ontbreekt de groep? Ga naar **Addons → Modsets** en klik bij **Lowlands Tactical - Moderne** op **Apply**. Sluit het venster en vink de groep aan bij **Addon Groups**.

    ![De knop Apply rechts van Lowlands Tactical - Moderne](img/1_2_modset_installeren/img5.png)

    **2 · Update downloaden** — Verschijnt na de controle de oranje knop **Download Update**? Klik erop en wacht tot de download klaar is.

    ![Repositories met Download Update onder LT Moderne Repo](img/1_2_modset_installeren/img4.png)

    Bekijk de [volledige installatiehandleiding](1_2_modset_installeren.md) als je de repository nog moet toevoegen.

## Je wordt gekickt bij het joinen van de server

**Symptoom**
Je krijgt een foutmelding zoals:

```
You were kicked off the game.
Session lost / Wrong signature for file: @ace\addons\ace_medical.pbo
```

**Oorzaak**
- Je hebt een verkeerde versie van een mod (bijvoorbeeld via Steam Workshop)
- Je hebt een extra mod geladen die niet in onze modset zit

**Oplossing**
- Vink in Stepoff alleen de addongroep van onze modset aan. Haal het vinkje weg bij alle andere groepen
- Werk je modset bij in Stepoff: **Repositories > Check for Updates** en daarna **Download Update**
- Gebruik géén Steam Workshop voor onze mods. Stepoff toont je Workshop-mods wel in de lijst, maar laadt ze pas als je ze zelf in een groep zet

## Je mist een mod en krijgt een "Missing Module" fout

**Symptoom**

Bij het opstarten van een missie krijg je een melding als:

```
Missing addons detected:
nld_main
alive_main
```

**Oorzaak**
Je bent vergeten een verplichte mod in te laden.

**Oplossing**
- Start Arma 3 opnieuw via Stepoff, met de juiste addongroep aangevinkt
- Open de addongroep in Stepoff. Staat er iets in het rood met **Missing**? Download de update bij **Repositories**, of installeer de DLC in Steam
- Nog steeds een probleem? Klik bij **Repositories** op de drie puntjes en kies **Verify all files**. Stepoff controleert dan alle bestanden opnieuw
- Herstart indien nodig TeamSpeak + Arma 3

## TRE werkt niet of je hoort/spreekt niks

**Symptomen**
- Je hoort niemand op de radio
- Niemand hoort jou via 3D audio
- Klik je in TeamSpeak op een speler, dan staat er `TRE not installed` (die speler mist de plugin) of helemaal niets over TRE (de plugin staat bij jou uit)

**Oorzaken**
- De TRE-plugin is niet ingeschakeld in TeamSpeak
- TeamSpeak was open tijdens installatie van TRE
- De oude ACRE2 plugin staat nog aan. Spelers met ACRE2 en TRE horen elkaar niet
- Je bent niet in de juiste TeamSpeak-channel met Recruit-rechten
- Arma 3 of TeamSpeak is niet als Administrator gestart

**Oplossing**
- Sluit TeamSpeak en open het tabblad **External Apps** in Stepoff. Daar zie je direct of de **TRE**-plugin geïnstalleerd en up-to-date is (en of er nog een conflicterende ACRE2-plugin staat). Klik op **Install** of **Update** en start TeamSpeak daarna opnieuw
- Gebruik je **Linux**? TeamSpeak moet in dezelfde Proton-prefix draaien als Arma 3. Installeer en start TeamSpeak daarom via **External Apps** in Stepoff (niet als losse native Linux-applicatie)
- Start TeamSpeak en Arma 3 op Windows als Administrator als de koppeling nog steeds wegvalt
- Zorg dat je de rol "Recruit" hebt in de juiste TeamSpeak channel
- Controleer dat de plugin geactiveerd is: *Tools > Options > Addons > TRE*. Zet ACRE2 daar uit

## Geen duidelijke foutmelding, maar je wordt uit de game gegooid

**Oplossing**
1. Ga naar je `.RPT` log-bestand: `C:\Users[jouw naam]\AppData\Local\Arma 3`
2. Open het nieuwste `.RPT` bestand (gesorteerd op datum/tijd).
3. Scroll naar beneden en kijk of je regels ziet als:

```
Signature mismatch for file xyz.pbo
Cannot load mission...
```

> Gebruik deze foutmelding om te achterhalen welke mod corrupt, onjuist of incompleet is.

## Andere veelvoorkomende problemen

| Probleem                           | Oplossing                                                       |
|-----------------------------------|------------------------------------------------------------------|
| FPS drops / lag                   | Verlaag terrein/objectkwaliteit, schakel shadows/bloom uit       |
| Wapens verdwijnen in arsenal      | Zorg dat alle required mods geladen zijn (bijv. RHS/NLD Pack)    |
| TRE-radio’s zijn leeg            | Reset loadout via arsenal, of herpak radio via interactie        |
| Geen interactiemenu (ACE)         | Zet ACE interactie op `Windows`, Self interact op `Ctrl + Windows`|
| Je spawnt alleen of in het verkeerde team | Slot correct, en herstart missie indien nodig |
