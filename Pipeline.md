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
  participant Programmeur
  participant AndereProgrammeur
  Programmeur->>Programmeur: Stel onderdelen vast
  Programmeur->>Programmeur: Split op in componenten
  Programmeur->>Programmeur: Bepaal de volgorde
  Programmeur->>Programmeur: Schrijf elk onderdeel afzonderlijk
  Programmeur->>Programmeur: Maak pull-request
  AndereProgrammeur->>Programmeur: Controlleer Conventies voor benaming
  AndereProgrammeur->>Programmeur: Controlleer Leesbaarheid
  AndereProgrammeur->>Programmeur: Controlleer Single responsibility
  alt Controles succesvol?
    AndereProgrammeur-->>Programmeur: Goedkeuren
    Programmeur->>Programmeur: Samenvoegen met develop branch
  else Controles niet succesvol
    AndereProgrammeur-->>Programmeur: Niet goedkeuren
    Programmeur->>Programmeur: Maak aanpassingen
    AndereProgrammeur->>Programmeur: herhaal controle 
  end
  Programmeur->>Programmeur: Klaar
```

## Sound
### Sound effects
```mermaid
sequenceDiagram
actor Persoon1

Persoon1->>Persoon1: Zoekt online naar bruikbare audio
Persoon1->>Persoon1: Edit audio waar nodig
Persoon1->>Unity: Levert Audio aan
Note left of Unity: conventions worden behandeld aan de hand van de gitflow
```

### Voice-over / Narration
```mermaid
sequenceDiagram
actor Persoon1
actor Persoon2
actor Persoon3
actor Persoon4

Persoon1->>Persoon2: bereid een script voor over wat er ingesproken moet worden
Persoon2->>Persoon3: record hunzelf en spreken het voorbereide script in
Persoon3->>Persoon4: edit de audio tot goede qualiteit en volume
Persoon4->>Unity: Levert audio aan
Note left of Unity: conventions worden behandeld aan de hand van de gitflow
```
