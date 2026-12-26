---
title: Esercizi
source: content/A7-commutative-algebra/01-prime-spectrum/exercises.md
source_hash: "94b70307"
translator: agent
reviewed_by: ""
---

::: exercise exr:prsp-primes-zn {level=1}
Trova gli ideali primi di $\mathbb{Z}/12$ e di $\mathbb{Z}/30$. Quali di essi sono massimali? Trova il valore dell'elemento $7$ in ogni punto dei due spettri.
:::

::: exercise exr:prsp-nilradical-examples {level=1}
Trova il nilradicale di $\mathbb{Z}/72$ ed elenca i suoi elementi. Poi trova gli ideali primi e il nilradicale di $k[x]/(x^3 - x^2)$ per un campo $k$.
:::

::: exercise exr:prsp-field-product {level=1}
Sia $k$ un campo. Trova $\operatorname{Spec} k$ e $\operatorname{Spec}(k \times k)$ con le loro topologie. Quali punti sono chiusi?
:::

::: exercise exr:prsp-spec-z-topology {level=1}
1. Dimostra che due aperti non vuoti qualsiasi di $\operatorname{Spec}\mathbb{Z}$ si intersecano.
2. Dimostra che la chiusura di un insieme infinito di primi non nulli è $\operatorname{Spec}\mathbb{Z}$.
3. Dai all'insieme dei primi non nulli la topologia indotta. È quasicompatto? Due punti distinti hanno sempre intorni aperti disgiunti?
:::

::: exercise exr:prsp-closed-sets {level=2}
Dimostra la @prop:prsp-closed-sets.
:::

::: exercise exr:prsp-idempotents {level=2}
Dimostra la @prop:prsp-idempotents in tre passi.

