# Predykcja liczby wypożyczeń rowerów miejskich

**Advanced Data Mining**  
Autorzy: Marta Bielak, Marta Haratyk

## Cel projektu

Celem projektu jest porównanie czterech metryk regresji: MAE, MSE, RMSE i R², na podstawie predykcji dwóch modeli: regresji liniowej oraz lasu losowego. Dodatkowo przeprowadzono eksperyment syntetyczny, który pokazuje wpływ pojedynczego dużego błędu na ocenę predykcji. Omówiono interpretację, ograniczenia i praktyczne zastosowania poszczególnych metryk.

Projekt koncentruje się na ocenie jakości predykcji, a nie na optymalizacji hiperparametrów.

## Dane

Wykorzystano zbiór [Seoul Bike Sharing Demand](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand) z UCI Machine Learning Repository (DOI: 10.24432/C5F62R, licencja CC BY 4.0).

- Okres danych: 01.12.2017–30.11.2018.
- 8760 obserwacji godzinowych i 14 kolumn.
- Brak brakujących wartości i pełnych duplikatów.
- Usunięto 295 godzin niedziałania systemu (`Functioning Day = No`), ponieważ analizowany jest popyt podczas działania wypożyczalni.
- Zmienna objaśniana: `Rented Bike Count`.
- Cechy wejściowe: godzina, temperatura, wilgotność, prędkość wiatru, opady deszczu, opady śniegu i miesiąc.

## Metodologia

Po filtrowaniu pozostało 8465 obserwacji. Dane uporządkowano i podzielono chronologicznie:

| Zbiór | Liczba obserwacji | Udział |
| --- | ---: | ---: |
| Treningowy | 6772 | 80% |
| Testowy | 1693 | 20% |

Zastosowano dwa modele:

- **Linear Regression** (`LinearRegression`) – model liniowy.
- **Random Forest** (`RandomForestRegressor`, `n_estimators=100`, `random_state=42`) – model zespołowy umożliwiający odwzorowanie zależności nieliniowych.

Modele uczono na tym samym zbiorze treningowym, a predykcje wygenerowano dla identycznych obserwacji testowych. Nie stosowano skalowania ani strojenia parametrów. Predykcje zachowano bez zaokrąglania i obcinania wartości ujemnych.

## Struktura projektu

```text
seoul-bike-regression/
├── data/
│   └── SeoulBikeData.csv
├── figures/
│   ├── target_distribution.png
│   ├── rentals_by_hour.png
│   ├── predictions_comparison.png
│   ├── metrics_comparison.png
│   ├── synthetic_errors.png
│   └── synthetic_metrics_comparison.png
├── 01_models.ipynb
├── 02_evaluation.ipynb
├── predictions.csv
├── evaluation_results.csv
├── synthetic_experiment.csv
├── requirements.txt
├── .gitignore
└── README.md
```

Struktura przedstawia docelowy stan po uruchomieniu obu notebooków.

## Uruchomienie

Zalecana wersja: Python 3.11 lub 3.12. Po sklonowaniu repozytorium i przejściu do jego katalogu należy utworzyć środowisko wirtualne (przykład dla macOS i Pythona 3.12):

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Jeżeli pliku `data/SeoulBikeData.csv` nie ma w repozytorium, należy pobrać go ze strony UCI i umieścić w folderze `data/`.

W VS Code lub JupyterLab należy wybrać kernel środowiska `.venv` i uruchomić wszystkie komórki notebooków w następującej kolejności:

1. `01_models.ipynb` – przygotowanie danych, EDA, trening modeli, eksport `predictions.csv` oraz trzech wykresów.
2. `02_evaluation.ipynb` – obliczenie metryk, eksperyment syntetyczny, zapis tabel `evaluation_results.csv` i `synthetic_experiment.csv` oraz trzech kolejnych wykresów.

Drugi notebook można uruchomić niezależnie, jeżeli dostępny jest już plik `predictions.csv`. Wszystkie wykresy zapisywane są w folderze `figures/`.

## Format predykcji

| Kolumna | Opis |
| --- | --- |
| `datetime` | Data i godzina obserwacji |
| `y_true` | Rzeczywista liczba wypożyczeń |
| `pred_linear` | Predykcja regresji liniowej |
| `pred_rf` | Predykcja lasu losowego |

Plik `predictions.csv` zawiera 1693 obserwacje testowe.

## Analiza eksploracyjna danych (EDA)

Na zbiorze treningowym średnia liczba wypożyczeń wynosi 687,55, a mediana 444. Rozkład jest prawostronnie asymetryczny. Największą średnią liczbę wypożyczeń odnotowano o godzinie 18:00, najmniejszą o 4:00. Widoczne są poranny i popołudniowy szczyt zapotrzebowania.

![Rozkład liczby wypożyczeń](figures/target_distribution.png)

![Średnia liczba wypożyczeń według godziny](figures/rentals_by_hour.png)

## Porównanie predykcji

