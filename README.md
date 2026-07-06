# Zadanie 4 - Wizualizacja rynku koncertów muzycznych w Polsce

Zestaw interaktywnych wykresów w **plotly** dla syntetycznego zbioru danych o koncertach w Polsce.
Cały notebook `zad4.ipynb` sam generuje dane (`koncerty_polska.csv`, `seed=42`) i buduje wykresy:
słupkowy, liniowe (szereg czasowy), histogram + boxplot, scatter, mapę oraz kompozycję 2x2.

## Uruchomienie

Zależności zarządzane przez [uv](https://docs.astral.sh/uv/):

```bash
uv sync            # instaluje zależności do .venv
```

Następnie w VS Code / Jupyter wybierz kernel z tego projektu (`.venv`) i uruchom `zad4.ipynb`.

## Zależności

- **Runtime:** pandas, numpy, plotly
- **Dev (uruchamianie notebooka):** ipykernel, nbconvert
