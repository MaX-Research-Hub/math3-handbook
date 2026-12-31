---
title: Esercizi
source: content/G7-algebraic-varieties/02-projective-varieties/exercises.md
source_hash: "51b86bfb"
translator: agent
reviewed_by: ""
---

::: exercise exr:pvar-hyperbola-infinity {level=1}
Trova i punti all'infinito dell'iperbole $x^2 - y^2 = 1$ su $k$. Quanti sono in caratteristica $2$?
:::

::: exercise exr:pvar-parabola-tangent {level=1}
Scrivi la chiusura proiettiva di $y = x^2$ in $\mathbb{P}^2$ e trova tutti i punti comuni della chiusura con la retta all'infinito. Dimostra che nel pezzo $y \ne 0$ la retta all'infinito è la tangente alla curva nel suo punto all'infinito.
:::

::: exercise exr:pvar-space-f3 {level=1}
Quanti punti ha $\mathbb{P}^3(\mathbb{F}_3)$? Quanti di essi stanno in un dato piano, e quante rette passano per un dato punto?
:::

::: exercise exr:pvar-rank-xyz {level=1}
Trova il rango di $xy + yz + zx$ su $\mathbb{C}$. Questa forma è un prodotto di due forme lineari?
:::

::: exercise exr:pvar-homogeneous-ideal {level=2}
Dimostra che un ideale $J$ di $S = k[x_0, \dots, x_n]$ è omogeneo se e solo se è generato da forme. Poi stabilisci se $(x + y^2, \, x - y^2)$ è omogeneo quando $\operatorname{char} k \ne 2$, e quando $\operatorname{char} k = 2$.
:::

::: exercise exr:pvar-ideal-homogeneous {level=2}
1. Sia $K$ un campo infinito e $X \subseteq \mathbb{P}^n(K)$. Dimostra che l'ideale $I(X)$ dei polinomi che si annullano su tutti i vettori di coordinate dei punti di $X$ è omogeneo.
2. Sia $K = \mathbb{F}_2$ e $X = \{ [1 : 0] \}$ in $\mathbb{P}^1(\mathbb{F}_2)$. Dimostra che $I(X)$ non è omogeneo.
:::

::: exercise exr:pvar-linear {level=2}
Dimostra la parte 2 della @prop:pvar-linear. Quali punti di $L$ e $M$ contiene la retta?
:::

::: exercise exr:pvar-irreducible-cone {level=2}
Sia $X$ una varietà proiettiva non vuota. Dimostra che le seguenti condizioni sono equivalenti: $X$ è irriducibile, il cono affine $C(X)$ è irriducibile, e $I(X)$ è un ideale primo.
:::

::: exercise exr:pvar-closure-irreducible {level=2}
1. Dimostra che la chiusura proiettiva di una varietà affine irriducibile è irriducibile.
2. Sia $X \subseteq \mathbb{A}^n$ una varietà affine con componenti irriducibili $X_1, \dots, X_r$. Dimostra che le componenti irriducibili di $\overline{X}$ sono $\overline{X_1}, \dots, \overline{X_r}$ e che nessuna di esse è contenuta in $H_\infty$.
:::

::: exercise exr:pvar-cubic-ideal {level=3}
Sia $C$ la cubica sghemba e siano $Q_1, Q_2, Q_3$ le forme dell'@eq:pvar-three-quadrics.

1. Dimostra che modulo $(Q_1, Q_2, Q_3)$ ogni monomio è uguale a un monomio $x_0^ax_3^b$, $x_0^ax_1x_3^b$ oppure $x_0^ax_2x_3^b$.
2. Dimostra che $I(C) = (Q_1, Q_2, Q_3)$.
3. Dimostra che $I(C)$ è primo.
:::

::: exercise exr:pvar-frames {level=3}
1. Siano $p_0, \dots, p_{n + 1}$ punti di $\mathbb{P}^n$ in posizione lineare generale. Dimostra che un'applicazione proiettiva che fissa ogni $p_i$ è l'identità. Concludi che l'applicazione della @prop:pvar-frames è unica.
2. Conta le liste di quattro punti di $\mathbb{P}^2(\mathbb{F}_q)$ senza tre punti allineati. Usa la parte 1 per trovare il numero di elementi di $\mathrm{PGL}_3(\mathbb{F}_q)$.
:::

::: exercise exr:pvar-char-two {level=3}
Sia $\operatorname{char} k = 2$ e sia $X$ la conica $x^2 + yz = 0$ in $\mathbb{P}^2$.

