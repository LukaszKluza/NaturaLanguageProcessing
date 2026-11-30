# Karta modelu

## Model

- Finalny checkpoint: `allegro/herbert-base-cased`
- Typ architektury: BERT encoder (12 warstw, 12 głów uwagi, wymiar ukryty 768) z głowicą klasyfikacji sekwencji
- Liczba parametrów HerBERT: 124 445 956
- Alternatywny checkpoint: `distilbert/distilbert-base-multilingual-cased` (6 warstw, 12 głów uwagi, wymiar ukryty 768, słownik 119 547)
- Liczba parametrów DistilBERT: 134 734 080 (bazowy enkoder) / 135 327 748 (z głową klasyfikacyjną)
- Rozmiar wag bazowego DistilBERT: około 513,97 MB w FP32 i 256,98 MB w FP16

## Tokenizator

- Finalny tokenizator: `allegro/herbert-base-cased`
- Alternatywny tokenizator: `distilbert/distilbert-base-multilingual-cased`
- `MAX_LENGTH`: 512
- Padding: dynamiczny batch padding przez `DataCollatorWithPadding`
- Obcinanie: `truncation=True` z obcięciem końca sekwencji powyżej 512 tokenów
- Porównanie tokenizatorów przy `MAX_LENGTH = 512`:
  - DistilBERT: mediana 213,0, p90 = 407,3, 6,8% obciętych, 2,1541 tokena na słowo
  - HerBERT: mediana 145,0, p90 = 280,1, 0,8% obciętych, 1,4574 tokena na słowo
- Polski tokenizator HerBERT-a dzieli polskie słowa znacznie oszczędniej niż wielojęzyczny DistilBERT i niemal eliminuje zjawisko obcinania tekstów.

## Zadanie

Klasyfikacja sentymentu polskich opinii ze zbioru PolEmo 2.0 na cztery klasy:

- `amb` (niejednoznaczny)
- `minus` (negatywny)
- `plus` (pozytywny)
- `zero` (neutralny)

Mapowanie `label2id`:

- `amb -> 0`
- `minus -> 1`
- `plus -> 2`
- `zero -> 3`

Mapowanie `id2label` jest odwrotne (`0 -> amb`, `1 -> minus`, `2 -> plus`, `3 -> zero`).

## Dane

- Tryb danych: pełny zbiór treningowy (`TRAIN_LIMIT = None`, brak ograniczania próbki)
- Liczba `train`: 5783
- Liczba `validation`: 723
- Liczba `test`: 722
- Podział: zbiory `train`, `validation` i `test` pochodzą z tego samego podziału PolEmo 2.0 (`artifacts/polemo2_clean.parquet`)

## Trening

- Urządzenie: NVIDIA GeForce RTX 3050 (`cuda`) z precyzją `fp16=True`
- Batch size: 16
- Learning rate pełnego dostrajania: `2e-5`
- Learning rate zamrożonego enkodera: `1e-3`
- Liczba epok: 3
- `weight_decay`: 0.01
- `warmup_ratio`: 0.1
- Seed: 42
- Główna metryka: `macro-F1`
- Wariant finalny: pełne dostrajanie `allegro/herbert-base-cased` (124 445 956 parametrów trenowalnych)
- Wariant zamrożony (DistilBERT): trenowane wyłącznie `pre_classifier` i `classifier` (593 668 parametrów trenowalnych, tj. 0,44% wszystkich wag)

## Wyniki

### Porównanie na zbiorze walidacyjnym (`validation`, 723 dokumenty)

| model | trainable params | train_s | ms/doc | accuracy | macro-F1 | macro-F1 CI95 |
|---|---:|---:|---:|---:|---:|---|
| fine-tuned HerBERT | 124 445 956 | 1637.66 | 16.63 | 0.8783 | 0.8610 | [0.8352, 0.8855] |
| fine-tuned DistilBERT | 135 327 748 | 324.62 | 4.62 | 0.8326 | 0.8101 | [0.7851, 0.8389] |
| TF-IDF + Linear SVM | 200 004 | 2.15 | 0.15 | 0.8188 | 0.7842 | [0.7552, 0.8123] |
| frozen DistilBERT | 593 668 | 97.30 | 4.40 | 0.7441 | 0.6992 | [0.6651, 0.7315] |

