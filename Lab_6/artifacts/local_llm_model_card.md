# Karta modelu: `gemma3:4b`

## 1. Model

| pole | wartość |
|---|---|
| tag Ollamy | `gemma3:4b` (= `gemma3:4b-it-q4_K_M`) |
| rodzina | Gemma 3 |
| parametry | ok. 3.9 mld |
| kwantyzacja | Q4_K_M |
| tryb użycia | zero-shot, `temperature=0`, `seed=42`, `num_ctx=4096` |

## 2. Środowisko

| pole | wartość |
|---|---|
| system | Windows 10 (10.0.19045) |
| CPU | AMD Zen 3 (Family 25 Model 33), 6 rdzeni / 12 wątków, 3.7 GHz |
| RAM | 34.3 GB |
| GPU | NVIDIA GeForce RTX 3050, 8.6 GB VRAM |
| Ollama | 0.40.17 |

## 3. Pamięć i rozmiar

| miara | wartość |
|---|---:|
| rozmiar pliku | 3.35 GB |
| pamięć po załadowaniu (`/api/ps`, `num_ctx=4096`) | 2.88 GB (VRAM) |
| pamięć po załadowaniu (`num_ctx=8192`) | 3.04 GB |

## 4. Wydajność

| miara | mediana | min–max |
|---|---:|---:|
| cold start: `load_s` | 2.65 s | 2.63–2.66 s |
| cold start: TTFT | 2.72 s | 2.70–2.73 s |
| stan ciepły: TTFT | 0.052 s | 0.048–0.062 s |
| stan ciepły: tokeny/s (128 tokenów) | 60.2 | 59.5–61.5 |
| stan ciepły: czas odpowiedzi (128 tokenów) | 2.17 s | 2.13–2.20 s |
| klasyfikacja: czas na dokument | 0.23 s | — |

Przy cold starcie prawie cały TTFT to ładowanie wag. W stanie ciepłym TTFT wynosi ok. 0.05 s. Kolejne cold starty nie różnią się od pierwszego, bo pliki modelu były już w cache systemu.

## 5. Klasyfikacja zero-shot

| miara | wartość |
|---|---:|
| accuracy | 0.65 |
| macro-F1 | 0.623 (95% CI [0.525, 0.704]) |
| F1 negatywna / pozytywna | 0.833 / 0.667 |
| F1 niejednoznaczna / neutralna | 0.566 / 0.424 |
| odpowiedzi `INVALID` | 0% |

## 6. Wyjście strukturalne

| tryb | JSON OK | schemat OK | poprawne pola | poprawne rekordy |
|---|---:|---:|---:|---:|
| `free` | 0% | 0% | 0.00 | 0% |
| `json` | 100% | 100% | 0.72 | 50% |
| `schema` | 100% | 100% | 0.72 | 50% |

W trybie `free` model zawsze opakowuje JSON w blok markdown (błąd formatu). W trybach `json` i `schema` wyniki są identyczne, a pozostałe błędy to błędy treści.

## 7. Porównanie z alternatywami

| system | macro-F1 | ms/dok. | dysk | pamięć | poprawność formatu |
|---|---:|---:|---:|---:|---:|
| TF-IDF + Linear SVM | 0.775 | 0.11 | 3.64 MB | ok. 2 MB | nie dotyczy |
| **gemma3:4b Q4_K_M** | **0.623** | 225.5 | 3.35 GB | 2.88 GB | 100% |
| gemma3:4b Q8_0 | 0.607 | 254.2 | 4.99 GB | 4.52 GB | 100% |
| gemma3:1b Q4_K_M | 0.175 | 96.7 | 0.81 GB | 0.88 GB | 95% |

Porównanie z SVM nie jest symetryczne: SVM uczył się na 5 783 dokumentach treningowych, a LLM działa zero-shot.
Q4 i Q8 nie różnią się istotnie: przedziały ufności się pokrywają, zgodność predykcji wynosi 87%, a zmiany są zrównoważone (5 poprawna→błędna, 4 błędna→poprawna).

## 8. Dominujące błędy (z analizy 20 przypadków)

1. **Klasa neutralna**: rzeczowe teksty prasowe oceniane jako opinie (trafnie tylko 7/25; 9 jako `pozytywna`).
2. **Opinie mieszane**: sprowadzane do dominującej polaryzacji zamiast `niejednoznaczna`.
3. **Ekstrakcja, forma podstawowa**: model zwraca mianownik („Poznań”, „Polski Związek Narciarski”) zamiast formy z tekstu.
4. **Ekstrakcja, rola jako osoba**: „Prezes Orlenu” w polu `person`, choć w tekście nie ma nazwiska.
5. **Format bez wymuszenia**: JSON w bloku markdown, przez co parser go odrzuca.
6. **Niestabilność między kwantyzacjami**: Q4 i Q8 dają różne etykiety na 13% dokumentów.

## 9. Zastosowanie

- prototypy i zadania bez danych treningowych (zero-shot / few-shot);
- lokalna ekstrakcja informacji do JSON, wyłącznie z `format="json"` lub `format=IE_SCHEMA`;
- zadania zmienne lub otwarte, dla których nie opłaca się trenować osobnego modelu.

## 10. Ograniczenia

- Niższa jakość niż nadzorowany SVM w zamkniętej klasyfikacji (0.62 vs 0.77 macro-F1), przy koszcie ok. 2 000× większym czasowo i ok. 1 400× większym pamięciowo.
- Wymuszenie formatu gwarantuje składnię, ale nie poprawność treści (50% błędnych rekordów).
- Mała próbka (100 dokumentów, 6 przypadków IE), jedna rodzina modeli i jeden prompt: wyniki mają szeroką niepewność (szerokość CI ok. 0.18).

## 11. Uzasadnienie wyboru

`gemma3:4b` ma najwyższą jakość spośród testowanych lokalnych LLM-ów (macro-F1 0.623, 50% poprawnych rekordów, 0% odpowiedzi `INVALID`). Wersja Q8_0 nie daje istotnej poprawy, a kosztuje o 1.6 GB więcej pamięci i jest wolniejsza. Wersja `gemma3:1b` jest tańsza, ale dużo gorsza. Do zamkniętej klasyfikacji z dostępnymi danymi treningowymi lepszy pozostaje TF-IDF + Linear SVM.