1. Dimostra che ogni retta per $p = [1 : 0 : 0]$ incontra $X$ in esattamente un punto.
2. Dimostra che se $\operatorname{char} k \ne 2$, nessuna conica di rango $3$ ha un punto $p$ del piano con questa proprietà.
:::

::: exercise exr:pvar-transversals {level=3}
Siano $L_1, L_2, L_3$ tre rette in $\mathbb{P}^3$, due a due sghembe. Dimostra che le rette che incontrano tutte e tre sono a due a due sghembe, che esattamente una di esse passa per ogni punto di $L_1$, e che la loro unione è una quadrica di rango $4$ quando $\operatorname{char} k \ne 2$.
:::

::: exercise exr:pvar-four-points {level=3}
Sia $X$ un insieme di quattro punti di $\mathbb{P}^2$, senza tre punti allineati. Dimostra che $I(X)$ è generato da due forme di grado $2$.
:::

::: exercise exr:pvar-pappus {level=4 source=hartshorne1967}
Sia $D$ un *anello con divisione*: un anello in cui $1 \ne 0$ e ogni elemento non nullo ha un inverso, ma non si assume che $ab = ba$. I punti e le rette del piano $\mathbb{P}^2(D)$ sono i sottospazi a sinistra di $D^3$ di dimensione $1$ e $2$. Il *teorema di Pappo* è l'enunciato: se $A_1, A_2, A_3$ sono punti distinti su una retta $\ell$ e $B_1, B_2, B_3$ sono punti distinti su un'altra retta $m$, tutti diversi da $\ell \cap m$, allora i tre punti
$$ A_1B_2 \cap A_2B_1 , \qquad A_2B_3 \cap A_3B_2 , \qquad A_1B_3 \cap A_3B_1 $$
stanno su una retta. Dimostra che il teorema di Pappo vale in $\mathbb{P}^2(D)$ se e solo se $D$ è commutativo. Puoi usare il fatto che le rette e i punti di $\mathbb{P}^2(D)$ soddisfano la formula della dimensione, e che le matrici invertibili agiscono con $v \mapsto vM$ sui vettori riga.
:::

::: exercise exr:pvar-rational-normal-curve {level=4 source=harris1992}
Sia $n \ge 2$. Una *curva normale razionale* in $\mathbb{P}^n$ è l'immagine di $[s : t] \mapsto [F_0(s, t) : \dots : F_n(s, t)]$, dove $F_0, \dots, F_n$ è una base delle forme di grado $n$ in $s$ e $t$. Per $n = 2$ e $n = 3$ queste sono le coniche di rango $3$ (quando $\operatorname{char} k \ne 2$) e le cubiche sghembe. Dimostra che per $n + 3$ punti di $\mathbb{P}^n$ in posizione lineare generale passa esattamente una curva normale razionale.
:::

::: exercise exr:pvar-conics-f5 {level=2 compute=true}
Scrivi un programma che esamini tutte le coniche su $\mathbb{F}_5$, cioè tutti i punti di $\mathbb{P}^5(\mathbb{F}_5)$, e le ordini per rango e numero di punti. Poi calcola a mano i numeri delle coniche di rango $1$ e rango $2$, e confronta.
:::

::: exercise exr:pvar-homogenize-product {level=2 lean=true}
1. Dimostra la parte 3 del @lem:pvar-homogenization: per $f$ e $g$ non nulli in $k[x_1, \dots, x_n]$ si ha $(fg)^{\mathrm{h}} = f^{\mathrm{h}}g^{\mathrm{h}}$.
2. Per una variabile, `Polynomial.homogenize` in Mathlib prende un polinomio e un grado, e restituisce una forma in due variabili. Dimostra la regola in Lean, anche per il polinomio nullo.

```lean
import Mathlib

open Polynomial

example {k : Type*} [Field k] (f g : k[X]) :
    (f * g).homogenize (f * g).natDegree =
      f.homogenize f.natDegree * g.homogenize g.natDegree := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico come due rette parallele si incontrano nel piano proiettivo.
- Discuti: un'ellisse, una parabola e un'iperbole sono un'unica conica in $\mathbb{P}^2$, a meno di coordinate. Che cosa si perde e che cosa si guadagna?
- Spiega l'idea principale: perché servono equazioni omogenee?
- Progetto: disegna una cubica nelle tre carte affini di $\mathbb{P}^2$, e chiedi a un altro lettore di trovare quali punti corrispondono tra loro.
