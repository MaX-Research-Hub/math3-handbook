---
title: Esercizi
source: content/G7-algebraic-varieties/12-spaces-with-functions/exercises.md
source_hash: "26d00d84"
translator: agent
reviewed_by: ""
---

Come sempre in questo libro, $k$ è un campo algebricamente chiuso.

::: exercise exr:vspc-two-origins {level=1}
Sia $X$ la retta con due origini. Trova $\mathcal{O}_X(X)$. Dimostra con la @prop:vspc-affine-test che $X$ non è affine.
:::

::: exercise exr:vspc-o-two {level=1}
Scrivi le funzioni di transizione di $\mathcal{O}(2)$ su $\mathbb{P}^1$ e una base delle sue sezioni su tutte e due le pagine. Trova la sezione che si annulla esattamente in $t = 0$ e $t = \infty$.
:::

::: exercise exr:vspc-swap {level=1}
Il gruppo con due elementi agisce su $\mathbb{A}^2$ con $(x, y) \mapsto (y, x)$. Dimostra che gli invarianti sono $k[x + y, xy]$ in ogni caratteristica. Quale varietà è il quoziente?
:::

::: exercise exr:vspc-not-prevariety {level=1}
Sia $X$ un insieme infinito con la topologia discreta, e supponi che ogni funzione su ogni sottoinsieme sia regolare. Dimostra che $X$ è uno spazio con funzioni e non una prevarietà. Poi trova un secondo esempio in cui gli insiemi aperti siano l'insieme vuoto e gli insiemi con complemento finito.
:::

::: exercise exr:vspc-affine-intersection {level=2}
Sia $X$ una varietà, e siano $U$ e $V$ sottoinsiemi aperti affini. Dimostra che $U \cap V$ è affine. Dimostra che ogni elemento di $k[U \cap V]$ è una somma finita di prodotti $f|_{U \cap V} \cdot g|_{U \cap V}$ con $f \in k[U]$ e $g \in k[V]$.
:::

::: exercise exr:vspc-plane-two-origins {level=2}
Incola due copie di $\mathbb{A}^2$ lungo l'aperto $\mathbb{A}^2 \setminus \{ (0, 0) \}$ con l'identità. Dimostra che il risultato ha due aperti affini la cui intersezione non è affine. Quale condizione dell'@exr:vspc-affine-intersection non vale?
:::

::: exercise exr:vspc-same-morphisms {level=2}
Dimostra la @prop:vspc-same-morphisms.
:::

::: exercise exr:vspc-ufd {level=2}
1. Sia $X$ una varietà affine irriducibile tale che $k[X]$ sia un dominio a fattorizzazione unica. Dimostra che $X$ è normale.
2. Dimostra che il viceversa è falso: l'anello della varietà normale $V(xz - y^2)$ non è un dominio a fattorizzazione unica.
:::

::: exercise exr:vspc-quartic {level=2}
Trova la normalizzazione della curva $y^2 = x^3(x + 1)$ in ogni caratteristica. È isomorfa a $\mathbb{A}^1$? Quanti punti stanno sopra l'origine?
:::

::: exercise exr:vspc-products {level=3}
Completa la dimostrazione della @prop:vspc-products: costruisci il prodotto di due prevarietà, e dimostra che è irriducibile se tutti e due i fattori sono irriducibili.
:::

::: exercise exr:vspc-cyclic-three {level=3}
Sia $\operatorname{char} k \ne 3$, e sia $\omega \ne 1$ con $\omega^3 = 1$. Il gruppo di ordine $3$ agisce su $\mathbb{A}^2$ con $(x, y) \mapsto (\omega x, \omega^2y)$. Dimostra che il quoziente è la superficie $uv = w^3$ in $\mathbb{A}^3$. Trova i suoi punti singolari, e dimostra che è normale.
:::

::: exercise exr:vspc-picard-pn {level=3}
Sia $n \ge 1$. Dimostra che $d \mapsto \mathcal{O}(d)$ è un isomorfismo $\mathbb{Z} \to \operatorname{Pic}(\mathbb{P}^n)$. Suggerimento: per una forma irriducibile $P$ conta quante volte $P$ divide le funzioni razionali $g_{i1}$.
:::

::: exercise exr:vspc-line-quotient {level=3}
Un gruppo finito $G$ agisce su $\mathbb{P}^1$ con automorfismi. Dimostra che $\mathbb{P}^1/G$ è isomorfo a $\mathbb{P}^1$. Puoi usare l'@exr:vspc-orbit-space per l'esistenza del quoziente. Dai l'applicazione quoziente per il gruppo $t \mapsto \omega t$, dove $\omega$ è una radice $n$-esima primitiva dell'unità e $\operatorname{char} k \nmid n$.
:::

::: exercise exr:vspc-bijective {level=3}
Sia $\operatorname{char} k = 0$, e sia $\varphi : X \to Y$ un morfismo finito e biiettivo tra varietà irriducibili con $Y$ normale. Dimostra che $\varphi$ è un isomorfismo. Dimostra con esempi che non basta supporre che $X$ sia normale, e che l'enunciato è falso in caratteristica $p$.
:::

