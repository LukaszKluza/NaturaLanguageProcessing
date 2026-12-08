# Karta systemu: ekstrakcja encji nazwanych do anonimizacji tekstów

## System

- Wybrane podejście: **model NER**
- Model: `pczarnik/herbert-base-ner` (Hugging Face). Jest to HerBERT (`allegro/herbert-base-cased`) dostrojony do NER na polskiej części zbioru WikiANN.
- Wywołanie: `transformers.pipeline("ner", aggregation_strategy="simple")`.
- Wersja / kwantyzacja: pełna precyzja (FP32).
- Licencja: model bazowy HerBERT: CC BY 4.0
- Próg pewności: **niski (0.3–0.5)**. W anonimizacji pominięcie encji jest najdroższym błędem, a wysoki próg obniża recall. Na TEST próg 0.5 (wybrany na DEV) nie odrzuca żadnej predykcji (coverage = 1.0), więc poniższe wyniki są takie same jak bez progu.
- Format zwracanych encji:

```json
{"text": "Olga Tokarczuk", "label": "PER", "start": 0, "end": 14, "score": 0.99}
```

## Zadanie

- Rozpoznawane klasy:

  - `PER`: imię i nazwisko konkretnej osoby;
  - `ORG`: nazwa własna instytucji, firmy, uczelni, urzędu, także w formie skrótu;
  - `LOC`: nazwa własna miejsca (miasto, kraj, region).
- Wytyczne adnotacji:

  - encje są płaskie: bez zagnieżdżeń i bez nakładania się zakresów;
  - encję oznaczamy w formie występującej w tekście, bez sprowadzania do mianownika (`Jana Kowalskiego`);
  - określenia rodzajowe przed nazwą (*firma*, *fundacja*, *zespół*) nie należą do encji, chyba że są częścią oficjalnej nazwy (`Bank Pekao`, `Grupa Azoty`);
  - miejscowość należy do `ORG`, gdy jest częścią oficjalnej nazwy (`Muzeum Narodowe w Krakowie`). Gdy wskazuje tylko siedzibę, tworzy osobną encję `LOC` (`AGH` + `Krakowie`);
  - stanowisko lub tytuł nie należy do `PER` (`Prezydent Warszawy Rafał Trzaskowski`: `Warszawy` jako `LOC`, `Rafał Trzaskowski` jako `PER`);
  - nazwa geograficzna wewnątrz nazwy instytucji nie jest dodatkowo oznaczana jako `LOC` (`Politechnika Gdańska`, `Orange Polska`).
- Konwencja zakresów: `text[start:end]`. `start` to indeks pierwszego znaku encji, a `end` to indeks pierwszego znaku po encji (wyłączny).

## Dane

Zbiór referencyjny: 30 ręcznie oznaczonych polskich zdań, 77 encji. Podział stały: `doc_id % 3 == 0` to DEV, pozostałe to TEST.

| część | dokumenty | encje | ORG | PER | LOC | encje / dok. |
| -------- | --------: | ----: | --: | --: | --: | -----------: |
| DEV      |        10 |    25 |  12 |   7 |   6 |          2.5 |
| TEST     |        20 |    52 |  22 |  13 |  17 |          2.6 |

Audyt zbioru (zgodność `text[start:end]`, kolejność i zakres indeksów, poprawność etykiet, duplikaty, nakładanie się zakresów) nie wykazał błędów.

## Ewaluacja (na TEST)

| metryka            | precision | recall |    F1 |
| ------------------ | --------: | -----: | ----: |
| exact span match   |     0.980 |  0.923 | 0.950 |
| relaxed span match |     1.000 |  0.942 | 0.970 |

- 95% przedział ufności exact F1: [0.898, 0.990].
- F1 per klasa (exact): `PER` 1.000, `ORG` 0.878, `LOC` 1.000.
- Błędy granic: 1.
- Wpływ progu pewności (DEV+TEST): precision rośnie z 0.973 (0.00) do 1.000 (0.70), recall spada z 0.948 do 0.883 (0.90) i 0.610 (0.99). Dlatego system działa z niskim progiem.

