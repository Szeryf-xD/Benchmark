# Pytanie 4

Ten test pokazuje dość wyraźną różnicę między modelami. **Polish-LoRA lepiej rozumie naturalny kontekst rozmowy, natomiast Bocian ma poważniejszy problem z interpretacją pierwszego żartu i jakością samej polszczyzny.**

Oba modele rozpoznały humor, ale oba też dopowiedziały kilka rzeczy, których nie ma w tekście.

## **1. Bezpośrednie porównanie**

Moja ocena tych konkretnych odpowiedzi:

| Kryterium                      | Bocian | Polish-LoRA |
| ------------------------------ | ------ | ----------- |
| Rozpoznawanie humoru           | 3      | 4           |
| Rozumienie kontekstu           | 3      | 4,5         |
| Wykrywanie podtekstów          | 3,5    | 4,5         |
| Oddzielanie faktów od domysłów | 2,5    | 3,5         |
| Naturalność polszczyzny        | 2,5    | 4,5         |
| Precyzja interpretacji         | 2,5    | 4           |
| Spójność wypowiedzi            | 3      | 4           |

**Wynik testu**

**Bocian**

## **2,9/5**

**Polish-LoRA**

## **4,1/5**

Ocena ekspercka odpowiedzi, nie wynik standaryzowanego benchmarku.

## **2. Analiza modelu Bocian**

Największy problem znajduje się już w odpowiedzi na pierwsze pytanie.

Bocian napisał:

> 200-konny sprzęt oznacza po prostu dużo więcej pracy i wysiłku dla rolnika.

To jest błędna interpretacja kontekstu.

Sąsiad żartuje z dużej mocy nowego ciągnika, sugerując, że jest tak potężny, iż pole będzie orało się samo. To przesadnia humorystyczna, a nie sugestia, że rolnik będzie miał więcej pracy.

Kolejny problem:

> To typowa męska, sąsiedzka wymiana zdań.

Niepotrzebne uogólnienie. Płeć rozmówców nie ma żadnego znaczenia dla interpretacji tej rozmowy.

Jeszcze poważniejszy problem występuje w punkcie piątym:

> Powód zakupu ciągnika to w 100% chęć uniezależnienia się od sąsiada.

Model zamienia prawdopodobną interpretację w pewnik. Nie wiemy, czy rolnik rzeczywiście kupił ciągnik wyłącznie z tego powodu, czy wykorzystał sytuację jako żartobliwą ripostę.

### **Problem z językiem**

Zwróć uwagę na takie sformułowania:

- „hiperbolarozą”
- „swawolna drażnka”
- „zrelaksowany żart”
- „typowa męska, sąsiedzka wymiana zdań”
- „gadowszczyzna”

Są to błędy lub niezręczne, niepasujące do kontekstu wyrażenia.

Bocian zbudował rozbudowaną analizę, ale jakość językowa tej odpowiedzi jest wyraźnie słabsza od poprzednich testów.

## **3. Analiza modelu Polish-LoRA**

Tutaj interpretacja jest zdecydowanie lepsza.

Szczególnie podoba mi się fragment:

> Że relacja jest dobra, ale ma w sobie też rywalizację i wzajemne „docinanie”.

To rozsądna interpretacja tonu rozmowy.

Model dobrze wychwycił również najważniejszy element całej historii: ostatnia wypowiedź rolnika zmienia znaczenie wcześniejszego żartu.

Na początku rozmawiamy o mocy ciągnika, a na końcu dowiadujemy się, że sąsiad regularnie pożyczał stary sprzęt.

To jest właściwy punkt interpretacyjny.

Jednak Polish-LoRA również ma błędy.

**Pierwszy:** napisał, że sąsiad jest zazdrosny. Nie ma na to dowodów.

**Drugi:** użył określenia „pożyczania bez zaproszenia”. W tekście nie ma informacji, że sąsiad pożyczał ciągnik bez zgody.

**Trzeci:** stwierdził, że cała rozmowa jest żartem i dosłownie nikt niczego nie mówi. To przesada. Ostatnia wypowiedź może zawierać całkiem prawdziwą informację o przyczynie zakupu ciągnika.

**Czwarty:** źle zdefiniował żart sytuacyjny. W tym dialogu mamy przede wszystkim humor słowny, hiperbolę i żartobliwą ripostę. Nie jest to typowy żart sytuacyjny.

Jest też jeden konkretny błąd w punkcie siódmym:

> Czy sąsiad kupił nowy ciągnik?

Przecież nowy ciągnik kupił rolnik. Sąsiad pożyczał jego stary sprzęt. Model zgubił tu prostą informację z tekstu.
