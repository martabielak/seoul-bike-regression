# Predykcja liczby wypożyczeń rowerów miejskich

**Advanced Data Mining**  
Autorzy: Marta Bielak, Marta Haratyk

## Cel projektu

Celem projektu jest porównanie czterech metryk regresji: MAE, MSE, RMSE i R², na podstawie predykcji dwóch modeli. Analizujemy również wpływ pojedynczego dużego błędu na wartości metryk i omawiamy ich praktyczne zastosowania. Projekt nie obejmuje optymalizacji hiperparametrów.

## Dane

Wykorzystano zbiór [Seoul Bike Sharing Demand](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand) z UCI Machine Learning Repository (DOI: 10.24432/C5F62R, licencja CC BY 4.0).

- Okres danych: 01.12.2017–30.11.2018.
- 8760 obserwacji godzinowych i 14 kolumn.
- Brak brakujących wartości i pełnych duplikatów.
- Usunięto 295 godzin niedziałania systemu (`Functioning Day = No`).
- Zmienna objaśniana: `Rented Bike Count`.
- Cechy wejściowe: godzina, temperatura, wilgotność, prędkość wiatru, opady deszczu, opady śniegu i miesiąc.

## Metodologia

Po filtrowaniu pozostało 8465 obserwacji. Dane podzielono chronologicznie:

| Zbiór | Liczba obserwacji | Udział |
| --- | ---: | ---: |
| Treningowy | 6772 | 80% |
| Testowy | 1693 | 20% |

Zastosowano regresję liniową (`LinearRegression`) oraz las losowy (`RandomForestRegressor`, `n_estimators=100`, `random_state=42`). Modele uczono na tym samym zbiorze treningowym, a predykcje wygenerowano na identycznych obserwacjach testowych. Nie stosowano skalowania ani strojenia parametrów. Predykcje zachowano bez zaokrąglania i obcinania wartości ujemnych.

## Struktura projektu

```text
seoul-bike-regression/
├── data/
│   └── SeoulBikeData.csv
├── figures/
│   ├── target_distribution.png
│   ├── rentals_by_hour.png
│   └── predictions_comparison.png
├── 01_models.ipynb
├── 02_evaluation.ipynb  # do przygotowania
├── predictions.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Uruchomienie

Zalecana wersja: Python 3.11 lub 3.12.

Po sklonowaniu repozytorium i przejściu do jego katalogu:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Jeżeli pliku `data/SeoulBikeData.csv` nie ma w repozytorium, należy pobrać go ze strony UCI i umieścić w folderze `data/`.

Otworzyć notebook `01_models.ipynb` w VS Code lub JupyterLab, wybrać kernel środowiska `.venv` i uruchomić wszystkie komórki. Notebook zapisuje wykresy w folderze `figures/` oraz plik `predictions.csv`.

Notebook `02_evaluation.ipynb`, po jego przygotowaniu, będzie można uruchomić niezależnie, korzystając z gotowego pliku `predictions.csv`.

## Format predykcji

| Kolumna | Opis |
| --- | --- |
| `datetime` | Data i godzina obserwacji |
| `y_true` | Rzeczywista liczba wypożyczeń |
| `pred_linear` | Predykcja regresji liniowej |
| `pred_rf` | Predykcja lasu losowego |

Plik zawiera 1693 obserwacje testowe.

## Wstępne wyniki

Na zbiorze treningowym średnia liczba wypożyczeń wynosi 687,55, a mediana 444. Największą średnią liczbę wypożyczeń odnotowano o godzinie 18:00, najmniejszą o 4:00.

Na wykresie pierwszych 72 obserwacji testowych las losowy lepiej odwzorowuje dobowe zmiany popytu niż regresja liniowa, choć również niedoszacowuje niektóre szczyty. Regresja liniowa wygenerowała 12 ujemnych predykcji na całym teście, a las losowy żadnej.

Ostateczne porównanie jakości modeli wymaga obliczenia MAE, MSE, RMSE i R² na wszystkich obserwacjach testowych. Ograniczenia projektu obejmują pojedynczy podział czasowy oraz wykorzystanie rzeczywistych pomiarów pogody zamiast prognoz.

## Podział pracy

- **Marta Bielak:** przygotowanie danych, EDA, trening modeli, eksport predykcji, wykresy oraz slajdy 1–4.
- **Marta Haratyk:** obliczenie i porównanie metryk, eksperyment syntetyczny z dużym błędem, interpretacja wyników oraz slajdy 5–8.

## Status

Część modelowa została wykonana. Ewaluacja metryk i końcowe wnioski zostaną uzupełnione w drugiej części projektu.
