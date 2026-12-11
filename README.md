# 🐿️ Podstawy przetwarzania obrazu

> Zestaw ćwiczeń z OpenCV i NumPy — od prostych filtrów konwolucyjnych po detekcję krawędzi i segmentację obiektu.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2.x-013243?logo=numpy&logoColor=white)

---

## 🧰 Projekty

### Filtracja i konwolucja

| Projekt | Co robi |
|:--|:--|
| [`filtr_gaussa.py`](filtr_gaussa.py) | Wygładza obraz filtrem Gaussa i redukuje drobny szum. |
| [`filtr_konwolucji.py`](filtr_konwolucji.py) | Pokazuje ręcznie skonfigurowaną konwolucję z **paddingiem 0** i **stride 2**, wyostrzając obraz. |
| [`filtr_laplace.py`](filtr_laplace.py) | Konwertuje obraz do skali szarości i wykrywa krawędzie filtrem Laplace'a. |
| [`filtr_sobel_x.py`](filtr_sobel_x.py) | Wykrywa zmiany jasności w osi poziomej, czyli głównie krawędzie pionowe. |
| [`filtr_sobel_y.py`](filtr_sobel_y.py) | Wykrywa zmiany jasności w osi pionowej, czyli głównie krawędzie poziome. |
| [`filtr_wyostrzajacy.py`](filtr_wyostrzajacy.py) | Wzmacnia szczegóły i kontury obrazu filtrem wyostrzającym 3 × 3. |
| [`filtr_wspolny.py`](filtr_wspolny.py) | Udostępnia wspólne funkcje: wczytywanie, konwolucję `valid`, zapis i podgląd obrazu. |

### Detekcja i analiza

| Projekt | Co robi |
|:--|:--|
| [`canny_edge_detection.py`](canny_edge_detection.py) | Generuje obraz testowy i porównuje źródło, skalę szarości oraz krawędzie Canny'ego. |
| [`probabilistyczna_transformacja_hougha.py`](probabilistyczna_transformacja_hougha.py) | Tworzy obraz z liniami, wykrywa krawędzie i zaznacza znalezione odcinki transformacją Hougha. |

### Segmentacja i kompilacja wyników

| Projekt | Co robi |
|:--|:--|
| [`grabcut_wiewiorka_czarne_tlo.py`](grabcut_wiewiorka_czarne_tlo.py) | Wydziela wiewiórkę metodą GrabCut i umieszcza ją na czarnym tle. |
| [`wszystkie_filtry_wiewior.py`](wszystkie_filtry_wiewior.py) | Uruchamia wszystkie filtry i detektory naraz i zapisuje każdy wynik jako osobny plik PNG. |

---

## ▶️ Uruchomienie

Zainstaluj wymagane biblioteki:

```bash
pip install opencv-python numpy
```

Uruchom dowolny skrypt:

```bash
python filtr_gaussa.py
```

Większość skryptów wykorzystuje obecnie ścieżkę do obrazu `C:\Users\anton\Downloads\wiewior.jpg`. Zmień wartości `input_path` i `output_path` na początku pliku przed uruchomieniem.

## 📁 Wyniki

- Skrypty demonstrujące filtry zapisują przetworzony obraz do wskazanej lokalizacji i wyświetlają wynik.
- `canny_edge_detection.py` tworzy `canny_edges_result.png`.
- `probabilistyczna_transformacja_hougha.py` tworzy `hough_lines_result.png`.
- `wszystkie_filtry_wiewior.py` zapisuje wszystkie wyniki do katalogu `wiewior_wyniki`.
