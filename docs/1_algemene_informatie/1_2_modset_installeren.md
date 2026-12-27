---
layout: doc
title: 1.2. Modset Installeren
author: "Brainless_Ben"
date_created: "26-08-2025"
date_updated: "27-12-2026"
updated_by: "Pek"
---
# 1.2. Modset Installeren

Welkom bij de installatiehandleiding voor de Lowlands Tactical modset. Volg de onderstaande stappen zorgvuldig om je voor te bereiden op onze Arma 3-sessies.

We gebruiken hiervoor **Stepoff**. Dit programma downloadt onze modset en start Arma 3 met de juiste mods. Het vervangt Arma3Sync.

!!! info "Gebruik je nu nog Arma3Sync?"
    Installeer Stepoff en ga daarna direct naar [Overstappen van Arma3Sync](#overstappen-van-arma3sync). Je hoeft de mods niet opnieuw te downloaden, maar moet na het importeren wel [de modset vernieuwen](#de-modset-vernieuwen-verplicht).

## Benodigdheden

!!! warning "Voordat je begint, zorg ervoor dat je het volgende hebt:"
    - Een legale en werkende versie van Arma 3 op Steam.
    - De volgende DLC's: APEX, Contact, Western Sahara, Global Mobilization, Expeditionary Forces, *Optioneel maar aanbevolen:* S.O.G. Prairie Fire
    - Een werkende headset.
    - Een Discord-account en toegang tot onze server.

## Voorbereiding

Voor je begint:

- Plan tijd in, de modset is ± 75 GB.
- Installeer je DLC's in Steam.
- Installeer [TeamSpeak (64-bit)](https://www.teamspeak.com/en/downloads/?product=ts3#ts3client).

!!! warning "Let op!"
    Wij gebruiken **geen** Steam Workshop-mods. Alleen onze eigen modset werkt met onze server.

## Stepoff installeren

1. Download `stepoff-windows-x86_64-setup.exe` van de [nieuwste release](https://github.com/Pekururu/Stepoff/releases/latest). Deze handleiding gaat uit van versie **0.2.4** of nieuwer.
2. Start het bestand. Je hebt geen administratorrechten nodig.
3. Krijg je een melding van Windows SmartScreen? Kies **Meer informatie > Toch uitvoeren**. De installer is niet ondertekend, vandaar de melding.

## Modset downloaden via Repository

1. Klik in het welkomstscherm op **Add a repository**. Welkomstscherm al gesloten? Ga naar **Repositories** en klik op **Add Repo**.
2. Plak deze URL bij *Autoconfig URL*:

    ```text
    https://arma3sync.lowtac.nl/a3s-Repos/Moderne/autoconfig
    ```

3. Controleer bij *Download folder* waar de mods komen te staan. Standaard is dat je Arma 3-map. Met **Browse** kies je een andere map.
4. Klik op **Add**.

    ![Repository toevoegen](img/1_2_modset_installeren/img3.png)

5. Ga naar **Repositories** en klik op **Check for Updates**.
6. Klik op **Download Update**.

    ![Repository met een beschikbare download](img/1_2_modset_installeren/img4.png)

> ☕ Tijd voor koffie! Je kunt de download pauzeren met **Pause**.

## Addongroep toevoegen

1. Ga naar het tabblad **Addons** en klik op **Modsets**.
2. Klik op **Apply** bij **Lowlands Tactical - Moderne** en daarna op **Close**.
3. Vink de groep aan onder **Addon Groups**.

![Modset toepassen](img/1_2_modset_installeren/img5.png)

!!! warning "Let op!"
    Stepoff toont onder **Available Addons** ook je mods uit de Steam Workshop. Wij gebruiken die **niet**. Sleep ze dus niet naar je groep voor Lowlands Tactical.

### Standaardmenu herstellen
- Bij het opstarten kan het hoofdmenu in DLC-stijl staan.
- Ga in Arma 3 naar **Options > Standaard Main Menu** en **Standaard Multiplayer Menu**.

## Server toevoegen (optioneel)

1. Ga naar het tabblad **Online** en klik op **Add Server**.
2. Vul de servergegevens in en klik op **Save**:

| Veld     | Waarde            |
|----------|-------------------|
| Name     | Lowlands Tactical |
| Address  | arma3.lowtac.nl   |
| Port     | 2302              |
| Password | Discord Helpdesk  |

![Server toevoegen](img/1_2_modset_installeren/img8.png)

## Opstartopties

Ga naar het tabblad **Launcher Options** en vink deze aan:

| Optie               | Effect                                      |
|---------------------|---------------------------------------------|
| No Pause            | Arma blijft draaien bij Alt+Tab             |
| No Splash Screen    | Slaat splash screens over                   |
| Default World Empty | Geen map in hoofdmenu → snellere laadtijd   |

Kies eventueel ook hoe Arma op je scherm staat: **Fullscreen**, **Borderless Window** (handig bij meerdere schermen) of **Windowed Mode**. Vink je niets aan, dan blijft de instelling uit het spel zelf staan.

De afbeelding laat zien waar je de opties vindt, niet welke je moet aanvinken.

![Opstartopties](img/1_2_modset_installeren/img7.png)

## DLC's toevoegen

In de modset **Lowlands Tactical - Moderne** zitten Global Mobilization, Western Sahara en Expeditionary Forces al. Die hoef je niet zelf toe te voegen.

Wil je een andere DLC laden, bijvoorbeeld voor een thema-operatie?

1. Klik op het tabblad **Addons** op **New Group** en maak een eigen groep, bijvoorbeeld *Mijn DLC*.
2. Open links de map **DLC**. In de weergave **List** staan de DLC's tussen de mods.
3. Sleep de DLC naar je groep. Rechtsklikken en **Add to group** kan ook.
4. Vink de groep aan.

![Een DLC naar een groep slepen](img/1_2_modset_installeren/img6.png)

!!! info "Waarom een eigen groep?"
    Als je een modset opnieuw toepast met **Modsets > Apply**, wordt de inhoud van die groep vervangen. Wat je er zelf aan had toegevoegd, is dan weg.

Een DLC in het grijs met **Not installed** kun je niet slepen. Installeer die eerst in Steam en klik daarna op **Refresh**.

## Overstappen van Arma3Sync

Stepoff vervangt Arma3Sync. Het neemt je instellingen over en gebruikt de mods die al op je schijf staan. Je hoeft de mods dus niet opnieuw te downloaden. Aan Arma3Sync zelf verandert niets.

### Wat gaat er mee?

| Uit Arma3Sync              | In Stepoff                                                        |
|----------------------------|-------------------------------------------------------------------|
| Repositories               | Tabblad **Repositories**, met dezelfde downloadmap                |
| Addon Search Directories   | Tabblad **Addon Options**                                         |
| Addon Groups en modsets    | **Addon Groups** op het tabblad **Addons**. [Vernieuw daarna de modset](#de-modset-vernieuwen-verplicht) |
| DLC's in een addongroep    | Blijven in die groep staan                                        |
| Servers                    | Tabblad **Online**                                                |
| Profielen en opstartopties | **Launcher Profile** onderin en het tabblad **Launcher Options**  |

### Importeren

1. Sluit Arma3Sync, zodat je laatste wijzigingen zijn opgeslagen.
2. Start Stepoff en klik op **Import** bij *Coming from Arma3Sync?*

    ![Welkomstscherm met de knop Import](img/1_2_modset_installeren/img1.png)

3. Controleer wat Stepoff heeft gevonden en klik op **Import**. De namen in de afbeelding zijn een voorbeeld.

    ![Overzicht van wat er wordt geïmporteerd](img/1_2_modset_installeren/img2.png)

4. Lees het resultaat. Alles wat niet kon worden overgenomen staat erbij, met de reden.

!!! info "Zie je geen Import-knop of klopt de map niet?"
    - Heb je het welkomstscherm al gesloten? Klik rechtsboven op de moersleutel en kies **Import from Arma3Sync**.
    - Wordt Arma3Sync niet gevonden? Klik op **Pick a Folder** en wijs de map aan waarin Arma3Sync staat.
    - Nog een keer importeren kan geen kwaad: wat Stepoff al heeft, blijft zoals het is.

### Je mods controleren

1. Ga naar **Repositories** en klik bij **LT Moderne Repo** op **Check for Updates**.
2. Stepoff vergelijkt je bestanden met de repository. De eerste keer duurt dit even.
3. Staat er daarna **Download Update**? Klik erop. Alleen wat ontbreekt of veranderd is wordt gedownload.

!!! warning "Wil Stepoff de hele modset (± 75 GB) downloaden?"
    Klik dan nog **niet** op **Download Update**. Stepoff kijkt waarschijnlijk in de verkeerde map. Klik op de drie puntjes bij de repository, kies **Change download folder** en wijs de map aan waarin je mods (`@LT_...`) al staan. Klik daarna opnieuw op **Check for Updates**.

!!! warning "Let op: een update ruimt ook op"
    Een update verwijdert bestanden in onze modmappen die niet meer in de repository staan. Zet dus geen eigen bestanden in de `@LT_...`-mappen.

### De modset vernieuwen (verplicht)

!!! warning "De geïmporteerde modset is verouderd"
    De import neemt de addongroep **Lowlands Tactical - Moderne** over zoals die in Arma3Sync stond. Dat is de oude modset. Verwijder die groep en haal de nieuwe op, anders start je met de verkeerde mods.

1. Ga naar het tabblad **Addons**.
2. Klik onder **Addon Groups** met de rechtermuisknop op de oude groep **Lowlands Tactical - Moderne**. Kies **Delete** en bevestig met **Remove**. Je verwijdert alleen de groep, niet de mods op je schijf.
3. Klik op **Modsets**.
4. Klik op **Apply** bij **Lowlands Tactical - Moderne** en daarna op **Close**.
5. Vink de nieuwe groep aan.

Heb je ook groepen van andere modsets geïmporteerd, zoals voor thema-operaties? Doe daarvoor hetzelfde.

### DLC's: dit werkt anders

In Arma3Sync moest je DLC's eerst zelf toevoegen aan **Available Addons**, met de knop linksonder. In Stepoff hoeft dat niet: ze staan er altijd, in de map **DLC** bovenaan. Zie [DLC's toevoegen](#dlcs-toevoegen).

### Verder controleren

- Staat op het tabblad **Addons** de **nieuwe** groep **Lowlands Tactical - Moderne** aangevinkt, en is de oude weg?
- Staat er iets in het rood met **Missing**? Dan ontbreekt die mod of DLC op je pc. Zie [Problemen oplossen](#problemen-oplossen).
- Staat onderin bij **Join Server** de juiste server?

Werkt alles? Dan heb je Arma3Sync niet meer nodig. Gebruik ze niet tegelijk om dezelfde mods te downloaden.

## Klaar om te spelen

1. Vink de juiste addongroep aan.
2. Kies onderin bij **Join Server** de server Lowlands Tactical.
3. Klik op **Start Game**.

Kijk voor elke sessie bij **Repositories** of er een update is. Met **Auto-check repos on startup** in **Launcher Options** controleert Stepoff dit zelf bij het opstarten.

## Thema-repositories

De autoconfig-URL's van de andere modsets staan op Discord: "Helpdesk >> Repo's". Voeg ze toe via **Repositories > Add Repo** en volg de stappen vanaf [Modset downloaden via Repository](#modset-downloaden-via-repository). Vink daarna alleen de groepen aan die je voor de sessie nodig hebt.

## Problemen oplossen

| Probleem | Oplossing |
|----------|-----------|
| Een mod staat op **Missing** | Klik bij **Repositories** op **Check for Updates** en download de update. |
| Een DLC staat op **Missing** | Installeer de DLC in Steam en klik op **Refresh**. Zonder de verplichte DLC's start het spel niet met onze modset. |
| *The file list is out of date* | De repository moet opnieuw worden opgebouwd. Meld het in de Helpdesk. |
| Arma 3 wordt niet gevonden | Wijs de map aan met **Browse** bij **Launcher Options**. |

Staat je probleem er niet bij? Kijk dan bij [Troubleshooting](1_4_troubleshooting.md) of vraag het in de Helpdesk op Discord.
