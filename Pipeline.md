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
