# Pipeline

Omschrijf in de pipeline voor alle typen assets welke route deze afleggen voor dat deze in de game zitten. Wie is waar verantwoordelijk voor?

Bij Character animaties:

Pietje maakt de models in Maya, en plaatst deze in de art branch
Henkie doet het riggen in Maya
Frits maakt textures en levert deze aan in de unity map. Per character is er een aarte map waarin alle onderdelen van dit character zitten..


etc...

Voeg eventueel ook screenshots toe

Denk ook aan implementatie van de animaties , bijhorende effecten en scripts

Is er nog een lead artist die controleert of het juist in de game zit??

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
### Gameplay
```mermaid
sequenceDiagram
actor Persoon1
actor Persoon(en)

Persoon1->>Persoon(en): Schrijft een feature in Unity
Persoon(en)-->>Persoon1: Feature word getest
Note left of Persoon(en): Dit gebeurt door interne en externe personen
Persoon1->>Unity: Pushed de branch
```

### Tools
```mermaid
sequenceDiagram
actor Persoon1
actor Persoon(en)

Persoon1->>Persoon(en): Schrijft een tool in Unity
Persoon(en)-->>Persoon1: Test(en) de tool voor gebruiksvriendelijkheid
Persoon1->>Unity: Pushed de branch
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

### Voice over / Narration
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
