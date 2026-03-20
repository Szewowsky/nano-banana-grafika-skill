# Workflow - Jak używać Nano Banana w Claude Code

Nano Banana działa najlepiej jako skill w Claude Code. Poniżej kompletny workflow.

## Integracja z Claude Code

Wrzuć skrypt `nano_banana.py` do swojego projektu i dodaj do CLAUDE.md informację o ścieżce. Claude Code automatycznie go wywoła gdy powiesz np. "zrób mi grafikę" albo "potrzebuję baneru LinkedIn".

## 5-krokowy workflow

### 1. Powiedz co potrzebujesz

```
/grafika futurystyczny baner LinkedIn
```

Albo po prostu: "zrób mi grafikę do posta o AI agentach"

### 2. Dobierz parametry

| Parametr | Opcje | Default | Kiedy zmienić |
|----------|-------|---------|---------------|
| Model | flash / flash2 / pro | flash2 | Pro gdy: tekst w grafice, twarz z ref image |
| Aspect ratio | 1:1, 4:5, 16:9, 9:16... | 1:1 | Zależnie od platformy |
| Size | 0.5K / 1K / 2K / 4K | 1K (flash2), 2K (pro) | Finalne assety: 2K-4K |
| Ref images | do 3 (flash) / 14 (flash2, pro) | brak | Gdy chcesz spójny styl |

**Aspect ratios per platforma:**

| Platforma | Ratio |
|-----------|-------|
| LinkedIn post (vertical) | 4:5 |
| LinkedIn post (square) | 1:1 |
| LinkedIn/YT banner | 16:9 |
| Story/Reel | 9:16 |
| Infografika (tall) | 1:4 (tylko flash2) |

### 3. Prompt engineering

Złota zasada: **opisuj scenę narracyjnie, nie listuj keywords.**

"A focused developer at a standing desk, typing on a holographic keyboard, in a modern loft office with floor-to-ceiling windows, minimalist tech aesthetic"

jest lepsze niż:

"developer, desk, hologram, office, modern, tech"

### 4. Generuj

Claude Code odpali skrypt automatycznie. Albo ręcznie z terminala:

```bash
python3 nano_banana.py --model flash2 --ratio 4:5 --size 1K "twój prompt"
```

### 5. Iteruj

Po zobaczeniu wyniku:
- **Popraw prompt** - dodaj/zmień detale
- **Zmień model** - flash -> pro dla lepszej jakości
- **Użyj jako reference** - `--ref wynik.png` dla spójności w serii

## Kiedy który model?

| Potrzeba | Model | Dlaczego |
|----------|-------|----------|
| Szybki draft / eksperyment | flash | $0.039, najszybszy |
| Codzienna grafika LinkedIn | flash2 | Dobra jakość, $0.067 |
| Tekst na grafice | pro | 94% accuracy tekstu |
| Twarz osoby z ref image | pro | Zachowuje twarz z reference |
| Brand consistency z ref images | flash2 lub pro | Oba: do 14 ref images |
| Infografika / tall format | flash2 | Extended ratios (1:4, 1:8) |
| Finalne assety / 4K | pro | Najwyższa jakość |

## Troubleshooting

| Problem | Rozwiązanie |
|---------|-------------|
| Brak API key | Ustaw GEMINI_API_KEY (env var lub .env) |
| Rate limit | Poczekaj i spróbuj ponownie |
| Safety filter | Przeformułuj prompt, unikaj sensitive content |
| Pusty response | Przeformułuj lub zmień model |
| flash2 zwraca tekst | Prompt za krótki (<8 słów) - skrypt dodaje prefix automatycznie. Jeśli dalej nie działa: wydłuż prompt ręcznie |

## Przykłady komend

```bash
# LinkedIn post vertical
python3 nano_banana.py -m flash2 -r 4:5 "ink sketch of AI agent workflow on dark background"

# YouTube thumbnail z tekstem
python3 nano_banana.py -m pro -r 16:9 -s 2K '"AI Agents 2025" bold white text on dark navy background'

# Seria w tym samym stylu
python3 nano_banana.py -m flash2 --ref styl_bazowy.png "nowy temat w tym samym stylu"

# 4K finalna grafika
python3 nano_banana.py -m pro -r 1:1 -s 4K "premium minimalist tech illustration"
```