Różnica `macro-F1` (HerBERT minus dostrojony DistilBERT) na walidacji wynosi **+0,0510** z 95% przedziałem ufności **[+0,0225, +0,0806]** (*paired bootstrap*), co potwierdza istotną statystycznie przewagę modelu polskiego.

### Wynik finalny na zbiorze testowym (`test`, 722 dokumenty — trening na `train + validation`)

| model | trainable params | train_s | ms/doc | accuracy | macro-F1 | macro-F1 CI95 |
|---|---:|---:|---:|---:|---:|---|
| TF-IDF + Linear SVM | 200 004 | 2.51 | 0.13 | 0.8310 | 0.7922 | [0.7600, 0.8238] |
| fine-tuned HerBERT | 124 445 956 | 777.90 | 6.44 | 0.9017 | 0.8822 | [0.8566, 0.9067] |

Wyniki F1 dla poszczególnych klas na zbiorze testowym (HerBERT vs SVM):

- `amb`: **0,6825** (vs 0,4667 dla SVM)
- `minus`: **0,9210** (vs 0,8612 dla SVM)
- `plus`: **0,9383** (vs 0,8628 dla SVM)
- `zero`: **0,9871** (vs 0,9782 dla SVM)

## Koszt

- Urządzenie: NVIDIA GeForce RTX 3050 (`cuda`)
- Czas treningu finalnego HerBERT-a na `train + validation` (3 epoki): **777,90 s** (~13 min)
- Czas inferencji finalnego HerBERT-a na zbiorze testowym: **6,44 ms/dokument**
- Czas treningu `TF-IDF + Linear SVM` na `train + validation`: **2,51 s** (CPU), czas inferencji: **0,13 ms/dokument**
- Pełny fine-tuning HerBERT-a wymaga GPU oraz ok. 50-krotnie wyższego czasu pojedynczej predykcji niż klasyczny model liniowy, ale daje ponad +0,0900 zysku `macro-F1` na zbiorze testowym (szczególnie w najtrudniejszej klasie `amb`).

## Błędy

Analizę przeprowadzono na 12 wylosowanych (`random_state=42`) błędnych predykcjach modelu HerBERT wytrenowanego wyłącznie na `train`:

- Dominują kategorie `MIXED_SENTIMENT`, `NEGATION` oraz `AMBIGUOUS_GOLD` (występujące również w długich kontekstach `LONG_CONTEXT`).
- Najczęstszym wzorcem pomyłek jest mylenie opinii niejednoznacznych (`amb`) z jednoznacznie negatywnymi (`minus`) lub pozytywnymi (`plus`) oraz odwrotnie.
- Błędy z kategorii `AMBIGUOUS_GOLD` oraz złożony `MIXED_SENTIMENT` prawdopodobnie nie ustąpią całkowicie po samym zwiększeniu rozmiaru modelu, ponieważ wynikają z subiektywności etykiet referencyjnych w korpusie.

## Zastosowanie

- **Kiedy użycie transformera jest uzasadnione:** Gdy kluczowa jest najwyższa jakość klasyfikacji polskiego tekstu i dostępne jest GPU.
- **Kiedy prostszy baseline (`TF-IDF + Linear SVM`) jest lepszym wyborem:** Gdy system działa wyłącznie na CPU, wymaga treningu w kilka sekund, minimalnego zużycia pamięci RAM oraz przy dużym ruchu produkcyjnym.

## Ograniczenia

- **Ograniczenia danych:** PolEmo 2.0 obejmuje określone domeny recenzji i zawiera niejednoznaczne etykiety (`AMBIGUOUS_GOLD`).
- **Ograniczenia eksperymentu:** Porównanie wariantów wykonano dla pojedynczego ziarna losowości (`SEED = 42`) i ustalonej liczby 3 epok bez uśredniania wariancji treningu dla różnych seedów.
- **Czego wyniki nie pozwalają stwierdzić:** Wyniki nie powtierdzają, że model transformerowy jest zawsze lepszy od SVM, jest to jedynie przepuszczenie dla tych przykładowych danych.