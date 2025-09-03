# Táblázatok

A táblázatok kezelése gyenge pontja a Markdown-nak. A formázási lehetőségek kimerülnek az oszlopok tartalmának jobbra, balra, illetve középre zárásában. Cellaösszevonásra, elforgatott szövegek megjelenítésére nincs lehetőség.

A táblázatok megrajzolhatóak egyszerű karakterekből:

``` 
| Syntax   | Description |
| ----------- | ----------- |
| Header   | Title    |
| Paragraph  | Text    |
```



| Syntax    | Description |
| --------- | ----------- |
| Header    | Title       |
| Paragraph | Text        |

A kitöltő betűközöknek nincs jelentőségük, csak az olvashatóságot javítják:

```
| Syntax | Description |
| --- | ----------- |
| Header | Title |
| Paragraph | Text |
```

 A cellák tartalmának zárásban kimerülnek a Markdown lehetőségei:

 ```
 | Syntax   | Description | Test Text   |
 | :---    |  :----:  |     ---: |
 | Header   | Title    | Here's this  |
 | Paragraph  | Text    | And more   |
 ```

| Syntax    | Description |   Test Text |
| :-------- | :---------: | ----------: |
| Header    |    Title    | Here's this |
| Paragraph |    Text     |    And more |

> [!WARNING]
>
> Ha ennél bonyolultabb a feladat, azt már HTML-ben kell megvalósítani. A Markdown alternatívájaként felmerülő ReST táblázatkezelése sokkal fejlettebb. 