::: exercise exr:vspc-hironaka {level=4 source=hironaka1962}
In $\mathbb{P}^3$ con coordinate $x, y, z, w$, siano $c_1$, $c_2$ e $c_3$ le rette $x = w = 0$, $y = w = 0$ e $z = w = 0$. Due qualsiasi di queste si incontrano in un punto. Costruiamo una varietà liscia completa $X$ con un morfismo verso $\mathbb{P}^3$ e dimostriamo che non è proiettiva.

*Scoppiamento di una retta.* Sia $B \subseteq \mathbb{A}^3 \times \mathbb{P}^1$ l'insieme dei $((a_1, a_2, a_3), [u_1 : u_2])$ con $a_1u_2 = a_2u_1$, con la sua proiezione $\beta$ su $\mathbb{A}^3$. La retta è $a_1 = a_2 = 0$, e $B$ è lo scoppiamento di questa retta in $\mathbb{A}^3$.

1. Dimostra che $B$ si ottiene incollando due copie di $\mathbb{A}^3$, che $\beta$ è un isomorfismo fuori dalla retta, e che ogni punto della retta ha un $\mathbb{P}^1$ come fibra.
2. Sia $V_3$ la pagina $z \ne 0$. Contiene parti di $c_1$ e $c_2$, e queste si incontrano nel punto $q_3$. Fai lo scoppiamento di $c_1$ in $V_3$, poi lo scoppiamento della chiusura della controimmagine di $c_2 \setminus \{ q_3 \}$. Fai lo stesso sulle pagine $V_1 = \{ x \ne 0 \}$ e $V_2 = \{ y \ne 0 \}$: su $V_1$ prima $c_2$ e poi $c_3$, e su $V_2$ prima $c_3$ e poi $c_1$. Dimostra che i risultati e la pagina $w \ne 0$ si possono incollare in una varietà liscia completa $X$.
3. Sia $l_i$ la fibra in $X$ sopra un punto di $c_i$ che non appartiene a nessun'altra delle tre rette. Dimostra che la fibra sopra $q_3$ è formata da due curve $m$ e $l_1^0$ isomorfe a $\mathbb{P}^1$. Dimostra che $m$ è un limite di curve $l_2$, e che $m$ e $l_1^0$ insieme sono un limite di curve $l_1$.
4. Sia $\mathcal{L}$ un fibrato in rette su $X$. Per una curva $l \subseteq X$ con $l \cong \mathbb{P}^1$, sia $\deg(\mathcal{L}|_l)$ il numero $d$ tale che $\mathcal{L}|_l \cong \mathcal{O}(d)$. Dimostra che $\deg(\mathcal{L}|_{l_1})$ non dipende dal punto di $c_1$, e che $\deg(\mathcal{L}|_{l_1}) = \deg(\mathcal{L}|_{l_1^0}) + \deg(\mathcal{L}|_{l_2})$.
5. Concludi che $X$ non è proiettiva.
:::

::: exercise exr:vspc-orbit-space {level=4 source=serre1959}
Un gruppo finito $G$ agisca su una varietà quasi-proiettiva $X$ con automorfismi. Dimostra che l'insieme $X/G$ delle orbite, con la topologia quoziente e con le funzioni che diventano regolari su $X$, è una varietà, e che soddisfa la parte 4 del @thm:vspc-quotient. Dimostra prima che ogni orbita sta in un aperto affine che $G$ manda in sé.
:::

::: exercise exr:vspc-sign-invariants {level=2 compute=true}
Sia $\operatorname{char} k \ne 2$. Il gruppo $(\mathbb{Z}/2)^2$ agisce su $\mathbb{A}^3$ cambiando i segni di un numero pari di coordinate. Usa l'@alg:vspc-invariants per trovare generatori degli invarianti. Quale relazione soddisfano, e perché non ce n'è un'altra? Confronta con il gruppo di tutti i cambi di segno.
:::

::: exercise exr:vspc-lean {level=2 lean=true}
Un gruppo finito $G$ agisca su un anello commutativo $B$ con automorfismi. Dimostra che ogni $b \in B$ è zero di un polinomio con coefficiente direttore $1$ i cui coefficienti sono fissati da $G$. Poi dimostralo in Lean.

```lean
import Mathlib.RingTheory.Invariant.Basic

example {G B : Type*} [Group G] [Finite G] [CommRing B] [MulSemiringAction G B] (b : B) :
    ∃ f : Polynomial (FixedPoints.subring B G), f.Monic ∧ Polynomial.aeval b f = 0 := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico come due pagine piatte possono formare una retta proiettiva, e perché le stesse due pagine possono anche formare una retta con due origini.
- Discuti con il tuo gruppo: un programma conosce l'anello di una varietà, ma non i suoi punti. Che cosa può comunque scoprire, e quale domanda di questo libro diventa difficile?
- Spiega l'idea principale con parole tue: perché una frazione intera risolve una curva singolare, e che cosa può rimanere singolare su una superficie?
- Progetto: scegli un gruppo finito di matrici complesse di ordine $2$, per esempio il gruppo generato da $(x, y) \mapsto (y, x)$ e $(x, y) \mapsto (-x, y)$. Trova invarianti di grado basso facendo la media dei monomi sul gruppo, e indovina generatori e relazioni. Mostra agli altri un'immagine del quoziente.
