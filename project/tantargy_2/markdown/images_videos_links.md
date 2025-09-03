# Markdown: képek, videók, linkek és lábjegyzetek

## 1. Linkek beszúrása

Markdown-ban linkeket egyszerűen lehet beszúrni:

```markdown
[Link szövege](https://példa.hu)
```

**Példa:**

```markdown
Látogasd meg a [Google](https://www.google.com) weboldalt.
```

**Eredmény:**
 Látogasd meg a [Google](https://www.google.com) weboldalt.

### Címsor + link

Lehet linket címsorban is használni:

```markdown
### [Markdown útmutató](https://www.markdownguide.org)
```

------

## 2. Képek beszúrása

Kép beszúrása hasonló a linkhez, de előtte egy `!` jelet kell tenni:

```markdown
![Alternatív szöveg](https://példa.hu/kép.jpg)
```

**Példa:**

```markdown
![Cute cat](https://placekitten.com/200/300)
```

**Eredmény:**

![Cute cat](https://placekitten.com/200/300)

> Az **alternatív szöveg** fontos az akadálymentesség és a SEO szempontjából.

### Kép linkként

Ha a képre kattintva egy linkre szeretnél menni:

```markdown
[![Alternatív szöveg](https://példa.hu/kép.jpg)](https://példa.hu)
```

------

## 3. Videók beszúrása

Markdown alapból nem támogatja a videók beágyazását, de HTML-t lehet használni a Markdown-ban:

```html
<video width="320" height="240" controls>
  <source src="https://példa.hu/video.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
```

**Megjegyzés:**

- A `controls` attribútum lehetővé teszi a lejátszás vezérlését.
- A Markdown renderelő, például GitHub, nem mindenhol engedélyezi a videó beágyazást; ilyenkor egy linket célszerű adni.

```markdown
[Videó megtekintése](https://példa.hu/video.mp4)
```

------

## 4. Lábjegyzetek

Lábjegyzetek használata a **GitHub Flavored Markdown (GFM)** kiegészítésével lehetséges:

```markdown
Ez egy példa szöveg[^1].

[^1]: Ez itt a lábjegyzet tartalma.
```

**Eredmény:**
Ez egy példa szöveg[^1].

[^1]: Ez itt a lábjegyzet tartalma.

### Több lábjegyzet

```markdown
Első lábjegyzet[^1], második lábjegyzet[^2].

[^1]: Első lábjegyzet szövege.
[^2]: Második lábjegyzet szövege.
```

