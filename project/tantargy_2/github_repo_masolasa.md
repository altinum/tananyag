## 1. Fork készítése (mintaoldal saját GitHub-ra másolása)

- Jelentkezz be a [GitHub](https://github.com?utm_source=chatgpt.com)-ra a böngésződben.
- Nyisd meg azt a repót, amit át szeretnél venni.
- Jobb felső sarokban kattints a **Fork** gombra.
- Válaszd ki a saját account-odat, ahova szeretnéd forkolni.
- Ekkor létrejön a repó a saját profilod alatt (pl. `github.com/sajatneved/repo-neve`).



## 2. GitHub Pages beállításai

1. A repository tetején kattints a **Settings** menüpontra.
2. A bal oldali menüben keresd meg a **Pages** szekciót.
3. Az **Source** (Forrás) résznél állítsd be:
   - **Deploy from a branch** (ez az alapértelmezett módszer).
   - Válaszd ki a `main` (vagy `master`) branch-et.
   - Adj meg egy mappát: általában `/ (root)` vagy `/docs`.
4. Kattints a **Save** gombra.

> [!IMPORTANT]
>
> Ingyenes GitHub accounttal csak **nyilvános** repository-ból lehet GitHub Pages-t publikálni.  **GitHub Pro / Team / Enterprise** előfizetéssel Privát repository-ból is engedélyezhető a GitHub Pages. A publikált weboldal **mindig nyilvános**, nem tudsz privát oldalt készíteni GitHub Pages-szel.

- Tehát ha a repó privát, és nincs előfizetésed → nem fogod tudni engedélyezni.
- Ha van előfizetésed → a repó maradhat privát, de az oldal kint lesz nyilvánosan.