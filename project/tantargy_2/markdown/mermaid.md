# Folyamatábrák, diagrammok - Mermaid

A Mermaid plugin segítségével egyszerű diagramok és folyamatábrák állíthatók elő szöveges bemenet alapján. Első ránézésre a diagramok szöveges megadása komplikáltnak tűnhet, de egy folyamatábránál kis rutinnal egyszerűbb a szöveges adatbevitel, mint egy rajzolóprogram szerű diagram szerkesztő alkalmazás használata.

A https://mermaid.js.org/syntax/examples.html oldal alkalmazási példákat mutat be, melyeket [Mermaid Live Editor](https://mermaid.live/) oldalon ki is lehet próbálni élőben. Gyakorlatilag az összes UML diagram támogatott, de emellett lehetőség van egyszerű kör diagram, vagy akár mindmap készítésére is.

Néhány konkrét példa:

````
```mermaid
sequenceDiagram
    actor Jancsi
    actor Juliska
    Jancsi->>Juliska: I ♥ you!
    alt szereti    
    Juliska-->>Jancsi: I ♥ you ∞ times more!   
    else nem szereti
    Juliska-->>Jancsi: It is too fast for me!
    end
```
````

```mermaid
sequenceDiagram
    actor Jancsi
    actor Juliska
    Jancsi->>Juliska: I ♥ you!
    alt szereti    
    Juliska-->>Jancsi: I ♥ you ∞ times more!   
    else nem szereti
    Juliska-->>Jancsi: It is too fast for me!
    end
```

A  [Mermaid Live Editor](https://mermaid.live/) oldal adatbázistervezés oktatásánál vált be, ahol a hallgatókkal közösen, élőben lehet megtervezni a táblákat és a kapcsolatokat. Az AI SQL kódot is tud generálni belőle. A draw.io-ba lehet importálni a Mermaid diagram szövegét, és grafikusan továbbszerkeszteni. 

```
erDiagram
    CATEGORY {
        int CategoryID PK
        nvarchar(100) CategoryName
    }

    CUSTOMER {
        int CustomerID PK
        nvarchar(100) Name
        nvarchar(100) Email
    }

    ORDER_DETAIL {
        int OrderDetailID PK
        int OrderID FK
        int ProductID FK
        int Quantity
        decimal Price
    }

    ORDER {
        int OrderID PK
        int CustomerID FK
        date OrderDate
    }

    PRODUCT {
        int ProductID PK
        nvarchar(100) Name
        decimal Price
        int CategoryID FK
    }

    CUSTOMER ||--o{ ORDER : "places"
    ORDER ||--o{ ORDER_DETAIL : "contains"
    PRODUCT ||--o{ ORDER_DETAIL : "listed in"
    CATEGORY ||--o{ PRODUCT : "categorized by"
```

```mermaid
erDiagram
    CATEGORY {
        int CategoryID PK
        nvarchar(100) CategoryName
    }

    CUSTOMER {
        int CustomerID PK
        nvarchar(100) Name
        nvarchar(100) Email
    }

    ORDER_DETAIL {
        int OrderDetailID PK
        int OrderID FK
        int ProductID FK
        int Quantity
        decimal Price
    }

    ORDER {
        int OrderID PK
        int CustomerID FK
        date OrderDate
    }

    PRODUCT {
        int ProductID PK
        nvarchar(100) Name
        decimal Price
        int CategoryID FK
    }

    CUSTOMER ||--o{ ORDER : "places"
    ORDER ||--o{ ORDER_DETAIL : "contains"
    PRODUCT ||--o{ ORDER_DETAIL : "listed in"
    CATEGORY ||--o{ PRODUCT : "categorized by"
```

