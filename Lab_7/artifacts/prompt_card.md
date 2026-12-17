# Karta promptu: `few_shot_1_per_class_json`

## Model i parametry
- Model: `gemma3:1b` (Q4_K_M, ~1B parametrów), Ollama 0.40.x
- Parametry generowania: `temperature = 0.0`, `seed = 42`, `num_ctx = 8192`, `num_predict = 128`

## Prompt
- ID: `few_shot_1_per_class_json`, wersja 1
- SHA-256: `0da35bf2ec2215bad368d9838277984a1f00339764775c7dd849ea0438f341c6`
- Konstrukcja: instrukcja i lista 4 klas po polsku, 1 przykład na klasę z części `train` (≤ 600 znaków, `random_state = 42`, identyfikatory w `artifacts/few_shot_examples.parquet`)
- Format odpowiedzi: JSON `{"label": "<pozytywna|negatywna|neutralna|niejednoznaczna>"}`, walidowany przez `jsonschema` i mapowany na `plus`, `minus`, `zero`, `amb`

## Zbiory ewaluacyjne
- `dev_set`: 80 przykładów z części `validation` PolEmo 2.0 (po 20 na klasę); na nim dokonano wszystkich porównań
- `final_set`: 80 przykładów z części `test` (po 20 na klasę); użyty tylko do oceny końcowej

## Wyniki na `dev_set` (macro-F1)
| Wariant | macro-F1 |
|---|---|
| zero-shot, minimalna instrukcja | 0.048 |
| zero-shot, lista klas | 0.412 |
| zero-shot, definicje klas | 0.393 |
| 1 przykład na klasę, etykieta | 0.414 |
| 2 przykłady na klasę, etykieta | 0.335 |
| **1 przykład na klasę, JSON (wybrany)** | **0.605** |

Różnica JSON − etykieta (1 przykład na klasę): Δ = +0.191, 95% CI [+0.073, +0.300].

## Stabilność
- Kolejność przykładów (2 na klasę): średnio 22.9% i maksymalnie 27.5% zmienionych predykcji między kolejnościami
- Temperatura 0.0: 2.5% zmienionych predykcji między powtórzeniami (std macro-F1 = 0.0005), bo Ollama nie jest w pełni deterministyczna
- Temperatura 0.7: 15% zmienionych predykcji (std = 0.0371) i brak zysku jakości (macro-F1 0.377 wobec 0.385)

## Błędy formatu
- Poprawny JSON: 100%, zgodność ze schematem: 100% (`dev_set`)

## Ocena końcowa na `final_set`
| | macro-F1 bazowy (zero-shot, minimalna) | macro-F1 wybrany | Δ | 95% CI Δ |
|---|---|---|---|---|
| `dev_set` | 0.0484 | 0.6046 | +0.5562 | [+0.440, +0.669] |
| `final_set` | 0.0962 | 0.6714 | +0.5753 | [+0.444, +0.695] |

F1 dla klas na `final_set` (wybrany prompt): plus 0.84, minus 0.72, zero 0.74, amb 0.38. Poprawa z `dev_set` utrzymała się na `final_set`.

## Obserwacje z 12 przypadków
- Błędy stabilne: opinie mieszane (`amb`) oceniane według dominującego wydźwięku, podwójna negacja, długie pozytywne historie z negatywnym wstępem, wstrzyknięcie instrukcji zapisane w formacie odpowiedzi JSON
- Błędy zależne od wariantu: granica `zero`/`amb` zmienia się z kolejnością przykładów; odporność na wstrzyknięcie instrukcji po angielsku zależy od wariantu promptu
- Poprawnie we wszystkich wariantach: nietypowa interpunkcja i bardzo krótki tekst („Polecam!”)

## Przeznaczenie
Wsadowa klasyfikacja wydźwięku polskich opinii (hotele, usługi medyczne) na 4 klasy, z automatyczną walidacją formatu.

## Ograniczenia
- Słaba klasa `amb` (F1 ≈ 0.38 na `final_set`)
- Podatność na wstrzyknięcie instrukcji w treści opinii
- Wrażliwość na kolejność przykładów i brak pełnej powtarzalności
- Ocena na małych, zbalansowanych zbiorach (80 przykładów) nie odzwierciedla naturalnego rozkładu klas

## Uzasadnienie wyboru
Najwyższe macro-F1 na `dev_set`, istotnie lepsze od tej samej wersji z etykietą i potwierdzone na `final_set`. Jako jedyny wariant radzi sobie z klasą `zero`. Format JSON daje 0% błędów formatu i łatwą walidację. Wyższy koszt (~0.16 s wobec ~0.10 s na zapytanie) jest akceptowalny.
