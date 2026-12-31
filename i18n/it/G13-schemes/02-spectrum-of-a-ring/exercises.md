---
title: Esercizi
source: content/G13-schemes/02-spectrum-of-a-ring/exercises.md
source_hash: "11a11f78"
translator: agent
reviewed_by: ""
---

::: exercise exr:aff-eighty-four {level=1}
1. Trova gli zeri di $84$ su $\operatorname{Spec}\mathbb{Z}$ con i loro ordini, e i suoi valori in $5$, $11$, $13$ e nel punto $(0)$.
2. Trova il più piccolo numero $n > 0$ che ha gli stessi zeri di $84$, senza tener conto degli ordini, e il valore $1$ in $5$.
:::

::: exercise exr:aff-real-points {level=1}
1. Trova gli zeri di $f = x^4 - 1$ su $\operatorname{Spec}\mathbb{R}[x]$ e su $\operatorname{Spec}\mathbb{C}[x]$, con i loro campi residui.
2. Trova il valore di $x^3$ nel punto $(x^2 + x + 1)$ di $\operatorname{Spec}\mathbb{R}[x]$.
3. Sia $f \in \mathbb{R}[x]$ con $f \ne 0$. Dimostra che la somma di $\operatorname{ord}_x(f) \, [\kappa(x) : \mathbb{R}]$ sui punti chiusi $x$ è $\deg f$. Qui $\operatorname{ord}_x(f)$ è l'esponente di $f$ rispetto al polinomio monico che genera $\mathfrak{p}_x$.
:::

::: exercise exr:aff-z12-open-sets {level=1}
Per ogni aperto $U$ di $\operatorname{Spec}\mathbb{Z}/12$ trova tutti gli $f \in \mathbb{Z}/12$ con $D(f) = U$. Poi trova l'anello delle funzioni su ogni $U$. Quali $f$ sono idempotenti?
:::

::: exercise exr:aff-value-fraction {level=1}
Sia $s = (x^2 + 1)/x$ sull'aperto $D(x)$ di $\operatorname{Spec}\mathbb{Q}[x]$.

1. Trova i valori di $s$ in $(x - 2)$ e in $(x^2 - 2)$.
2. In quali punti $s$ ha valore $0$? In quali punti ha valore $2$?
:::

::: exercise exr:aff-empty-basic {level=2}
Sia $A$ un anello e $s, f \in A$.

1. Dimostra che $D(f)$ è vuoto esattamente quando $f$ è nilpotente. Dimostra di più: $s$ ha valore $0$ in tutti i punti di $D(f)$ esattamente quando $fs$ è nilpotente.
2. Dimostra che $s$ è $0$ come funzione su $D(f)$ esattamente quando $f^ns = 0$ per qualche $n \ge 0$.
3. Trova $n$ per $s = x$ e $f = y$ in $k[x, y]/(x^2, xy^3)$. Descrivi l'aperto su cui $x$ è $0$.
:::

::: exercise exr:aff-product {level=2}
Siano $A$ e $B$ anelli.

1. Dimostra che $\operatorname{Spec}(A \times B)$ è unione disgiunta di due sottospazi aperti isomorfi a $\operatorname{Spec} A$ e $\operatorname{Spec} B$. Estendi ai prodotti finiti di anelli.
2. Dimostra che lo spettro di un prodotto infinito di anelli non nulli $A_i$ ha punti fuori dall'unione degli aperti $\operatorname{Spec} A_i$.
:::

::: exercise exr:aff-injective {level=2}
Sia $f : \operatorname{Spec} B \to \operatorname{Spec} A$ il morfismo di $\varphi : A \to B$.

1. Dimostra che $\varphi$ è iniettivo esattamente quando $f^\flat : \mathcal{O}_{\operatorname{Spec} A} \to f_\ast\mathcal{O}_{\operatorname{Spec} B}$ è iniettivo.
2. Dimostra che allora l'immagine di $f$ è densa. $\varphi$ è iniettivo ogni volta che l'immagine di $f$ è densa?
:::

::: exercise exr:aff-contact {level=2}
Sia $k$ un campo.