Porównanie z alternatywami na TEST:

| system                      |       exact F1 |         recall |         PER F1 |         ms/dok |
| --------------------------- | -------------: | -------------: | -------------: | -------------: |
| reguły + słownik            |           0.77 |           0.71 |           0.86 |           0.17 |
| **HerBERT (wybrany)** | **0.95** | **0.92** | **1.00** | **29.8** |
| spaCy                       |           0.96 |           0.94 |           0.92 |            9.3 |
| LLM                         |           0.84 |           0.75 |           0.92 |       13 104.8 |

spaCy ma nieco wyższe F1 ogółem, ale ucina nazwisko osoby (`Lee Jae` zamiast `Lee Jae-yong`).

## Koszt

- Średni czas: **29.8 ms na dokument.**
- Wymagania: Python, GPU nie jest wymagane, ale przyspiesza przetwarzanie dużych zbiorów.

## Błędy

Na podstawie analizy 12 błędnych przypadków (4 na system). HerBERT ma na TEST tylko 4 błędy, wszystkie w klasie `ORG`:

- `FN_MISSED` (3 z 4): pominięte anglojęzyczne nazwy firm: `Google`, `Samsung`, `OpenAI`;
- `BOUNDARY` (1 z 4): ucięta nazwa złożona z pospolitych słów (`Mimo` zamiast `Mimo Wszystko`).

Na DEV wystąpił też jeden `FP_SPURIOUS`: słowo `Prezydent` oznaczone jako `ORG`. Klasy `PER` i `LOC` na TEST są bezbłędne.

## Zastosowanie

- **Rekomendowane do:** anonimizacji polskich tekstów, przede wszystkim maskowania danych osobowych (`PER`) i lokalizacji. W tym zadaniu pominięcie encji jest znacznie droższe niż nadmiarowe maskowanie.
- **Inne podejście wybrać, gdy:**
  - liczy się przepustowość przy znanym, zamkniętym zbiorze nazw: reguły + słownik (0.17 ms/dok);
  - schemat encji często się zmienia albo potrzebne są klasy spoza `PER`/`ORG`/`LOC` (np. numery PESEL, adresy, daty): LLM z odpowiedzią JSON albo dodatkowe reguły (wyrażenia regularne dla identyfikatorów);
  - kluczowa jest kompletność anonimizacji `ORG`: HerBERT należy uzupełnić słownikiem nazw firm lub drugim modelem łącząc wyniki sumą zbiorów.

## Ograniczenia

- **Zbiór:**
  - tylko 20 dokumentów i 52 encje w TEST, więc przedział ufności exact F1 ma szerokość ok. 0.09;
  - zdania są krótkie, jednozdaniowe i o powtarzalnej budowie;
  - dotyczą znanych osób i instytucji, które model najpewniej widział podczas uczenia (WikiANN / Wikipedia), więc wyniki są prawdopodobnie zawyżone względem tekstów prasowych, urzędowych czy medycznych z nieznanymi nazwami.
- **Metryki:**
  - exact F1 karze błąd granic podwójnie (FP + FN), a relaxed F1 uznaje częściowe dopasowanie za trafienie, choć w anonimizacji częściowe zamaskowanie oznacza wyciek danych;
  - metryki micro są zdominowane przez najliczniejszą klasę (`ORG`);
  - wynik `score` modelu nie jest skalibrowaną miarą pewności.
- **System:**
  - słabo rozpoznaje anglojęzyczne nazwy firm i nazwy złożone z pospolitych słów;
  - adnotacje WikiANN, na których uczono model, są generowane automatycznie i zawierają szum;
  - model rozpoznaje tylko 3 klasy i nie wykrywa innych danych osobowych (numery identyfikacyjne, adresy, telefony);
  - granica „część nazwy organizacji czy siedziba” (`AGH w Krakowie`) jest niejednoznaczna nawet w wytycznych.
