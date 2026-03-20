# Konfiguracja - od zera do pierwszej grafiki

## Krok 1: Gemini API Key

1. Wejdź na [Google AI Studio](https://aistudio.google.com/apikey)
2. Kliknij "Create API Key"
3. Skopiuj klucz

## Krok 2: Python i dependencies

```bash
# Sprawdź czy masz Python 3.12+
python3 --version

# Stwórz virtual environment (opcjonalnie, ale rekomendowane)
python3 -m venv .venv
source .venv/bin/activate    # macOS/Linux
# .venv\Scripts\activate     # Windows

# Zainstaluj pakiety
pip install google-genai Pillow
```

## Krok 3: Ustaw API Key

Wybierz JEDNĄ z opcji:

### Opcja A: Plik .env (najprostsze)
Stwórz plik `.env` w tym samym folderze co `nano_banana.py`:
```
GEMINI_API_KEY=twoj_klucz_tutaj
```

### Opcja B: Zmienna środowiskowa
```bash
export GEMINI_API_KEY=twoj_klucz_tutaj
```
Dodaj do `~/.zshrc` lub `~/.bashrc` żeby nie wpisywać za każdym razem.

### Opcja C: macOS Keychain (najbezpieczniejsze)
```bash
pip install keyring
python3 -c "import keyring; keyring.set_password('nano-banana', 'GEMINI_API_KEY', 'twoj_klucz_tutaj')"
```

## Krok 4: Struktura plików

Stwórz taką strukturę w swoim projekcie:
```
twoj-projekt/
├── scripts/
│   └── nano_banana.py       # Skopiuj z pliku 01-skrypt.md
├── output/
│   └── grafiki/              # Tu trafiają wygenerowane grafiki
├── .env                      # Twój API key (dodaj do .gitignore!)
└── CLAUDE.md                 # Instrukcje dla Claude Code
```

## Krok 5: Test

```bash
python3 scripts/nano_banana.py "a cute robot waving hello, minimalist illustration on dark background"
```

Jeśli zobaczysz `Zapisano: output/grafiki/...png` - działa.

---

# Konfiguracja Claude Code

Żeby Claude Code automatycznie używał Nano Banana gdy powiesz "zrób grafikę" - potrzebujesz dwie rzeczy: wpis w CLAUDE.md i plik skilla.

## 1. Wpis w CLAUDE.md

Dodaj do swojego `CLAUDE.md` (w katalogu głównym projektu):

```markdown
## Grafika (Nano Banana)

Generowanie grafik przez Gemini Image Generation API.

- **Skrypt:** `scripts/nano_banana.py`
- **Venv:** `scripts/.venv/bin/python3` (jeśli używasz venv)
- **Output:** `output/grafiki/`

Użycie:
\```bash
python3 scripts/nano_banana.py --model <flash|flash2|pro> --ratio <ratio> [--size <size>] "<prompt>"
\```

Modele: flash (draft, $0.039), flash2 (codzienny, $0.067), pro (finał + tekst, $0.134)
```

## 2. Skill file (opcjonalnie, dla slash command /grafika)

Stwórz plik `.claude/skills/grafika/SKILL.md`:

```markdown
---
name: grafika
description: "Generuje grafiki przez Nano Banana (Gemini Image Generation API). Triggers: 'zrób obrazek', 'potrzebuję grafiki', 'wygeneruj ilustrację'."
argument-hint: "[opis grafiki]"
---

# Grafika (Nano Banana)

## Kiedy używać automatycznie

Claude powinien użyć tego skilla gdy:
- Użytkownik prosi o grafikę, obrazek, ilustrację, baner
- Potrzebna jest grafika do posta lub innego contentu
- Użytkownik mówi: "zrób mi obrazek", "potrzebuję grafiki"

## Workflow

### 1. Zbierz info
- Co potrzebuje użytkownik? (temat, kontekst)
- Jaki format? (LinkedIn 4:5, banner 16:9, square 1:1)

### 2. Dobierz parametry
- Model: flash (draft) / flash2 (daily) / pro (finał + tekst)
- Ratio: zależny od platformy
- Size: 1K (draft) / 2K (finał) / 4K (max)

### 3. Zbuduj prompt
- Opisuj narracyjnie, nie listuj keywords
- Dodaj brand prefix jeśli user ma zdefiniowany styl
- Vocabulary: patrz pliki referencyjne (prompt-techniques, prompt-templates)

### 4. Generuj
\```bash
python3 scripts/nano_banana.py --model flash2 --ratio 4:5 --size 1K "<prompt>"
\```

### 5. Pokaż wynik
- Ścieżka pliku + rozmiar
- Zaproponuj: iterację / zmianę modelu / zapis jako reference
```

## 3. Testuj

Po dodaniu plików powiedz do Claude Code:

```
zrób mi grafikę do posta o AI agentach
```

Claude powinien automatycznie odpalić skrypt z odpowiednimi parametrami.

---

# Checklist

- [ ] Python 3.12+ zainstalowany
- [ ] `pip install google-genai Pillow`
- [ ] Gemini API Key ustawiony (.env / env var / Keychain)
- [ ] `nano_banana.py` w folderze `scripts/`
- [ ] Folder `output/grafiki/` istnieje
- [ ] `.env` dodany do `.gitignore`
- [ ] Test: `python3 scripts/nano_banana.py "test prompt"` działa
- [ ] (Opcjonalnie) CLAUDE.md zaktualizowany
- [ ] (Opcjonalnie) Skill file `.claude/skills/grafika/SKILL.md` stworzony