1. Trova l'anello dell'intersezione schematica di $y = x^2$ e $y = x^3$. Dimostra che il suo anello locale nell'origine ha lunghezza $2$.
2. Siano $F, G \in k[x]$ distinti, con $F(0) = G(0)$. Trova la lunghezza dell'anello locale in $(0, F(0))$ dell'intersezione di $y = F(x)$ e $y = G(x)$.
:::

::: exercise exr:aff-reducible-curve {level=2}
Sia $B = \mathbb{Z}[x]/(4x - 2)$. Trova tutti i punti di $\operatorname{Spec} B$. Dimostra che $B \cong \mathbb{F}_2[x] \times \mathbb{Z}[1/2]$, e trova l'idempotente di $B$ corrispondente a questo prodotto.
:::

::: exercise exr:aff-infinite-cover {level=3}
1. Sia $(f_i)_{i \in I}$ una qualsiasi famiglia in $A$ che genera l'ideale unità, e sia $M$ un $A$-modulo. Deduci dal @thm:aff-exact che $0 \to M \to \prod_i M_{f_i} \to \prod_{i, j} M_{f_if_j}$ è esatta.
2. Sia $A = k[x]$, e prendi la famiglia con l'unico elemento $f_1 = x$. Trova un modulo per cui la prima applicazione non è iniettiva, e un modulo per cui la successione non è esatta nel mezzo.
:::

::: exercise exr:aff-punctured-ring {level=3}
Sia $A$ un anello qualsiasi, $X = \operatorname{Spec} A[x, y]$ e $U = D(x) \cup D(y)$.

1. Dimostra che la restrizione $A[x, y] \to \Gamma(U, \mathcal{O}_X)$ è un isomorfismo.
2. Per quali anelli $A$ è $U$ uno schema affine?
:::

::: exercise exr:aff-quasi-compact {level=3}
Sia $U$ un sottoinsieme aperto di $\operatorname{Spec} A$.

1. Dimostra che $U$ è quasicompatto esattamente quando è unione di un numero finito di aperti principali, ed esattamente quando il suo complemento è $V(J)$ per un ideale $J$ finitamente generato.
2. Sia $A$ l'anello di tutte le successioni $(a_1, a_2, \dots)$ in $\mathbb{F}_2$, e sia $I$ l'ideale delle successioni con un numero finito di componenti uguali a $1$. Dimostra che $U = \operatorname{Spec} A \setminus V(I)$ è uno spazio discreto infinito, e che non è quasicompatto.
3. Dimostra che la restrizione $A \to \Gamma(U, \mathcal{O})$ è ancora un isomorfismo.
:::

::: exercise exr:aff-ultrafilters {level=3}
Un *ultrafiltro* su un insieme $S$ è un insieme $F$ di sottoinsiemi di $S$ con tre proprietà. Se $P, Q \in F$, allora $P \cap Q \in F$. Se $P \in F$ e $P \subseteq Q \subseteq S$, allora $Q \in F$. Per ogni $P \subseteq S$ esattamente uno tra $P$ e $S \setminus P$ sta in $F$. Sia $A$ l'anello di tutte le funzioni $\mathbb{N} \to \mathbb{F}_2$, e sia $1_P \in A$ la funzione che vale $1$ su $P$ e $0$ fuori da $P$.

1. Dimostra che $\mathfrak{p} \mapsto \{ P : 1_P \notin \mathfrak{p} \}$ è una biiezione da $\operatorname{Spec} A$ all'insieme degli ultrafiltri su $\mathbb{N}$.
2. Quali ultrafiltri stanno in $D(1_P)$? Quali appartengono ai numeri $n \in \mathbb{N}$? Dimostra che ce ne sono altri.
:::

::: exercise exr:aff-unit-counit {level=3}
Per il @thm:aff-adjunction il funtore $\Gamma$ dagli spazi localmente anellati alla categoria opposta degli anelli ha come aggiunto destro $\operatorname{Spec}$ (@def:adj-adjunction).

