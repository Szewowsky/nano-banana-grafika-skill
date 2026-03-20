# Modele Gemini Image Generation - Porównanie i cennik

## Dostępne modele

| Model | ID API | Speed | Max Res | Ref Images | Best For |
|-------|--------|-------|---------|------------|----------|
| flash | gemini-2.5-flash-image | Fast | 1K | 3 | Quick drafts, iteracje |
| flash2 | gemini-3.1-flash-image-preview | Fast | 4K | 14 | Jakość + szybkość, codzienne grafiki |
| pro | gemini-3-pro-image-preview | Slower | 4K | 14 | Finalne assety, tekst w grafice, brand |

## Cennik

| Model | 0.5K | 1K | 2K | 4K |
|-------|------|-----|-----|-----|
| flash | - | $0.039 | - | - |
| flash2 | $0.045 | $0.067 | $0.101 | $0.151 |
| pro | - | $0.134 | $0.134 | $0.24 |

Dla kontekstu: codzienne grafiki LinkedIn (flash2, 1K) to $0.067/szt. = ~$2/miesiąc przy 1 grafice dziennie.

Pro w 2K kosztuje tyle co 1K ($0.134) - bierz 2K domyślnie.

Alternatywa: Imagen 4 Fast ($0.02/img) - dla masowych prostych grafik bez ref images (nie w tym skrypcie).

## Aspect ratios

### Standardowe (wszystkie modele)
1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9

### Extended (tylko flash2)
1:4, 4:1, 1:8, 8:1

Extended ratios są idealne do infografik i tall/wide formatów.

## Kiedy który model - decision tree

```
Potrzebujesz tekst na grafice?
  TAK → pro
  NIE ↓

Potrzebujesz twarz z ref image?
  TAK → pro
  NIE ↓

Finalna grafika / 4K?
  TAK → pro
  NIE ↓

Extended ratio (1:4, 1:8)?
  TAK → flash2
  NIE ↓

Szybki draft / eksperyment?
  TAK → flash ($0.039)
  NIE → flash2 ($0.067)
```

## Domyślne rozmiary

- **flash** - zawsze 1K (jedyne dostępne)
- **flash2** - default 1K ($0.067). Dla finału: 2K ($0.101) lub 4K ($0.151)
- **pro** - default 2K ($0.134, ta sama cena co 1K!). Dla max jakości: 4K ($0.24)

## Ograniczenia

- **flash** - słaby tekst w obrazie, max 3 ref images, tylko 1K
- **flash2** - prompt musi mieć min. 8 słów (skrypt auto-dodaje prefix). Tekst ~90% accuracy
- **pro** - wolniejszy, droższy. Tekst 94% accuracy, multilingual (polski działa)
- **Wszystkie** - safety filter może zablokować niektóre prompty
