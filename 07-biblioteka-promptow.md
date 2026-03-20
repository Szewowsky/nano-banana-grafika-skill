# Biblioteka 6000+ gotowych promptów (Nano Banana Pro Prompts)

Open-source skill (licencja MIT) z 6000+ kuratorowanymi promptami do generowania obrazów. Aktualizowany automatycznie 2x dziennie. Stworzony przez YouMind-OpenLab.

Repo: https://github.com/YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill
Licencja: MIT (wolne użycie, modyfikacja, dystrybucja)

## Po co?

Zamiast wymyślać prompty od zera - przeszukujesz bazę sprawdzonych promptów, wybierasz styl i dostosujesz do swojego tematu. Mówisz Claude Code np. "potrzebuję grafikę do artykułu o AI" i dostajesz 3 rekomendacje z podglądem.

## Instalacja

Jedna komenda (auto-wykrywa Claude Code, Cursor, Windsurf itd.):

```bash
npx skills i YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill
```

Alternatywnie:
```bash
npx openskills install YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill
```

## Aktualizacja

```bash
npx skills i YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill
```

Ponowna instalacja pobiera najnowszą wersję z GitHuba.

## Kategorie promptów

| Kategoria | Ilość | Przykłady zastosowań |
|-----------|-------|---------------------|
| Profile / Avatar | 700+ | Headshots, zdjęcia profilowe, portrety |
| Social Media Post | 3800+ | Instagram, Twitter, Facebook, viral content |
| Product Marketing | 1900+ | Reklamy, kampanie, materiały promocyjne |
| Infographic | 350+ | Wizualizacja danych, edukacja |
| Poster / Flyer | 300+ | Eventy, ogłoszenia, banery |
| E-commerce | 200+ | Zdjęcia produktów, białe tło |
| Game Asset | 200+ | Sprite'y, postacie, itemy |
| YouTube Thumbnail | 100+ | Miniaturki do filmów |
| Comic / Storyboard | 200+ | Manga, panele, sekwencje |
| App / Web Design | 100+ | Mockupy UI, interfejsy |

## Jak to działa w praktyce

### Szukanie po kategorii
```
"Znajdź mi prompt na avatar w stylu cartoon"
"Potrzebuję promptów na zdjęcia produktowe z białym tłem"
"Szukam infografiki do porównania danych"
```

### Content Remix (najfajniejsza funkcja)
Wklejasz treść artykułu/skryptu/podcastu, a skill:
1. Rekomenduje pasujące szablony z podglądem
2. Pyta uściślające pytania (nastrój, styl, detale)
3. Generuje spersonalizowany prompt dopasowany do treści

```
"Mam artykuł o lekcjach ze startupu, pomóż mi stworzyć cover image"
"Potrzebuję ilustrację do odcinka podcastu o AI i kreatywności: [wklej treść]"
```

## Integracja z Nano Banana

Po zainstalowaniu skill działa razem z naszym skryptem `nano_banana.py`:

1. Skill rekomenduje prompt z biblioteki
2. Dostosujesz prompt do swojego tematu
3. Odpalasz `nano_banana.py` z gotowym promptem

To jak mieć katalog inspiracji + silnik generowania w jednym workflow.
