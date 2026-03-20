# Prompt Techniques - Vocabulary fotograficzny i zaawansowane techniki

## Zasada #1

Opisuj scenę narracyjnie, nie listuj keywords. Model rozumie język - paragraf opisu > lista słów kluczowych.

## 6-elementowa formuła promptu (Google)

| # | Element | Opis | Przykład |
|---|---------|------|----------|
| 1 | Subject | Kto/co na obrazie (konkretnie) | "a focused developer at a standing desk" |
| 2 | Composition | Kadr, perspektywa | "close-up", "wide shot", "low angle" |
| 3 | Action | Co się dzieje | "typing on a holographic keyboard" |
| 4 | Location | Gdzie to jest | "in a modern loft office with floor-to-ceiling windows" |
| 5 | Style | Estetyka wizualna | "3D render", "film noir", "minimal" |
| 6 | Editing | Modyfikacje (przy edycji) | "brighten shadows", "add warm color grading" |

Nie musisz użyć wszystkich 6 - ale Subject + Style to minimum.

## Multi-Component Prompt Framework

Budowanie promptu warstwami (od najważniejszej do opcjonalnej):

| # | Warstwa | Co definiuje | Przykład |
|---|---------|-------------|----------|
| 1 | Style + Medium | Estetyka i technika | "ink line drawing", "3D isometric render" |
| 2 | Subject + Action | Kto/co i co robi | "a developer reviewing holographic dashboards" |
| 3 | Environment + Atmosphere | Gdzie, jaki nastrój | "in a dimly lit workshop, tense atmosphere" |
| 4 | Technical Specs | Szczegóły renderowania | "shallow depth of field, dramatic side lighting" |
| 5 | Constraints + Quality | Co dodać/unikać | "no text, ultra-clean composition, premium feel" |

Warstwy 1-2 wystarczą dla prostych grafik. Warstwy 3-5 dodawaj dla finałowych assetów.

## Vocabulary fotograficzny

### Obiektyw
- `85mm portrait lens` - portrety, płytka głębia
- `wide-angle lens` - przestrzeń, architektura
- `macro shot` - detale, tekstury
- `35mm street photography` - naturalny, reportażowy

### Oświetlenie
- `golden hour backlighting` - ciepłe, miękkie
- `softbox studio lighting` - czyste, profesjonalne
- `rim lighting` - kontur, separacja od tła
- `neon lighting` - tech, cyberpunk
- `dramatic chiaroscuro` - kontrast, teatralny

### Oświetlenie precyzyjne
Zamiast ogólników ("good lighting") podawaj kierunek + intensywność:
- `strong directional light from upper left, casting long shadows`
- `soft diffused overhead light, minimal shadows`
- `warm golden backlight with cool blue fill from below`
- `harsh single-point spotlight from directly above`

### Głębia ostrości
- `shallow depth of field (f/1.8)` - bokeh, focus na subjeccie
- `tilt-shift` - efekt miniaturki
- `deep focus (f/11)` - wszystko ostre

### Perspektywa
- `bird's eye / top-down view` - mapy, diagramy, layouts
- `three-quarter isometric` - tech illustrations
- `extreme low angle looking up` - monumentalność, power
- `straight-on frontal view` - ikony, portrety, produkty
- `Dutch angle (15°)` - dynamika, napięcie

### Rendering / Styl
- `photorealistic` - jak zdjęcie
- `3D render, Octane` - clean 3D
- `isometric illustration` - tech diagrams
- `flat design` - minimalistyczne ikony
- `watercolor texture` - artystyczne, miękkie

### Materiały i tekstury
- `ink lines on dark background` - sketch/technical
- `watercolor bleed on rough paper` - organiczne, artystyczne
- `holographic foil shimmer` - futurystyczne, premium
- `chalk on blackboard` - edukacyjne, casual
- `sumi-e brush strokes` - minimalistyczne, japońskie
- `voxel art` - retro 3D, gamingowy vibe
- `engraved woodcut` - vintage, editorial

## Techniki zaawansowane

### Negatywne prompty (semantyczne)
Zamiast "no cars" - opisz scenę BEZ nich:
- "empty, deserted street" zamiast "street without people"
- "clean minimal background" zamiast "no clutter"

### Style transfer z reference images
```
[opis sceny], in the style of the provided reference image
```
+ flaga `--ref` ze ścieżką do przykładowego obrazka

### Iteracja na istniejącym obrazie
```
Keep everything the same, but [zmiana]
```
np. "Keep everything the same, but make the lighting warmer and add a golden glow"

### Character consistency via ref images
Wygeneruj postać raz, zapisz jako ref, używaj `--ref` przy kolejnych:
```
[opis sceny], the character should match exactly the provided reference image, same proportions, same style
```

### Style conversion chains
1. Wygeneruj scenę w jednym stylu
2. Użyj wyniku jako `--ref` z nowym opisem stylu:
```
Convert this scene to [nowy styl]: ink line drawing on dark background, minimalist, high contrast
```

### Multi-layer composition
Opisuj warstwy osobno w prompcie:
```
Foreground: [element bliski], sharp focus
Middle ground: [główny subject]
Background: [tło], slightly blurred, atmospheric
```

## Tipy per model

### Flash (gemini-2.5-flash-image)
- Szybkie iteracje, eksperymenty
- Tekst w obrazie = słaby - nie używaj flash do tekstu
- Dobrze radzi sobie z prostymi scenami i ilustracjami
- Max 3 ref images

### Flash2 (gemini-3.1-flash-image-preview)
- Minimum 8+ słów w prompcie - krótszy = model zwraca tekst zamiast obrazu (skrypt auto-dodaje prefix)
- Tekst w obrazie ~90% accuracy
- Obsługuje ref images (do 14) i rozmiary 0.5K-4K
- Extended ratios: 1:4, 4:1, 1:8, 8:1 - idealne na infografiki
- Optymalny stosunek jakość/cena ($0.067 za 1K)

### Pro (gemini-3-pro-image-preview)
- Text rendering 94% accuracy - najlepszy na rynku
- Multilingual text (polski działa)
- Zawsze Pro gdy tekst w grafice
- Max 14 ref images
- Tekst: podaj dokładnie w cudzysłowie + styl fontu:
  ```
  "AI w prostej formie" in bold, white, sans-serif font on dark background
  ```
