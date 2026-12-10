# Modelowanie interakcji -- sequence diagram

## Zakres

Diagram opisuje realizację dołączania do lobby i dodawania / edycji własnej postaci przez gracza.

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

### 1

### 2
