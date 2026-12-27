---
layout: doc
title: 1.2. Modset Installeren
author: "Brainless_Ben"
date_created: "26-08-2025"
date_updated: "27-12-2026"
updated_by: "Pek"
---
# 1.2. Modset Installeren

Bij Lowlands Tactical speel je met onze eigen modset. Die download en start je met **Stepoff**, de vervanger van Arma3Sync. Op deze pagina lees je hoe je alles klaarzet voor je eerste sessie.

!!! info "Gebruik je nu nog Arma3Sync?"
    Installeer Stepoff en ga daarna direct naar [Overstappen van Arma3Sync](#overstappen-van-arma3sync). Je mods hoef je niet opnieuw te downloaden.

## Benodigdheden

Je hebt Arma 3 op Steam nodig, een werkende headset en toegang tot onze Discord. Installeer ook [TeamSpeak (64-bit)](https://www.teamspeak.com/en/downloads/?product=ts3#ts3client), want daar loopt de spraak via.

Zorg daarnaast dat deze DLC's in Steam zijn geïnstalleerd: **APEX, Contact, Western Sahara, Global Mobilization** en **Expeditionary Forces**. S.O.G. Prairie Fire is optioneel, maar aanbevolen.

De modset is ongeveer 75 GB, dus plan wat tijd in en controleer of je genoeg schijfruimte hebt.

## Stepoff installeren

Download `stepoff-windows-x86_64-setup.exe` van de [nieuwste release](https://github.com/Pekururu/Stepoff/releases/latest) en start het bestand. Je hebt versie **0.2.4** of nieuwer nodig, maar geen administratorrechten.

Windows kan een SmartScreen-melding tonen, omdat de installer niet is ondertekend. Kies dan **Meer informatie > Toch uitvoeren**.

Bij de eerste start zoekt Stepoff zelf je Arma 3-map. Staat er in het welkomstscherm **Arma 3 found**, dan zit je goed. Zo niet, klik dan op **Pick the Arma 3 folder** en wijs de map aan waarin `arma3_x64.exe` staat.

Is er later een nieuwe versie van Stepoff, dan verschijnt onderin het venster een knop om bij te werken.

## Modset downloaden via Repository

Klik in het welkomstscherm op **Add a repository**. Heb je dat scherm al gesloten, dan vind je dezelfde knop als **Add Repo** op het tabblad **Repositories**. Plak deze URL bij *Autoconfig URL*:

```text
https://arma3sync.lowtac.nl/a3s-Repos/Moderne/autoconfig
```

Bij *Download folder* kies je waar de mods komen te staan. Standaard is dat je Arma 3-map. We raden een aparte map aan op een schijf met genoeg ruimte, bijvoorbeeld `D:\Arma3Mods`. Klik op **Browse** om die te kiezen en daarna op **Add**. Stepoff doorzoekt deze map voortaan vanzelf.

Wil je later een andere map? Zie [Mappen beheren](#mappen-beheren).

![Repository toevoegen](img/1_2_modset_installeren/img3.png)

Ga nu naar **Repositories** en klik op **Check for Updates**. Stepoff kijkt wat je nog mist en toont daarna de knop **Download Update**. Klik daarop om de download te starten.

![Repository met een beschikbare download](img/1_2_modset_installeren/img4.png)

> ☕ Tijd voor koffie! Je kunt de download tussendoor pauzeren met **Pause**.

## Addongroep toevoegen

Een addongroep bepaalt welke mods Arma laadt. Klik op het tabblad **Addons** op **Modsets** en kies **Apply** bij **Lowlands Tactical - Moderne**. Sluit het venster en vink de nieuwe groep aan onder **Addon Groups**.

![Modset toepassen](img/1_2_modset_installeren/img5.png)

Links zie je misschien ook mods uit de Steam Workshop staan. Die gebruiken wij **niet**: alleen onze eigen modset werkt op onze server. Laat ze dus uit je groep.

## Server toevoegen (optioneel)

Voeg onze server toe om direct vanuit Stepoff te joinen. Klik op het tabblad **Online** op **Add Server**, neem deze gegevens over en klik op **Save**.

| Veld     | Waarde                         |
|----------|--------------------------------|
| Name     | Lowlands Tactical              |
| Address  | arma3.lowtac.nl                |
| Port     | 2302                           |
| Password | Staat in de Helpdesk op Discord |

![Server toevoegen](img/1_2_modset_installeren/img8.png)

## Opstartopties

Vink op het tabblad **Launcher Options** deze vier opties aan: **No Splash Screen**, **Skip Intro**, **Default World Empty** en **No Pause**.

De eerste drie slaan de opstartschermen, de intro en de wereld achter het hoofdmenu over, zodat het spel sneller opstart. Met **No Pause** blijft het spel doorlopen als je Alt+Tab gebruikt. Die laatste werkt alleen in singleplayer; op onze server heeft hij geen effect.

![Launcher Options met de vier aanbevolen opties aangevinkt](img/1_2_modset_installeren/img7.png)

De rest is eigen voorkeur. Zo kies je zelf hoe Arma op je scherm staat: **Fullscreen**, **Borderless Window** (handig met meerdere schermen) of **Windowed Mode**. Vink je niets aan, dan blijft de instelling uit het spel gelden.

## Klaar om te spelen

Controleer of de juiste addongroep is aangevinkt, kies onderin bij **Join Server** onze server en klik op **Start Game**.

Kijk voor elke sessie even bij **Repositories** of er een update is. Stepoff doet dit zelf bij het opstarten als je **Auto-check repos on startup** aanzet in **Launcher Options**.

Start Arma met een hoofdmenu in DLC-stijl? Kies dan in het spel onder **Options** voor **Standaard Main Menu** en **Standaard Multiplayer Menu**.

## Overstappen van Arma3Sync

Stepoff neemt je repositories, servers, addongroepen, profielen en opstartopties over uit Arma3Sync. Het gebruikt de mods die al op je schijf staan. Aan Arma3Sync zelf verandert niets.

De overstap bestaat uit drie delen: importeren, je mods controleren en de modset vernieuwen. Sla dat laatste niet over.

### Importeren

Sluit Arma3Sync, zodat je laatste wijzigingen zijn opgeslagen. Start daarna Stepoff en klik op **Import** bij *Coming from Arma3Sync?* Heb je het welkomstscherm al gesloten, klik dan rechtsboven op de moersleutel en kies **Import from Arma3Sync**.

![Welkomstscherm met de knop Import](img/1_2_modset_installeren/img1.png)

Stepoff laat zien wat het heeft gevonden. Klopt dat, klik dan nogmaals op **Import**. Wordt Arma3Sync niet gevonden, wijs dan met **Pick a Folder** de map aan waarin het staat.

![Overzicht van wat er wordt geïmporteerd, met voorbeeldnamen](img/1_2_modset_installeren/img2.png)

Na afloop zie je wat er is toegevoegd. Kon iets niet mee, dan staat de reden erbij.

### Je mods controleren

Ga naar **Repositories** en klik bij **LT Moderne Repo** op **Check for Updates**. Stepoff vergelijkt je bestanden met de repository, wat de eerste keer even duurt. Verschijnt daarna **Download Update**, klik er dan op. Alleen wat ontbreekt of veranderd is, wordt gedownload.

!!! warning "Wil Stepoff de hele modset (± 75 GB) downloaden?"
    Klik dan nog **niet** op **Download Update**, want Stepoff kijkt waarschijnlijk in de verkeerde map. Klik op de drie puntjes bij de repository, kies **Change download folder** en wijs de map aan waarin je `@LT_...`-mods al staan. Klik daarna opnieuw op **Check for Updates**.

Een update verwijdert ook bestanden die niet meer in de repository staan. Bewaar dus geen eigen bestanden in de `@LT_...`-mappen.

### De modset vernieuwen (verplicht)

De import neemt de groep **Lowlands Tactical - Moderne** over zoals die in Arma3Sync stond. Dat is de **oude** modset, waarmee je de verkeerde mods laadt. Vervang hem daarom door de nieuwe:

1. Klik op het tabblad **Addons** met de rechtermuisknop op de oude groep, kies **Delete** en bevestig met **Remove**. Je mods blijven gewoon op je schijf staan.
2. Klik op **Modsets** en kies **Apply** bij **Lowlands Tactical - Moderne**.
3. Sluit het venster en vink de nieuwe groep aan.

Doe hetzelfde voor andere modsets die je hebt geïmporteerd, zoals die voor thema-operaties.

Gebruikte je nog ACRE2? Dat is vervangen door TRE. Zet ACRE2 in TeamSpeak uit en TRE aan via **Tools > Options > Addons**, anders hoor je de rest niet.

Daarna ben je [klaar om te spelen](#klaar-om-te-spelen) en heb je Arma3Sync niet meer nodig.

## Mappen beheren

### Downloadmap verplaatsen

Verplaats eerst zelf de `@`-mappen van de modset naar de nieuwe plek; Stepoff doet dat niet voor je. Klik daarna op het tabblad **Repositories** op de drie puntjes bij de repository, kies **Change download folder** en wijs de nieuwe map aan. Je addongroepen gaan automatisch mee.

Stepoff controleert de nieuwe map meteen. Het herkent de verplaatste mods en downloadt alleen wat ontbreekt. Wil het alles opnieuw downloaden, dan klopt de gekozen map niet.

### Andere mappen toevoegen

Heb je mods buiten onze repositories, bijvoorbeeld om zelf te testen? Klik op het tabblad **Addon Options** op **Add** en kies de map waarin je `@`-mappen staan. Stepoff doorzoekt ook de submappen en toont de mods op het tabblad **Addons**.

Selecteer een map in de lijst om hem uit te zetten met **Scan the selected folder**, of haal hem weg met de prullenbak. Je bestanden blijven dan gewoon staan. Mappen van een repository staan er vanzelf bij en kun je hier niet weghalen.

## Launcherprofielen

Speel je afwisselend met verschillende modsets, dan bespaart een profiel je het steeds omzetten van vinkjes. Elk profiel onthoudt zijn eigen addongroepen, server, spelersprofiel en opstartopties. Zo kun je er een maken voor gewone sessies en een voor thema-operaties.

Klik onderin op **Launcher Profile**, kies **Manage profiles…** en klik op **New Profile**. Een nieuw profiel begint als kopie van je huidige instellingen. Daarna wissel je via dezelfde lijst.

## DLC's toevoegen

Global Mobilization, Western Sahara en Expeditionary Forces zitten al in onze modset. Je hoeft dus alleen iets te doen als je een andere DLC wilt laden, bijvoorbeeld voor een thema-operatie.

In Arma3Sync moest je een DLC eerst met de knop linksonder aan de lijst toevoegen. In Stepoff staan ze er altijd, in de map **DLC** bovenaan. Maak met **New Group** een eigen groep, sleep de DLC erheen en vink de groep aan. Is een DLC grijs, installeer hem dan eerst in Steam en klik op **Refresh**.

![Een DLC naar een groep slepen](img/1_2_modset_installeren/img6.png)

Zet extra DLC's niet in de groep van onze modset. Die groep wordt overschreven zodra je de modset opnieuw ophaalt.

## Thema-repositories

Voor thema-operaties gebruiken we soms een andere modset. De autoconfig-URL's daarvan staan op Discord, in de Helpdesk onder *Repo's*. Voeg ze toe zoals bij [Modset downloaden via Repository](#modset-downloaden-via-repository) en vink alleen de groepen aan die je voor de sessie nodig hebt.

## Problemen oplossen

**Een mod of DLC staat op Missing.** Een mod haal je binnen via **Repositories > Check for Updates**. Een DLC installeer je in Steam, waarna je in Stepoff op **Refresh** klikt. Zonder de verplichte DLC's start het spel niet met onze modset.

**Je ziet *The file list is out of date*.** De repository moet dan opnieuw worden opgebouwd. Meld het in de Helpdesk; zelf kun je hier niets aan doen.

**Arma 3 wordt niet gevonden.** Wijs de map aan met **Browse** op het tabblad **Launcher Options**.

Staat je probleem er niet bij, kijk dan bij [Troubleshooting](1_4_troubleshooting.md) of vraag het in de Helpdesk op Discord.
