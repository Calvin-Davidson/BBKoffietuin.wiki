# Pipeline

## Art
### Animations
### Models
### Etc..
```mermaid
sequenceDiagram
actor Persoon1
actor Persoon2

Persoon1->>Persoon2: Example example
Note right of Persoon1: note example
```

## Scripts
Voor de ontwikkeling van de volgende onderdelen wordt de volgende pipeline gebruikt. Alles na punt 4 is echter alleen van toepassing op het samenvoegen naar de 'develop' branch. De 'develop' branch mag worden samengevoegd met alle andere branches, maar alle andere branches mogen niet worden samengevoegd met andere branches of subbranches krijgen.

#### Onderdelen:

<ul>
 <li>User Interface (UI): Dit omvat alle aspecten van de interface waarmee de gebruiker interactie heeft, zoals menu's, knoppen, lay-outs, tekst en feedback voor acties.</li>

 <li>Game Mechanics: Dit omvat alle regels, systemen en mechanismen die de gameplay definiëren, zoals beweging, physics, AI, score tracking en progressie, sound player.</li>

 <li>Tools: zijn programma's of hulpmiddelen die gebruikt worden om het spel te maken of aan te passen. Dit omvat bijvoorbeeld route- en kaartmakers, scriptingtools, texture en model editors, enzovoort.</li>
</ul>

#### Volgorde: 

<ul>
<li>De programmeur stelt vast welke onderdelen er gemaakt moeten worden en splitst deze op in afzonderlijke componenten. Dit wordt gedaan om de pull-request relatief klein te houden en om beter na te denken over het single responsibility principle. Indien nodig kan er overleg plaatsvinden over het opsplitsen van de componenten.</li>

<li>De programmeur bepaalt de volgorde waarin de onderdelen worden gemaakt, rekening houdend met scriptverbindingen. Een voorbeeld hiervan kan zijn (als de mapDrawer de locatie van de user nodig heeft schrijf je dus eerst de gps components)</li>

<li>De programmeur schrijft elk onderdeel afzonderlijk.
Zodra een onderdeel klaar is, wordt er een pull-request van gemaakt. Dit wordt gecontroleerd door een andere programmeur die er niet of het minst aan heeft gewerkt. Er wordt gekeken naar de volgende onderdelen:
<ul>
<li>Conventies voor benaming</li>
<li>Leesbaarheid</li>
<li>Single responsibility</li>
</ul>
</li>

<li>Zodra alles is gecontroleerd, wordt de pull-request goedgekeurd of worden er wijzigingen aangevraagd die moeten worden aangebracht voordat het kan worden goedgekeurd.</li>

<li>Als de pull-request is goedgekeurd, kan deze worden samengevoegd met de develop branch. Als de request niet is goedgekeurd, wordt het proces vanaf stap 4 herhaald nadat de wijzigingen zijn aangebracht.</li>
</ul>

```mermaid
sequenceDiagram
  actor Programmeur
  actor AndereProgrammeur
  Programmeur->>Programmeur: Stel onderdelen vast
  Programmeur->>Programmeur: Split op in componenten
  Programmeur->>Programmeur: Bepaal de volgorde
  Programmeur->>Programmeur: Schrijf elk onderdeel afzonderlijk
  Programmeur->>Programmeur: Maak pull-request
  AndereProgrammeur->>Programmeur: Controlleerd code
  alt Controles succesvol?
    Programmeur->>Programmeur: Samenvoegen met develop branch
  else Controles niet succesvol
    Programmeur->>Programmeur: Maak aanpassingen
    AndereProgrammeur->>Programmeur: herhaal controle 
  end
```

## Sound & Audio

#### Onderdelen

<ul>

<li>Environment: Dit omvat passende omgevingsgeluiden, zoals bijvoorbeeld stadsgeluiden, natuurlijke omgevingsgeluiden (bijvoorbeeld vogelgezang, waterstromen, regen), machinegeluiden, weersomstandigheden (bijvoorbeeld onweer), enzovoort. </li>

<li>Interactie: Dit omvat gepaste interactiegeluiden voor bijvoorbeeld het oppakken van voorwerpen, schieten, het openen en sluiten van deuren, voetstappen, enzovoort.</li>

<li>Interface UI: Dit omvat passende interfacegeluiden zoals bijvoorbeeld het klikken op knoppen, het selecteren van items, notificatiegeluiden, enzovoort.</li>

</ul>

#### Volgorde: 

<ul>

<li>Bepaal welke audio nodig is voor de feature.</li>

<li>Verkrijg of creëer de audio.</li>

<li>Laat de audio controleren door één of meerdere personen, ongeacht of het een artist, programmeur of een andere professional is. Het is belangrijk om op zijn minst het volgende te controleren:</li>

<li>Voeg de audio toe aan Unity en link het aan de juiste componenten.</li>

<li>Tweak de audio op volume, pitch (bijvoorbeeld: toonhoogte), en andere relevante parameters. </li>

<li>Maak een pull request om het naar de 'develop' branch te sturen. </li>

<li>Controleer de pull request, waarbij het volgende wordt gecontroleerd:
<ul>
<li>Klinkt de audio goed? en hoe is de samenhang met andere audio.</li>
<li>Wordt de audio op passende wijze weergegeven, afhankelijk van het type geluid en de context waarin het wordt gebruikt, en is de balans tussen verschillende geluiden binnen de game evenwichtig?</li>
<li>Grootte van de audio (geen exact getal, maar controleer of het niet onnodig groot is)</li>
<li>Zijn de verwijzingen naar de componenten correct?</li>
<li>Mocht de audio tekst bevatten klopt de tekst en past de tekst bij de rest van de game / app</li>
</ul>
hierbij is het belangerijk om te weten dat connecties tussen componenten, file size en andere dingen gericht op hardware of code door een programmeur of iemand met ervaring word gecontrolleerd daar in tegen kan audio door iedereen worden gecontrolleerd zolang die persoon niet toondoof is. 
</li>

<li>Als de pull request is goedgekeurd, kan deze worden gemerged met de 'develop' branch. Als de pull request niet wordt goedgekeurd, dienen de gegeven feedbackpunten te worden verwerkt en moet de 'controleprocedure' opnieuw worden uitgevoerd.</li>

</ul>

```mermaid
sequenceDiagram
  participant Developer
  participant Reviewer
  
  Developer->>+Developer: Stel vast welke audio je nodig hebt
  Developer->>+Developer: Verkrijg of creëer de audio.
  Developer->>+Developer: Voeg de audio toe aan Unity en link het aan de juiste componenten.
  Developer->>+Developer: Tweak de audio op volume, pitch en andere relevante parameters.
  Developer->>+Reviewer: Maak een pull request om het naar de 'develop' branch te sturen.
  Reviewer->>+Reviewer: Controleer de pull request.
  Reviewer->>-Developer: Keurt de pull request goed of vraagt om wijzigingen.
alt Controles succesvol?
    Reviewer->>Developer: Samenvoegen met develop branch
  else Controles niet succesvol
    Developer->>Developer: Maak aanpassingen
    Developer->>Reviewer: Vraag controle aan
    Reviewer->>Developer:  controlleer opnieuw. 
  end

```
