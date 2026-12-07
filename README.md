# Seoul Bike Regression — Advanced Data Mining

**Temat:** Predykcja liczby wypożyczeń rowerów miejskich – porównanie MAE, MSE, RMSE i R².

Cel: porównanie miar jakości regresji, nie maksymalizacja dokładności. Osoba 1 przygotowuje dane i modele, osoba 2 ocenia predykcje i wykonuje eksperyment syntetyczny.

## 1. Repozytorium i środowisko

Rozpakuj ZIP. Otwórz folder `seoul-bike-regression` w VS Code (File → Open Folder). Otwórz Terminal → New Terminal. Wszystkie polecenia wykonuj w głównym folderze projektu, tam gdzie jest `README.md`.

Na GitHub utwórz puste repozytorium `seoul-bike-regression` (Private, bez README, .gitignore i licencji), a następnie w Settings → Collaborators zaproś osobę 2. Repozytorium nie zostało utworzone automatycznie.

```bash
git init -b main
git add .
git commit -m "Initialize regression project"
git remote add origin https://github.com/TWOJ_LOGIN/seoul-bike-regression.git
git push -u origin main
```

Zastąp `TWOJ_LOGIN` swoim loginem. W razie prośby zaloguj się na GitHub. Jeśli Git nie zna autora commitów, ustaw `git config --global user.name "Twoje imię i nazwisko"` oraz `git config --global user.email "Twój e-mail GitHub"`.

Zalecane Python 3.11 lub 3.12. Na macOS/Linux:

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Na Windows PowerShell odpowiednik: `py -3.12 -m venv .venv`, następnie `.venv\Scripts\Activate.ps1` i te same polecenia pip. Jeśli aktywacja jest blokowana, można używać `.venv\Scripts\python.exe -m pip ...`.

## 2. Pobierz dane

Wejdź na https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand i wybierz Download. Rozpakuj pobrane archiwum. Umieść oryginalny `SeoulBikeData.csv` w `data/` (nie ZIP i nie wersję zmodyfikowaną przez Excel). Zbiór: 8760 godzinowych obserwacji przed filtrowaniem, 14 kolumn łącznie z targetem. Licencja CC BY 4.0, źródło UCI, DOI: https://doi.org/10.24432/C5F62R. Dane nie są dołączone do pakietu, ponieważ pobranie z UCI w środowisku testowym nie było możliwe.

## 3. Uruchom notebook

W VS Code zainstaluj rozszerzenia Python i Jupyter firmy Microsoft. Otwórz `01_models.ipynb`, wybierz Select Kernel → Python Environments → `.venv` i kliknij Run All. Alternatywnie po aktywacji środowiska uruchom `python -m jupyterlab` z głównego folderu i otwórz notebook w przeglądarce. Nie uruchamiaj go z folderu `data`.

Notebook realizuje kolejno: import, kontrolę jakości, filtrowanie godzin niedziałania, wybór siedmiu cech, chronologiczny podział 80/20, dwa wykresy EDA na treningu, trening regresji liniowej i lasu losowego (100 drzew), eksport predykcji. Nie stosuje losowego podziału, strojenia, skalowania ani walidacji krzyżowej.

Po wykonaniu sprawdź:
- Dane wejściowe mają 8760 wierszy i 14 kolumn (przed filtrowaniem).
- Ostatnia godzina treningu jest wcześniejsza od pierwszej godziny testu.
- Powstał `predictions.csv` z kolumnami `datetime,y_true,pred_linear,pred_rf` i liczbą wierszy równą wielkości testu.
- Powstały `figures/target_distribution.png` i `figures/rentals_by_hour.png`.
- Uzupełnij krótkie wnioski EDA w odpowiedniej komórce Markdown zgodnie z rzeczywistymi wynikami.
- Zapisz notebook (Cmd+S / Ctrl+S). Nie zmieniaj modeli po obejrzeniu wyników testowych. Surowe predykcje, także ewentualne wartości ujemne, pozostają bez zmian.

## 4. Prezentacja — slajdy osoby 1

1. **Temat i cel** — przewidywanie godzinowej liczby wypożyczeń; porównanie MAE, MSE, RMSE i R².
2. **Dane** — źródło UCI, liczba obserwacji przed i po filtrowaniu (odczytaj wynik), target, siedem cech (godzina, miesiąc, temperatura, wilgotność, wiatr, deszcz, śnieg). Wyjaśnij usunięcie godzin niedziałania.
3. **EDA** — wstaw oba wygenerowane wykresy PNG. Opisz rozkład targetu i godziny o najwyższym/najniższym średnim popycie na podstawie wyników notebooka.
4. **Metodologia** — schemat: CSV → filtrowanie → cechy liczbowe → chronologiczny podział 80/20 → dwa modele → predykcje → ocena przez osobę 2. Krótko wyjaśnij różnicę między regresją liniową a Random Forest; pokaż faktyczne liczebności treningu i testu. Nie przedstawiaj jeszcze rankingu modeli.

## 5. Przekazanie do osoby 2

```bash
git status
git add 01_models.ipynb README.md data/SeoulBikeData.csv predictions.csv figures/ requirements.txt
git commit -m "Add data exploration and regression predictions"
git push
```

Osoba 2 przyjmuje zaproszenie do repozytorium i pobiera je:

```bash
git clone https://github.com/TWOJ_LOGIN/seoul-bike-regression.git
cd seoul-bike-regression
git switch -c evaluation
```

Jeżeli ma już lokalną kopię: `git switch main`, `git pull`, a potem `git switch -c evaluation` (jeśli branch już istnieje: `git switch evaluation`). Tworzy `02_evaluation.ipynb` w głównym katalogu, korzysta z `pd.read_csv("predictions.csv")` i porównuje modele na tym samym teście. Nie musi ponownie trenować modeli. Po skończeniu: commit, `git push -u origin evaluation`, Pull Request do main. Slajdy 1–4 przekaż również osobie 2, która tworzy slajdy 5–8. Ustalcie jeden wspólny plik prezentacji.

## 6. Ograniczenia i czas

Jeden podział czasowy, brak strojenia, rzeczywiste pomiary pogody (nie prognozy), tylko godziny działania. Wyniki nie stanowią gotowej prognozy operacyjnej. Zgodnie z planem: około 3 h 15 min na osobę 1 wraz ze wspólną integracją; gotowy kod powinien skrócić samą implementację. Czas zależy od konfiguracji środowiska.
