# Képletek kezelése

A forráskódokhoz hasonlóan a képletek szedése is böngésző oldalon történik. A **KaTex** és a **MathJax** könyvtárak segítenek a **LaTex** formátumú képletek helyes megjelenítésében. A HTML dokumentum betölti valamelyik modult, amely megkeresi és kicseréli a szövegben található képleteket helyesen szedett képekre.

Példa:

```markdown
The Gamma function satisfying $\Gamma(n) = (n-1)!\quad\forall n\in\mathbb N$ is via the Euler integral
$$
\Gamma(z) = \int_0^\infty t^{z-1}e^{-t}dt\,.
$$
```



The Gamma function satisfying $\Gamma(n) = (n-1)!\quad\forall n\in\mathbb N$ is via the Euler integral
$$
 \Gamma(z) = \int_0^\infty t^{z-1}e^{-t}dt\,.
$$
A TeX/LaTeX mellett a MathML (Mathematical Markup Language), OpenMath és az OMDoc is használható lenne. 