1. Siano $e$ ed $e'$ idempotenti con $D(e) = D(e')$. Dimostra che $e(1 - e')$ è idempotente e si annulla in ogni punto. Deduci che $e = ee' = e'$.
2. Sia $\operatorname{Spec} A = V(I) \cup V(J)$ con $V(I) \cap V(J) = \emptyset$. Dimostra che $I + J = A$ e che $IJ \subseteq \operatorname{nil}(A)$.
3. Scrivi $1 = a + b$ con $a \in I$ e $b \in J$, e scegli $n$ tale che $(ab)^n = 0$. Dimostra che $(a^n) + (b^n) = A$. Usa il teorema cinese dei resti per trovare un idempotente $e$ con $V(1 - e) = V(J)$.
:::

::: exercise exr:prsp-dual-numbers {level=2}
Dimostra che $\operatorname{Spec} k[x]/(x^2)$ e $\operatorname{Spec} k$ sono omeomorfi, benché gli anelli non siano isomorfi. Più in generale, dimostra che l'applicazione quoziente $A \to A/\operatorname{nil}(A)$ induce un omeomorfismo tra gli spettri per ogni anello $A$.
:::

::: exercise exr:prsp-real-line {level=2}
Sia $\operatorname{ev}_z : \mathbb{R}[x] \to \mathbb{C}$ la valutazione in $z \in \mathbb{C}$.

1. Dimostra che $\ker\operatorname{ev}_z$ è un ideale massimale di $\mathbb{R}[x]$, e trova un generatore.
2. Dimostra che ogni punto chiuso di $\operatorname{Spec}\mathbb{R}[x]$ è $\ker\operatorname{ev}_z$ per un certo $z$.
3. Dimostra che $\ker\operatorname{ev}_z = \ker\operatorname{ev}_w$ esattamente quando $w = z$ oppure $w = \bar{z}$. Quindi i punti chiusi sono i punti reali e le coppie di punti complessi coniugati.
:::

::: exercise exr:prsp-nil-polynomial {level=2}
Dimostra che il nilradicale di $A[x]$ è $\operatorname{nil}(A)[x]$, l'insieme dei polinomi tutti i cui coefficienti sono nilpotenti.
:::

::: exercise exr:prsp-basic-open {level=2}
Siano $f, g \in A$.

1. Dimostra che $D(f) \subseteq D(g)$ esattamente quando $f \in \operatorname{rad}(g)$, cioè quando $f^n = ag$ per un certo $n \ge 1$ e $a \in A$.
2. Dimostra che $D(f)$ è quasicompatto.
:::

::: exercise exr:prsp-correspondence {level=3}
Dimostra i punti 2 e 3 del @thm:prsp-correspondence.
:::

::: exercise exr:prsp-dim-zx {level=3}
Questo esercizio elenca i primi di $\mathbb{Z}[x]$ per tipo e completa la dimostrazione della @prop:prsp-dim-zx.

1. Sia $P \neq 0$ un primo con $P \cap \mathbb{Z} = 0$. Sia $f \in P$ non nullo di grado minimo. Dimostra che puoi scegliere $f$ primitivo, che $f$ è irriducibile di grado positivo, e che $P = (f)$. Usa il lemma di Gauss (@thm:pring-gauss-lemma).
2. Dimostra che ogni primo che contiene strettamente un tale $(f)$ contiene un numero primo. Suggerimento: un divisore comune in $\mathbb{Q}[x]$.
3. Sia $P \cap \mathbb{Z} = (p)$. Dimostra che $P = (p)$ oppure $P = (p, g)$ per un $g$ monico la cui riduzione modulo $p$ è irriducibile.
4. Deduci che ogni primo di $\mathbb{Z}[x]$ è di uno dei quattro tipi della @sec:prsp-opening, e che $\dim\mathbb{Z}[x] = 2$.
:::

::: exercise exr:prsp-reduced-dim-zero {level=3}
Sia $A$ un anello ridotto di dimensione $0$, e sia $f \in A$.

1. Sia $\mathfrak{p}$ un primo con $f \in \mathfrak{p}$. Dimostra che $sf = 0$ per un certo $s \notin \mathfrak{p}$. Suggerimento: se $0$ non è della forma $sf^n$ con $s \notin \mathfrak{p}$, trova un primo contenuto in $\mathfrak{p}$ che eviti tutti questi elementi, come nel @thm:prsp-nilradical.
2. Deduci che $D(f)$ è chiuso.
3. Dimostra che $(f) = (e)$ per un idempotente $e$.
:::

::: exercise exr:prsp-localization-image {level=3}
Sia $p$ un numero primo, e sia $\mathbb{Z}_{(p)} \subseteq \mathbb{Q}$ l'anello delle frazioni $a/b$ con $p \nmid b$.

1. Dimostra che gli ideali primi di $\mathbb{Z}_{(p)}$ sono $(0)$ e $p\mathbb{Z}_{(p)}$.
2. Dimostra che l'inclusione $\mathbb{Z} \to \mathbb{Z}_{(p)}$ manda $\operatorname{Spec}\mathbb{Z}_{(p)}$ su $\{(0), (p)\}$.
3. Dimostra che $\{(0), (p)\}$ non è né aperto né chiuso in $\operatorname{Spec}\mathbb{Z}$. Quindi l'immagine di un'applicazione continua tra spettri può non essere né aperta né chiusa.
:::

::: exercise exr:prsp-hochster {level=4 source=hochster1969}
Dimostra che $\operatorname{Spec} A$ è uno spazio spettrale. Cioè, dimostra che è quasicompatto e $T_0$, che gli aperti quasicompatti formano una base e sono chiusi per intersezioni finite, e che ogni insieme chiuso irriducibile ha un punto generico unico.
:::

::: exercise exr:prsp-krull-transfinite {level=4 source=krull1929}
Dimostra che ogni ideale proprio $I$ di un anello $A$ è contenuto in un ideale massimale, come fece Krull nel 1929, mediante induzione transfinita lungo un buon ordine di $A$ invece del lemma di Zorn.
:::

::: exercise exr:prsp-compute-65 {level=2 compute=true}
Usa l'@alg:prsp-fibre-zx per elencare i primi di $\mathbb{Z}[x]$ che contengono sia $65$ sia $x^2 + 1$. Verifica che ce ne sono quattro e che tutti sono massimali.
:::

::: exercise exr:prsp-lean {level=2 lean=true}
In Mathlib il nilradicale di un anello commutativo `R` è `nilradical R`, e `sInf` di un insieme di ideali è la loro intersezione. Dimostra il @thm:prsp-nilradical in questa forma con `nilradical_eq_sInf`.

```lean
import Mathlib

example (R : Type*) [CommRing R] :
    nilradical R = sInf {J : Ideal R | J.IsPrime} := by
  sorry
```
:::
