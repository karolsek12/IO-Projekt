# Modelowanie interakcji -- sequence diagram

<!--toc:start-->
- [Modelowanie interakcji -- sequence diagram](#modelowanie-interakcji-sequence-diagram)
  - [Zakres](#zakres)
  - [Diagram](#diagram)
    - [Kod](#kod)
    - [Wersja wyrenderowana](#wersja-wyrenderowana)
  - [Decyzje projektowe](#decyzje-projektowe)
    - [1. Poczekalnia jako pośrednik przed lobby](#1-poczekalnia-jako-pośrednik-przed-lobby)
      - [Wybrane rozwiązanie](#wybrane-rozwiązanie)
      - [Konsekwencje](#konsekwencje)
    - [2. Formularz czy wczytanie pliku jako metoda wczytania postaci](#2-formularz-czy-wczytanie-pliku-jako-metoda-wczytania-postaci)
      - [Wybrane rozwiązanie](#wybrane-rozwiązanie-1)
      - [Konsekwencje](#konsekwencje-1)
<!--toc:end-->

## Zakres

Diagram opisuje realizację dołączania do lobby i
dodawania / edycji własnej postaci przez gracza.

## Diagram

### Kod

```plantuml
@startuml
title Diagram sekwencji - dołaczanie do lobby i dodawanie postaci
autonumber

actor "Gracz" as Gracz
participant "Serwer" as serw
participant "Poczekalnia" as pocz
participant "Lobby" as Lobby
participant "Postać" as Postac



== 1. Dołączenie do lobby ==

Gracz -> serw : dolaczDoLobby
serw -> serw : znajdźLobby


alt Scenariusz alternatywny 1: Nieprawidłowy lub nieistniejący kod
    serw --> Gracz : bład("Nieprawidłowy kod")
else Scenariusz główny: Kod poprawny
    serw -> pocz : dołączDoPoczekalni

        pocz -> pocz: dodajGracza
        pocz -> Lobby : adminAkceptuje
        Lobby -> Lobby : dodajGracza
        Lobby --> serw : daneLobby
        serw --> Gracz : widokSesji


    == 2. Wgranie postaci ==

    Gracz -> serw : graczWypełniFormularzPostaci
    
    
    
    serw -> serw : walidujDanePostaci

    alt Scenariusz alternatywny 2: błędne dane
        serw --> Gracz : blad("niepoprawne dane postaci")
    else Scenariusz główny: Postać poprawna      
        serw -> Postac : utworzLubZaktualizuj
        Postac --> serw : zapisanaPostac
        serw --> Gracz : potwierdzenieZapisu
    end
end
```

### Wersja wyrenderowana

![diagram](./sequence-diagram.png)

## Decyzje projektowe

### 1. Poczekalnia jako pośrednik przed lobby

Czy użytkownik po wpisaniu poprawnego kodu powinien od razu przejść do lobby?

#### Wybrane rozwiązanie

Nie, użytkownik przechodzi do poczekalni.

W taki sposób Game Master może zweryfikować czy użytkownik powinien dołączyć do gry, czy jest niechcianym gościem.

#### Konsekwencje

Większa złożoność systemu.

### 2. Formularz czy wczytanie pliku jako metoda wczytania postaci

Czy postać gracza powinna być wczytywana poprzez
wypełnienie formularza czy wczytanie pliku.

#### Wybrane rozwiązanie

Użytkownik musi wypełnić formularz.

Walidacja formularza jest prostsza i bezpieczniejsza niż wczytywanie pliku,
oraz mniej obciąża serwer.

#### Konsekwencje

Wypełnienie formularza jest mniej przyjazne użytkownikowi.
