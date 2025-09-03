# Forráskódok szintaxis alapú színezése

Érdekes, hogy a forráskódok szintaxis alapú színezése böngésző oldalon történik a HTML oldal betöltése után. A HTML kódban csak az kerül jelölésre, hogy az adott kódblokkot milyen programozási nyelv szabályai szerint kell színezni. A HTML oldalt generáló Markdown fordító a generált HTML kódban betölt egy böngészőben futó színező modult. A legelterjedtebb színező modulok a `Prism.js` és a `Higlight.js`. 

> [!IMPORTANT]
>
> Fontos megjegyezni, hogy egyik színező modul sem képes szemantikailag értelmezni a kódot, nem fogják például felismerni a saját magunk által létrehozott osztályok neveit. A színezés még így is nagyban segíti a kód olvashatóságát. 

> [!WARNING]
>
> Gyakorlati tapasztalat, hogy a színezései szabályok alapjául szolgáló reguláris kifejezések nincsenek felkészítve az ékezetes karakterek kezelésére, így egy ékezetes karaktert is tartalmazó név esetében az ékezet megtörheti a színezést.

## 1. Egyszerű kódblokk

 A kódblokkok határolására a „fordított vessző” karakter használatos, mely után megadható a kód nyelve. 

````markdown
``` sql
SELECT AnimalName
FROM Animals
WHERE Mood = 'Party Animal'
```
````

Ez alapján kerül majd színezésre a kódrészlet:

 ``` sql
SELECT AnimalName
FROM Animals
WHERE Mood = 'Party Animal'
 ```

## 2. Külső forrásfájl belinkelése

DocFX támogatja a kódrészletek beemelését egy meglévő `.cs` fájlból, pl.:

```markdown
[!code-csharp[Program](../src/Program.cs?highlight=5-6)]
```

- `Program` → egy tetszőleges címke (linknév)
- `../src/Program.cs` → relatív útvonal a forráshoz
- `?highlight=5-6` → a **5–6. sor kiemelve** lesz

Több sort is ki lehet emelni vesszővel elválasztva:
 `?highlight=3,5,7-8`

------

## 3. Speciális szakaszok (tag-ek)

Ha a kódban van **snippet marker** komment, akkor DocFX csak azt emeli ki:

Forrásban (C#):

```
// <example>
public void Run()
{
    Console.WriteLine("Hello World");
}
// </example>
```

Markdown-ban:

```markdown
[!code-csharp[RunMethod](../src/Program.cs#example)]
```

Ez csak a `// <example>` és `// </example>` közötti részt szúrja be.