1. Descrivi l'unità $u_X : X \to \operatorname{Spec}\Gamma(X, \mathcal{O}_X)$ sui punti, e la counità. Verifica le due identità triangolari.
2. Trova $u_X$ quando $X$ è l'unione disgiunta di infinite copie di $\operatorname{Spec}\mathbb{F}_2$, una per ogni $n \in \mathbb{N}$. $u_X$ è un'applicazione aperta?
:::

::: exercise exr:aff-hausdorff {level=3}
1. Dimostra che $\operatorname{Spec} A$ è uno spazio di Hausdorff esattamente quando ogni ideale primo di $A$ è massimale. Puoi usare l'@exr:prsp-reduced-dim-zero.
2. Sia $A$ ridotto con spettro di Hausdorff. Dimostra che ogni spiga del fascio strutturale è un campo. È vero che $A$ è un prodotto di campi?
:::

::: exercise exr:aff-finite-space {level=4 source=hochster1969}
Sia $X$ uno spazio $T_0$ finito. Dimostra che $X$ è omeomorfo a $\operatorname{Spec} A$ per un opportuno anello $A$. Suggerimento: usa l'induzione sul numero di punti, con algebre su $\mathbb{Q}$. Prendi un punto $w$ tale che $\{ w \}$ sia aperto, e un anello $C$ per $X \setminus \{ w \}$. Poi unisci $C$ con un sottoanello di un dominio con un numero finito di ideali massimali, in cui $w$ sia il primo $(0)$.
:::

::: exercise exr:aff-five-fractions {level=2 compute=true}
Usa l'@alg:aff-glue.

1. Su $\operatorname{Spec}\mathbb{Z}$ incolla le cinque frazioni $\frac{19635}{1155}$, $\frac{13090}{770}$, $\frac{7854}{462}$, $\frac{5610}{330}$, $\frac{3570}{210}$. Puoi toglierne una?
2. In $\mathbb{F}_7[x]$ siano $f_i = \prod_{j \ne i}(x - j)$ per $i, j = 0, \dots, 4$, sia $g = 5x^3 + x^2 + 3$, e incolla i $gf_i/f_i$ su $\operatorname{Spec}\mathbb{F}_7[x]$. Poi incolla i $v_if_i/f_i$ con $v = (3, 2, 5, 0, 3)$ sul sottospazio chiuso $x(x - 1)(x - 2)(x - 3)(x - 4) = 0$. Perché il risultato è lo stesso?
3. Sia $m = 27720 = 8 \cdot 9 \cdot 5 \cdot 7 \cdot 11$. Su $\operatorname{Spec}\mathbb{Z}/m$ prendi $f_i = m/q_i$ con $q = (8, 9, 5, 7, 11)$, e incolla le frazioni $i f_i/f_i$, $i = 1, \dots, 5$. Quali cinque congruenze risolve il risultato?
:::

::: exercise exr:aff-lean {level=2 lean=true}
Dimostra $D(fg) = D(f) \cap D(g)$, prima su carta e poi in Lean. In Mathlib i punti di `PrimeSpectrum R` sono i primi `x.asIdeal`, e `⊓` è l'intersezione di aperti. Non usare `PrimeSpectrum.basicOpen_mul`.

```lean
import Mathlib.RingTheory.Spectrum.Prime.Topology

open PrimeSpectrum in
example (R : Type*) [CommRing R] (f g : R) :
    basicOpen (f * g) = basicOpen f ⊓ basicOpen g := by
  sorry
```
:::

::: lean exr:aff-lean
:::

## Approfondimenti

- Spiega a un amico come un numero può essere una funzione, e cosa è il polo di $7/12$ in $3$.
- Discuti con il tuo gruppo: che cosa guadagni contando $(0)$ come punto di $\operatorname{Spec}\mathbb{Z}$?
- Insegna l'incollamento di $42/6$, $70/10$ e $105/15$ a qualcuno che conosce le partizioni di unità dall'analisi. Che cosa prende il posto delle funzioni a gobba?
- Progetto: disegna $\operatorname{Spec}\mathbb{Z}[x]$ sopra i primi fino a $13$ con la curva $x^3 - x - 1 = 0$. Trova i suoi punti con un programma. Poi trova anche la fibra sopra $23$, e spiega cosa vedi.
