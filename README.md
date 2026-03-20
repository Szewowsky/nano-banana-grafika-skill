# Nano Banana - Gemini Image Generation Skill

Skill do Claude Code, który generuje grafiki przez Google Gemini Image Generation API. Self-hosted skrypt Python, 0 zl infrastruktury - placimy tylko za API calls.

## Co to jest?

Nano Banana to kompletny system do generowania grafik AI z poziomu Claude Code:

- **3 modele Gemini** - flash (szybki draft), flash2 (codzienna jakość), pro (finalna jakość + tekst)
- **Reference images** - zachowaj spójny styl wizualny między grafikami
- **10+ aspect ratios** - od 1:1 po 1:8 (infografiki)
- **Rozmiary do 4K** - od draftu po finalne assety

## Struktura plików

```
nano banana/
├── README.md                    # Ten plik
├── 00-konfiguracja.md           # ZACZNIJ TUTAJ - setup krok po kroku + konfiguracja Claude Code
├── 01-skrypt.md                 # Skrypt Python (nano_banana.py)
├── 02-workflow.md               # Jak używać skilla w Claude Code
├── 03-prompt-techniques.md      # Vocabulary fotograficzny i techniki promptów
├── 04-prompt-templates.md       # Gotowe szablony promptów per use case
├── 05-brand-style-przyklad.md   # Przykład brand style guide (do dostosowania)
├── 06-modele-i-cennik.md        # Porównanie modeli i cennik
└── 07-biblioteka-promptow.md    # 6000+ gotowych promptów (open-source skill)
```

## Quick Start

Pełna instrukcja krok po kroku: **00-konfiguracja.md**

1. Pobierz Gemini API Key z [Google AI Studio](https://aistudio.google.com/apikey)
2. `pip install google-genai Pillow`
3. Skopiuj skrypt z `01-skrypt.md` do folderu `scripts/nano_banana.py`
4. Stwórz plik `.env` obok skryptu: `GEMINI_API_KEY=twoj_klucz`
5. `python3 scripts/nano_banana.py "futurystyczny baner LinkedIn"`
6. (Opcjonalnie) Skonfiguruj Claude Code - instrukcja w `00-konfiguracja.md`

## Bonus: Biblioteka 6000+ gotowych promptów

Nie musisz pisać promptów od zera. Skill **Nano Banana Pro Prompts** to open-source biblioteka 6000+ kuratorowanych promptów z podziałem na kategorie.

Instalacja (jedna komenda):
```bash
npx skills i YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill
```

Więcej info: **07-biblioteka-promptow.md**

## Wymagania

- Python 3.12+
- Gemini API Key (Google AI Studio)
- Pakiety: `google-genai`, `Pillow`

## Koszt

| Model  | 1K     | 2K     | 4K     |
|--------|--------|--------|--------|
| flash  | $0.039 | -      | -      |
| flash2 | $0.067 | $0.101 | $0.151 |
| pro    | $0.134 | $0.134 | $0.24  |

Dla kontekstu: thumbnail YouTube w 4 wariantach (pro, 2K) = ~$0.54
