# Skrypt: nano_banana.py

Główny skrypt do generowania grafik. Wrzuć do folderu `scripts/` w swoim projekcie.

## Zależności

```bash
pip install google-genai Pillow keyring
```

- `google-genai` - Google Gemini API client
- `Pillow` - obsługa reference images
- `keyring` - opcjonalnie, do macOS Keychain (można pominąć jeśli używasz .env)

## nano_banana.py

```python
#!/usr/bin/env python3
"""
Nano Banana Image Generator
Generuje grafiki przez Google Gemini Image Generation API.

Modele:
  - flash:  gemini-2.5-flash-image (szybki, 1K)
  - flash2: gemini-3.1-flash-image-preview (szybki + jakość, do 4K, 14 ref, preview)
  - pro:    gemini-3-pro-image-preview (najwyższa jakość, do 4K, 14 ref)

Wymaga: GEMINI_API_KEY (env var, .env, lub macOS Keychain)
"""

import sys
import os
import argparse
from pathlib import Path
from datetime import datetime

from google import genai
from google.genai import types


# --- Konfiguracja ---
# Zmień na swój folder wyjściowy
OUTPUT_DIR = Path("output/grafiki")

MODELS = {
    "flash": "gemini-2.5-flash-image",
    "flash2": "gemini-3.1-flash-image-preview",
    "pro": "gemini-3-pro-image-preview",
}

VALID_RATIOS = [
    "1:1", "2:3", "3:2", "3:4", "4:3",
    "4:5", "5:4", "9:16", "16:9", "21:9",
]

# Extended ratios - tylko flash2 je obsługuje
FLASH2_ONLY_RATIOS = {"1:4", "4:1", "1:8", "8:1"}
ALL_RATIOS = set(VALID_RATIOS) | FLASH2_ONLY_RATIOS

VALID_SIZES = ["0.5K", "1K", "2K", "4K"]
SIZE_CAPABLE_MODELS = {"flash2", "pro"}
REF_LIMITS = {"flash": 3, "flash2": 14, "pro": 14}
MIN_PROMPT_WORDS_FLASH2 = 8


def get_api_key() -> str:
    """Pobiera GEMINI_API_KEY. Sprawdza: env var -> .env plik."""
    # 1. Environment variable
    key = os.environ.get("GEMINI_API_KEY")
    if key:
        return key

    # 2. .env file
    env_path = Path(__file__).parent / ".env"
    if env_path.exists():
        with open(env_path) as f:
            for line in f:
                line = line.strip()
                if line.startswith("GEMINI_API_KEY="):
                    return line.split("=", 1)[1].strip()

    # 3. Opcjonalnie: macOS Keychain (wymaga pip install keyring)
    try:
        import keyring
        value = keyring.get_password("nano-banana", "GEMINI_API_KEY")
        if value:
            return value
    except ImportError:
        pass

    print("ERROR: GEMINI_API_KEY nie znaleziony. Ustaw jako env var lub w pliku .env")
    sys.exit(1)


def generate_image(
    prompt: str,
    model: str = "flash2",
    aspect_ratio: str = "1:1",
    image_size: str | None = None,
    reference_images: list[str] | None = None,
    output_path: str | None = None,
) -> str:
    """Generuje obraz i zapisuje jako PNG."""

    api_key = get_api_key()

    model_id = MODELS.get(model)
    if not model_id:
        print(f"Error: Nieznany model '{model}'. Dostępne: {', '.join(MODELS.keys())}")
        sys.exit(1)

    if aspect_ratio not in ALL_RATIOS:
        print(f"Error: Nieprawidłowy aspect ratio '{aspect_ratio}'. Dostępne: {', '.join(sorted(ALL_RATIOS))}")
        sys.exit(1)

    # Extended ratios (1:4, 4:1, 1:8, 8:1) - tylko flash2
    if aspect_ratio in FLASH2_ONLY_RATIOS and model != "flash2":
        print(f"Warning: Ratio '{aspect_ratio}' jest obsługiwany tylko przez flash2. Przełączam model na flash2.")
        model = "flash2"
        model_id = MODELS["flash2"]

    if image_size and image_size not in VALID_SIZES:
        print(f"Error: Nieprawidłowy rozmiar '{image_size}'. Dostępne: {', '.join(VALID_SIZES)}")
        sys.exit(1)

    # Defaults per model: flash2 -> 1K ($0.067), pro -> 2K ($0.134 = ta sama cena co 1K)
    if model in SIZE_CAPABLE_MODELS and not image_size:
        image_size = "2K" if model == "pro" else "1K"

    if image_size and model not in SIZE_CAPABLE_MODELS:
        print(f"Warning: Rozmiar {image_size} dostępny tylko w flash2/pro. Używam domyślnego.")
        image_size = None

    # Konfiguracja
    image_config_params = {"aspect_ratio": aspect_ratio}
    if image_size:
        image_config_params["image_size"] = image_size

    config = types.GenerateContentConfig(
        response_modalities=["TEXT", "IMAGE"],
        image_config=types.ImageConfig(**image_config_params),
    )

    # Buduj contents: reference images + prompt
    contents = []

    if reference_images:
        from PIL import Image as PILImage
        import io

        max_refs = REF_LIMITS.get(model, 3)
        refs = reference_images[:max_refs]
        if len(reference_images) > max_refs:
            print(f"Warning: Model '{model}' obsługuje max {max_refs} reference images. Używam pierwszych {max_refs}.")

        for ref_path in refs:
            if not os.path.exists(ref_path):
                print(f"Warning: Reference image nie znaleziony: {ref_path}, pomijam.")
                continue
            img = PILImage.open(ref_path)
            buf = io.BytesIO()
            img_format = "PNG" if ref_path.lower().endswith(".png") else "JPEG"
            img.save(buf, format=img_format)
            mime = f"image/{img_format.lower()}"
            contents.append(
                types.Part(inline_data=types.Blob(mime_type=mime, data=buf.getvalue()))
            )

    # Auto-prefix dla flash2: krótki prompt (<8 słów) -> model zwraca tekst zamiast obrazu
    if model == "flash2" and len(prompt.split()) < MIN_PROMPT_WORDS_FLASH2:
        if not reference_images:
            original = prompt
            prompt = f"Generate a high-quality image of: {prompt}"
            print(f"Auto-prefix (flash2, krótki prompt): '{original}' -> '{prompt}'")

    contents.append(prompt)

    # Generuj
    client = genai.Client(api_key=api_key)
    print(f"Generuję obraz... (model: {model_id}, ratio: {aspect_ratio})")

    try:
        response = client.models.generate_content(
            model=model_id,
            contents=contents,
            config=config,
        )
    except Exception as e:
        print(f"Error: API call failed: {e}")
        sys.exit(1)

    # Zapisz wynik
    OUTPUT_DIR.mkdir(parents=True, exist_ok=True)

    if not output_path:
        timestamp = datetime.now().strftime("%Y-%m-%d_%H%M%S")
        slug = prompt[:40].strip().replace(" ", "-").lower()
        slug = "".join(c for c in slug if c.isalnum() or c in "-_")
        output_path = str(OUTPUT_DIR / f"{timestamp}_{slug}.png")

    saved_files = []
    text_response = []

    for part in response.parts:
        if part.text is not None:
            text_response.append(part.text)
        elif part.inline_data is not None:
            if saved_files:
                base, ext = os.path.splitext(output_path)
                current_path = f"{base}_{len(saved_files) + 1}{ext}"
            else:
                current_path = output_path

            image_bytes = part.inline_data.data
            with open(current_path, "wb") as f:
                f.write(image_bytes)
            saved_files.append(current_path)
            print(f"Zapisano: {current_path}")

    if text_response:
        print(f"\nModel response: {' '.join(text_response)}")

    if not saved_files:
        print("Error: Model nie zwrócił żadnych obrazów.")
        print(f"Response: {response}")
        sys.exit(1)

    return saved_files[0]


def main():
    parser = argparse.ArgumentParser(
        description="Nano Banana - Gemini Image Generator",
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
Przykłady:
  %(prog)s "futurystyczny baner LinkedIn z robotem AI"
  %(prog)s --model flash2 --ratio 16:9 --size 2K "futurystyczny baner"
  %(prog)s --model pro --ratio 4:5 --size 2K "elegant minimalist logo"
  %(prog)s --model flash2 --ratio 1:4 "tall infographic layout"
  %(prog)s --ref style1.png --ref style2.png "baner w tym stylu"
        """,
    )
    parser.add_argument("prompt", help="Opis grafiki do wygenerowania")
    parser.add_argument(
        "--model", "-m",
        choices=list(MODELS.keys()),
        default="flash2",
        help="Model: flash (szybki, 1K), flash2 (szybki+jakość, 4K), pro (najwyższa jakość, 4K) [default: flash2]",
    )
    parser.add_argument(
        "--ratio", "-r",
        default="1:1",
        choices=sorted(ALL_RATIOS),
        help="Aspect ratio. Extended (1:4, 4:1, 1:8, 8:1) tylko flash2 [default: 1:1]",
    )
    parser.add_argument(
        "--size", "-s",
        choices=VALID_SIZES,
        default=None,
        help="Rozmiar: 0.5K, 1K, 2K, 4K (flash2/pro). Flash2 default: 1K, Pro default: 2K",
    )
    parser.add_argument(
        "--ref",
        action="append",
        dest="references",
        metavar="IMAGE",
        help="Reference image(s) dla utrzymania stylu (można użyć wielokrotnie)",
    )
    parser.add_argument(
        "--output", "-o",
        default=None,
        help="Ścieżka wyjściowa [default: auto w output/grafiki/]",
    )

    args = parser.parse_args()

    result = generate_image(
        prompt=args.prompt,
        model=args.model,
        aspect_ratio=args.ratio,
        image_size=args.size,
        reference_images=args.references,
        output_path=args.output,
    )

    print(f"\nGotowe: {result}")


if __name__ == "__main__":
    main()
```

## Użycie z terminala

```bash
# Podstawowe
python3 nano_banana.py "futurystyczny baner LinkedIn z robotem AI"

# Z parametrami
python3 nano_banana.py --model pro --ratio 4:5 --size 2K "minimalistyczna grafika tech"

# Z reference images (zachowanie stylu)
python3 nano_banana.py --ref styl.png "nowa grafika w tym samym stylu"

# Infografika (extended ratio, tylko flash2)
python3 nano_banana.py --model flash2 --ratio 1:4 "timeline rozwoju AI w 2025"
```

## Konfiguracja API Key

Skrypt szuka klucza w kolejności:

1. **Zmienna środowiskowa:** `export GEMINI_API_KEY=twoj_klucz`
2. **Plik .env** w tym samym folderze co skrypt: `GEMINI_API_KEY=twoj_klucz`
3. **macOS Keychain** (opcjonalnie, wymaga `pip install keyring`)

API Key pobierasz z [Google AI Studio](https://aistudio.google.com/apikey).
