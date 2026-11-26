# System context

## Diagram stanów użytkownika

```mermaid
stateDiagram-v2
    direction LR

    state "niezalogowany" as N
    state "zalogowany" as Z
    state "w poczekalni gość" as PG
    state "w poczekalni + zalogowany" as PZ
    state "grający" as G
    state "obserwujący w lobby zalogowany" as OLZ
    state "obserwujący w lobby gość" as OLG

    [*] --> N

    N --> Z : login
    N --> PG : dołącza przez kod

    Z --> PZ : dołącza przez kod
    Z --> G : dołącza z listy lobby

    PG --> PZ : login
    PG --> OLG : zaakceptowany przez Game Mastera

    PZ --> G : zaakceptowany przez Game Mastera jako gracz
    PZ --> OLZ : zaakceptowany przez Game Mastera jako obserwujący

    G --> OLZ : przeniesiony przez Game Mastera
    OLZ --> G : zaakceptowany przez Game Mastera jako gracz

    OLG --> OLZ : login

    G --> OLZ : przechodzi na obserwatora

```

## Decyzje projektowe

### 1. Dołączanie do lobby jako użytkownik zalogowany / gość

**Pytanie:**  
Czy należy rozróżniać gracza zalogowanego od niezalogowanego?

**Wybrane rozwiązanie:**  
Tak, należy rozróżniać.

Zdecydowaliśmy, że tylko osoba zalogowana powinna mieć możliwość dołączenia do lobby jako gracz. Łatwiej zweryfikować, czy osoba zalogowana jest faktycznie tą osobą, której oczekujemy.

**Konsekwencje:**

- Podwojenie liczby stanów.
- Zwiększenie liczby przejść między stanami.

### 2. Gra jako użytkownik niezalogowany

**Pytanie:**  
Czy osoba niezalogowana może mieć stan osoby „grającej”?

**Wybrane rozwiązanie:**  
Nie, nie może być graczem.

Nie ma możliwości zapisu stanu ani utożsamiania użytkownika niezalogowanego ze stanem postaci z poprzednich sesji.

**Konsekwencje:**

- Tylko zalogowany gracz może przejść do stanu „grającego”.
