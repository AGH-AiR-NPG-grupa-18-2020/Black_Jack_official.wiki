# Dane:

## Stałe:

#### 1. Talia Podstawowa

##### a. Uporządkowaną Talia podstawowa (Lista podwójnych krotek (wartość, figura, kolor)

#### 2. Oprawa graficzna

#### 3. Zapisy stanów gier

#### 4. Zapisy statystyk

##### a. Gra na czas

##### b. Poszczególny gracz (od nazwy w klasie Gracz)

## Zmienne:

#### 1. Talia Gry

# Funkcjonalności :

## Interfejs:

### Gra:

#### - Stwórz talię do gry :

##### · Dodaj n razy talię „podstawową”

##### · Przetasuj talię do gry

#### - Wyświetlanie danych

### Menu

#### - Hot sit DO OPRACOWANIA!!!

##### · Dodawanie Graczy

##### · Kolejka graczy

#### - Kontynuuj rozgrywkę

##### · Wczytaj z stan gry ostaniej rozrywki

#### - Wczytywanie gry

##### · Pobranie danych

#### - Zapisywanie gry

##### · Eksport aktualnego stanu struktur i rodzaju rozrywki jako plik .txt w osobnym folderze “Saves”

#### - Tworzenie gry

## Postać:

### Krupier:

#### - Sumowanie pkt. (wyjątek dla asa)

##### · Wyjątek as zapytaj gracza o wartość

#### · AI krupiera

##### · Czy dobiera czy nie? (na podstawie algorytmu z wikipedii)

##### · AI dla asa: (a = 21 - 11 – war || b = 21 - 1 – war || Porównać a z b, mniejsze wygrywa)

### Gracz:

#### Dobieranie karty (dodaj karty do pola Karty_ postaci)

##### · Karty_.insert(len(Karty_), TaliaDoGry[0])

##### · TaliaDoGry.remove(Karty_.pop())

#### - Gra przegrana

#### - Funkcja czasu (DO OPRACOWANIA!!!)

# Klasy:

## Menu:

(dwa rozwiązania GUI i CS)

### Pola:

#### 1. Pliki graficzne (Gui ver)

#### 2. Gra

### Metody:

#### 1. Nowa Gra

##### 1.1. Jeden Gracz

##### 1.2. Wielu Graczy

##### 1.3. Challange (time limit)

#### 2. Wczytaj Grę

#### 3. Opcje DO ROZWAŻENA

#### 4. Leaderboard

#### 4.1. Pobieranie i odczytywanie danych z pliku .txt

#### 5. Wyjdź z Gry

## Gra:

### Pola:

#### 1. Talia do gry

#### 2. Gracz/e

#### 3. Krupier

#### 4. Stan_Gry

### Metody:

#### 1. Stwórz talię do gry :

##### 1.1. Dodaj n razy talię „podstawową”

##### 1.2. Przetasuj talię do gry

#### 2. Powrót do Menu

#### 3. Cofanie ruchu

##### 3.1. Stworzenie pliku temp. Utrzymujący poprzedni “Stan_Gry”

##### 3.2. Aktualizacja “Stan_Gry” wewnątrz struktury

#### 4. Utrzymywanie stanu gry

##### 4.1. Stworzenie i utrzymywanie pliku temp. odpowiedzialnego za zapis aktualnej struktry “Stan_Gry”

#### 5. Zapisz stan gry

##### 5.1. Zapisz “Stan_Gry” jako plik .txt w osobnym folderze “Saves”

#### 6. Wyświetlanie

##### 6.1. Wyświetl Karty gracza

##### 6.2. Wyświetl kartę krupiera

##### 6.3. Wyświetl wartości pieniędzy (Pula i Twoja)

##### 6.4. Wyświetl Punkty

##### 6.5. OPCJONALNE: wyświetl czas

## Postać:

### Pola:

#### 1. Karty_ – kontener krotek z listy kart do gry

#### 2. Suma pkt.

### Metody:

#### 1. Sumowanie pkt.

#### 2. Dobieranie karty

(Gracz i krupier dziedziczą po postaci)

## Gracz (dziedziczy po Postaci):

### Pola:

#### 1. Imię

#### 2. Ilość pieniędzy

### Metody:

#### 1. Metody dopowiadające zasadą z gry (6) Trochę dla mnie niejasne (Maciej Kucharski)

## Krupier (dziedziczy po Postaci):

### Pola:

#####brak

### Metody:

##### 1. Czy dobiera czy nie? (według algorytmu z Wiki)

##### 2. AI dla asa: (a = 21 - 11 – war || b = 21 - 1 – war || Porównać a z b, mniejsze wygrywa)

## Stan_Gry:

### Pola:

##### 1. Rodzaj rozrywki

##### 2. Stan talii

##### 3. Klasa Krupier

##### 4. Klasa gracz/y

### Metody:

##### Brak