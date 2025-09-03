---
_layout: landing
---

# Másolható tantárgyi mintaweblap 

# GitHub és Markdown alapokon

➊ Ez a weblap [GitHub](https://github.com/)-on van verziókövetetten tárolva, és ott is lehet szerkeszteni a tartalmát.

❷ Az oldalak **Markdown** jelölőnyelven készültek, és [DocFX](https://dotnet.github.io/docfx/) segítségével épít belőle statikus website-ot teljesen automatizáltan a GitHub. Az egész kulcsrakészen be van konfigurálva. Ezt a megközelítés alkalmazza a Microsoft is. 

❸ Az automatikusan generált tartalom Github Pages-en keresztül érhető el a weben. 

❹ Ha szeretnél ilyet, csinálj egy ingyenes GitHub fiókot, másoltasd bele ezt a bekonfigurált kódtárat, és alakítsd át igényeidnek megfelelően. (Útmutató lejjebb!)

❺ Ezen a mintawebhelyen igyekszem megosztani tapasztalataimat arról, hogyan érdemes efféle statikus tartalmakat készíteni. 

Remélem segít,

*ML.*



> [!INFORMATION]
>
> Ez az oldal az egész webhely *"landing page"*-e. Ennek az oldalnak nincs bal oldalt menüje, a látogató a felső menüpontra kattintva ide érkezik.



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
> Ingyenes GitHub accounttal csak **nyilvános** repository-ból lehet GitHub Pages-t publikálni.  **GitHub Pro / Team / Enterprise** előfizetéssel Privát repository-ból is engedélyezhető a GitHub Pages. A publikált weboldal **mindig nyilvános**, nem tudsz privát oldalt készíteni GitHub Pages-el.

- Tehát ha a repó privát, és nincs előfizetésed → nem fogod tudni engedélyezni.
- Ha van előfizetésed → a repó maradhat privát, de az oldal kint lesz nyilvánosan.
