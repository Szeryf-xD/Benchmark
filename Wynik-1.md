# Pytanie 1 (Bocian vs Polish-Lora)
To jest ciekawy wynik. Oba modele dobrze radzą sobie z polszczyzną, ale różnią się sposobem interpretowania logiki zdania. Co ważniejsze, **Polish-LoRA zauważył szczegół, który Bocian pominął.**

## **1. Porównanie odpowiedzi**

| Kryterium                     | Bocian | Polish-LoRA |
| ----------------------------- | ------ | ----------- |
| Rozumienie języka             | 4/5    | 5/5         |
| Logika                        | 3/5    | 4/5         |
| Wykrywanie niejednoznaczności | 4/5    | 5/5         |
| Precyzja                      | 3/5    | 5/5         |
| Naturalność polszczyzny       | 4/5    | 5/5         |
| Struktura odpowiedzi          | 5/5    | 5/5         |

*To moja ocena jakości tych konkretnych odpowiedzi, a nie ogólny benchmark modeli.*

## **2. Najważniejsza różnica**

Bocian napisał:

> Jan nie złamał dosłownie swoich słów.

Polish-LoRA napisał:

> Skoro padało i Marek przyjechał samochodem, warunek „chyba że” był spełniony, więc Jan nie miał zostać w domu.

Tutaj pojawia się interesujący problem językowy.

Polish-LoRA przyjął, że „chyba że” oznacza wyjątek od reguły pozostania w domu. Bocian przyjął interpretację bardziej formalną: wyjątek oznacza, że nie wiemy, co Jan zrobi, gdy Marek przyjedzie.

**Moim zdaniem Bocian jest bliżej formalnej logiki**, ale Polish-LoRA lepiej wychwycił pragmatyczny sens wypowiedzi.

Jest jednak jeszcze jeden szczegół.

Polish-LoRA zauważył, że Marek miał przyjechać *po Jana*, a w opisie zdarzeń napisaliśmy tylko, że Marek przyjechał samochodem. To bardzo dobre wychwycenie różnicy między informacją a założeniem.

## **3. Co mnie zaskoczyło?**

Polish-LoRA lepiej rozpoznał różnicę między:

- kłamstwem,
- niedotrzymaniem deklaracji,
- zmianą zamiaru,
- nieprecyzyjnym sformułowaniem wypowiedzi.

To jest istotna umiejętność w rozumieniu języka naturalnego.

Bocian natomiast ma bardzo dobrą strukturę odpowiedzi, ale popełnia błąd w zdaniu:

> Skoro Marek przyjechał, a Jan został w domu, Jan po prostu skorzystał z luk w sformułowaniu swoich słów.

To już przypisywanie Janowi intencji, których nie udowodniono.

## **4. Mój werdykt**

**Bocian**

Dobra analiza formalna

Dobrze rozkłada zdanie na warunki, ale nieco zbyt pewnie przypisuje Janowi wykorzystanie luki.

**Polish-LoRA**

Lepsza analiza językowa

Lepiej wychwytuje niedopowiedzenia i różnice semantyczne. Ma też bardziej precyzyjne podejście do pojęcia kłamstwa.