Na wykresie pierwszych 72 obserwacji testowych las losowy lepiej odwzorowuje dobowe zmiany popytu niż regresja liniowa, choć również niedoszacowuje niektóre szczyty. Regresja liniowa wygenerowała 12 ujemnych predykcji na całym zbiorze testowym, a las losowy żadnej.

![Porównanie wartości rzeczywistych i predykcji](figures/predictions_comparison.png)

## Wyniki ewaluacji modeli

Wszystkie metryki obliczono na pełnym zbiorze testowym (1693 obserwacje). Pogrubiono korzystniejsze wyniki.

| Metryka | Linear Regression | Random Forest |
| --- | ---: | ---: |
| MAE | 339,2758 | **246,1728** |
| MSE | 240864,9754 | **119163,5142** |
| RMSE | 490,7800 | **345,2007** |
| R² | 0,3294 | **0,6682** |

Random Forest uzyskał lepsze wyniki według wszystkich czterech metryk. Względem regresji liniowej MAE zmniejszył się o około 27,44%, MSE o 50,53%, a RMSE o 29,66%. Wynik R² wzrósł z 0,3294 do 0,6682.

![Porównanie MAE i RMSE modeli](figures/metrics_comparison.png)

## Eksperyment syntetyczny – wpływ dużych błędów

Porównano dwa warianty predykcji dla tych samych czterech wartości rzeczywistych:

| Wartości rzeczywiste | 100 | 200 | 300 | 400 |
| --- | ---: | ---: | ---: | ---: |
| Wariant A | 100 | 200 | 300 | 480 |
| Wariant B | 130 | 230 | 330 | 430 |

Wariant A popełnia jeden duży błąd (80), a wariant B cztery mniejsze błędy (po 30).

| Metryka | Wariant A | Wariant B | Lepszy wariant |
| --- | ---: | ---: | --- |
| MAE | 20 | 30 | A |
| MSE | 1600 | 900 | B |
| RMSE | 40 | 30 | B |
| R² | 0,872 | 0,928 | B |

![Błędy bezwzględne w eksperymencie syntetycznym](figures/synthetic_errors.png)

![Porównanie metryk w eksperymencie syntetycznym](figures/synthetic_metrics_comparison.png)

Eksperyment pokazuje, że wybór metryki może zmienić ranking predykcji. MAE preferuje wariant A ze względu na mniejszy średni błąd bezwzględny, natomiast MSE i RMSE silniej karzą duże błędy i preferują wariant B. R² również wskazuje wariant B. Na identycznym zbiorze o niezerowej wariancji zmiennej objaśnianej MSE, RMSE i R² zawsze dają ten sam ranking modeli.

## Interpretacja i zastosowanie metryk

| Metryka | Jednostka | Zastosowanie |
| --- | --- | --- |
| MAE | liczba rowerów | Intuicyjna interpretacja średniej wielkości błędu; liniowa kara za błędy. |
| MSE | liczba rowerów² | Kwadratowa kara za duże błędy, m.in. jako funkcja straty. |
| RMSE | liczba rowerów | Silniejsze uwzględnienie dużych błędów przy zachowaniu jednostki zmiennej objaśnianej. |
| R² | bez jednostki | Ocena jakości predykcji względem odniesienia do średniej wartości rzeczywistych; może być ujemne. |

Dla wypożyczalni rowerów MAE pozwala określić średnią bezwzględną wielkość pomyłki, natomiast RMSE jest przydatne, gdy duże odchylenia od rzeczywistego popytu mają szczególne znaczenie. R² uzupełnia ocenę o względną jakość dopasowania, ale nie informuje bezpośrednio o liczbie rowerów, o jaką myli się model.

## Wnioski i ograniczenia

- Random Forest okazał się lepszy od regresji liniowej na analizowanym zbiorze testowym według wszystkich czterech metryk.
- Eksperyment syntetyczny wykazał, że MAE może prowadzić do innego rankingu predykcji niż MSE, RMSE i R².
- Nie istnieje jedna uniwersalnie najlepsza metryka regresji. Wybór powinien zależeć od celu analizy i kosztu błędów.
- Ograniczenia projektu obejmują jeden rok danych, pojedynczy podział chronologiczny, ograniczoną liczbę cech, brak strojenia hiperparametrów oraz wykorzystanie rzeczywistych pomiarów pogody zamiast prognoz. Wyniki nie stanowią potwierdzenia jakości prognoz w innych okresach lub warunkach.

## Podział pracy

- **Marta Bielak:** przygotowanie repozytorium i danych, EDA, trening modeli, eksport predykcji, ewaluacja metryk, eksperyment syntetyczny, wykresy, tabele, wnioski oraz dokumentacja projektu.
- **Marta Haratyk:** przygotowanie kompletnej prezentacji na podstawie notebooków i wyników, opracowanie teorii oraz interpretacji metryk na slajdach, przedstawienie metodologii, eksperymentu i wniosków.

## Status

Część programistyczna i badawcza została zakończona. Oba notebooki zawierają kod, wyniki, wykresy i interpretację. Do wykonania pozostaje przygotowanie i wspólna weryfikacja prezentacji.
