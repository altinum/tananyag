# 1. Miért pont MarkDown?

## 1.1    A dokumformátummal szemben támasztott követelmények

A funkcionalitás tekintetében a dokumentumformátummal szemben támasztott követelmények a gyakorlatban meglehetősen egyszerűek:

·    **Azokra, és csak azokra a tipográfiai elemekre van szükség, amelyeknek a dokumentum értelmezhetősége szempontjából jelentősége van.**

·    A szöveget bekezdésekkel, címsorokkal, alcímekkel stb. **tagolni kell.**

·    Ezen kívül csak nagyon egyszerű szövegformázásra van szükség, mint például a **félkövér vagy dőlt betűk**. 

·    Képesnek kell lennie **matematikai kifejezések** megjelenítésére. A széles körben használt **LaTex** formátumot részesítettük előnyben, mivel könnyen beágyazható szövegbe, és egyébként is használják a matematikusok.

·    A különböző nyelveken íródott **programkód** részleteket szintaxis helyesen kell tudni színezni a könnyebb olvashatóság érdekében.

·    Képesnek kell lennie **linkek, képek és videók** kezelésére.

·    Bizonyos dokumentumok forrásának jelölésére kezelni kell **hivatkozások**at.

A fenti követelményeknek tökéletesen megfelel a **MarkDown** formátum, melyről részletesebben később lesz szó.

## 1.2    A Markdown alternatívái

A Markdown-on kívül természetesen más jelölőnyelvek is léteznek. 

**MediaWiki jelölőnyelv:** A WikiText a Wikipedia és más MediaWiki alapú rendszeben használt jelölőnyelv. Ezeken kívül nem terjedt el, szoftveres támogatottsága is gyér.

**AsciiDoc:** Az AsciiDoc egy szöveges dokumentumformátum, amely hasonló a Markdownhoz, de fejlettebb funkciókat kínál, például táblázatokat, kereszthivatkozásokat és kiterjedt konfigurációs lehetőségeket. Gyakran használják technikai dokumentációkhoz, de sokkal kevésbé elterjedt mint a markdown.

**reStructuredText (reST):** A reStructuredText jelölőnyelv elsősorban a Pythonos közösség körében népszerű. Robusztus és kiterjedt szintaxissal rendelkezik. Sokkal több formázási lehetőséget kínál, mint a Markdown, de a szintaktikája is sokkal bonyolultabb. 