---
layout: doc
title: 1.2. Modset Installeren
author: "Brainless_Ben"
date_created: "26-08-2025"
date_updated: "29-12-2026"
updated_by: "Pek"
---
# 1.2. Modset Installeren

Bij Lowlands Tactical speel je met onze eigen modset. Die download en start je met **Stepoff**, de vervanger van Arma3Sync. Op deze pagina lees je hoe je alles klaarzet voor je eerste sessie.

!!! info "Gebruik je nu nog Arma3Sync?"
    Installeer Stepoff en ga daarna direct naar [Overstappen van Arma3Sync](#overstappen-van-arma3sync). Je mods hoef je niet opnieuw te downloaden.

## Benodigdheden

Je hebt Arma 3 op Steam nodig, een werkende headset en toegang tot onze Discord. Op Windows installeer je ook [TeamSpeak 3 (64-bit)](https://www.teamspeak.com/en/downloads/?product=ts3#ts3client), want daar loopt de spraak via. Gebruik je Linux? Dan kan Stepoff TeamSpeak zelf installeren in de Proton-prefix van Arma 3 (zie [TeamSpeak & radio-plugins](#teamspeak-radio-plugins)).

Zorg daarnaast dat deze DLC's in Steam zijn geïnstalleerd: **APEX, Contact, Western Sahara, Global Mobilization** en **Expeditionary Forces**. S.O.G. Prairie Fire is optioneel, maar aanbevolen.

De modset is ongeveer 75 GB, dus plan wat tijd in en controleer of je genoeg schijfruimte hebt.

## Stepoff installeren

### Windows

Download `stepoff-windows-x86_64-setup.exe` van de [nieuwste release](https://github.com/Pekururu/Stepoff/releases/latest) en start het bestand. Je hebt versie **0.4.0** of nieuwer nodig, maar geen administratorrechten.

Windows kan een SmartScreen-melding tonen, omdat de installer niet is ondertekend. Kies dan **Meer informatie > Toch uitvoeren**.

Is er later een nieuwe versie van Stepoff, dan verschijnt onderin het venster een knop om met één klik bij te werken.

### Linux

Stepoff ondersteunt Arch / CachyOS, Ubuntu 22.04+, Debian 12+, Fedora en Flatpak Steam / Steam Deck. Zorg dat je Arma 3 eerst één keer via Steam (Proton) hebt opgestart tot het hoofdmenu en dat `protontricks` (native pakket of Flatpak) is geïnstalleerd.

Installeer of update Stepoff met één commando (geen `sudo` nodig):

```bash
curl -fsSL https://raw.githubusercontent.com/Pekururu/Stepoff/main/install.sh | bash
```

Liever handmatig? Download `stepoff-linux-x86_64.tar.gz` (uitpakken en `./install.sh` uitvoeren) of de portable `stepoff-linux-x86_64.AppImage` van de [nieuwste release](https://github.com/Pekururu/Stepoff/releases/latest).

### Eerste start

Bij de eerste start zoekt Stepoff zelf je Arma 3-map. Staat er in het welkomstscherm **Arma 3 found**, dan zit je goed. Zo niet, klik dan op **Pick the Arma 3 folder** en wijs de map aan waarin `arma3_x64.exe` staat.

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

!!! tip "Groepen en mods ordenen of opschonen"
    Je kunt addongroepen van volgorde wisselen door ze te slepen of via rechtermuisknop **Move up / Move down**. Met **Shift+klik** en **Ctrl+klik** selecteer je meerdere mods of groepen tegelijk (los van de actieve vinkjes) om ze in één keer te verwijderen met rechtermuisknop of **Delete**.

## TeamSpeak & radio-plugins

Op het tabblad **External Apps** regelt Stepoff je TeamSpeak 3-koppeling (op zowel Windows als Linux):

- **TRE-plugin installeren & controleren:** Stepoff herkent **TRE** (en ACRE2/TFAR) automatisch in je modset. Met één klik op **Install** of **Update** zet Stepoff de juiste plugin in TeamSpeak. Is de plugin verouderd, ontbreekt hij, of botst hij met een oude ACRE2-plugin, dan krijg je direct een melding. Sluit TeamSpeak wel eerst af voordat je een plugin installeert of bijwerkt.
- **TeamSpeak automatisch meestarten:** Vink **Start TeamSpeak with Arma** aan (onder **External Apps** of **Launcher Options**) zodat TeamSpeak vanzelf opstart wanneer je op **Start Game** klikt.
- **Linux (Proton-prefix):** Voor TRE moet TeamSpeak in dezelfde Proton-prefix draaien als Arma 3. Klik op het tabblad **External Apps** op **Install TeamSpeak** — Stepoff installeert TeamSpeak 3.6.2 dan stil in Arma's prefix, zonder Overwolf en inclusief de controller-crashfix voor Proton. Start TeamSpeak daarna altijd via **External Apps** (of via automatisch meestarten).
- **Stepoff-thema voor TeamSpeak (optioneel):** Onder **External Apps** of via de moersleutel rechtsboven (**Look and Feel**) kun je een bijpassend donker Stepoff-thema met iconen voor TeamSpeak 3 installeren. Het thema volgt automatisch het kleurenpalet dat je in Stepoff kiest.

![External Apps met TeamSpeak 3 en de TRE-plugin](img/1_2_modset_installeren/img9.png)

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

Gebruikte je nog ACRE2? Dat is vervangen door TRE. Controleer onder het tabblad **External Apps** in Stepoff of de **TRE**-plugin is geïnstalleerd, en zet in TeamSpeak via **Tools > Options > Addons** ACRE2 uit en TRE aan — anders hoor je de rest niet.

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
