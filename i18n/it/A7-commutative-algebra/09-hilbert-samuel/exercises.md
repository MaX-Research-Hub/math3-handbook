---
title: Esercizi
source: content/A7-commutative-algebra/09-hilbert-samuel/exercises.md
source_hash: "33acb915"
translator: agent
reviewed_by: ""
---

::: exercise exr:hsam-plane {level=1}
Dimostra che la funzione di Hilbert di $k[x, y]$ è $n + 1$, e trova il polinomio di Hilbert e la serie di Hilbert. Fai lo stesso per l'ideale $(x, y)$ di $k[x, y]$, come modulo graduato.
:::

::: exercise exr:hsam-two-lines {level=1}
Dimostra che la serie di Hilbert di $k[x, y]/(xy)$ è $(1 + t)/(1 - t)$. Per quali valori di $n$ la funzione di Hilbert differisce dal polinomio di Hilbert?
:::

::: exercise exr:hsam-extra-point {level=1}
Dimostra che la funzione di Hilbert di $k[x, y]/(x^2, xy)$ è $1, 2, 1, 1$ e poi $1$ in ogni grado successivo. Trova un ideale omogeneo di $k[x, y]$ il cui quoziente abbia la funzione $1, 2, 2, 1, 1, \dots$.
:::

::: exercise exr:hsam-cone {level=2}
Dimostra che $k[x, y, z]/(xz - y^2)$ ha funzione di Hilbert $2n + 1$ in due modi diversi dall'@eq:hsam-cone-basis: mediante la successione esatta della moltiplicazione per $xz - y^2$, e mediante la ricorsione dell'@eq:hsam-numerator per $(y^2)$. Per il secondo metodo, spiega perché i quozienti per $(xz - y^2)$ e per $(y^2)$ hanno la stessa funzione.
:::

::: exercise exr:hsam-node-cusp {level=2}
Sia $A$ l'anello locale nell'origine del nodo o della cuspide.

1. Dimostra senza il @lem:hsam-lowest-form che $\mathfrak{m}^n = (x^n, x^{n - 1}y)$ per $n \ge 1$.
2. Dimostra che $\ell(\mathfrak{m}^n/\mathfrak{m}^{n + 1}) = 2$ per $n \ge 1$, e deduci che $\ell(A/\mathfrak{m}^n) = 2n - 1$ per $n \ge 1$.
:::

::: exercise exr:hsam-independent {level=2}
Dimostra la @prop:hsam-independent e rispondi ad altre due domande.

1. Per i polinomi $F, G \in \mathbb{Q}[n]$ con coefficienti direttori positivi e $F(n) \le G(n)$ per $n$ sufficientemente grande, dimostra che $\deg F \le \deg G$. Dimostra la proposizione usando questo fatto.
2. In $k[x, y]_{(x, y)}$ sia $\mathfrak{q} = (x^2, y^2)$. Trova il più piccolo $N$ tale che $\mathfrak{m}^N \subseteq \mathfrak{q}$.
3. Calcola $\ell(A/\mathfrak{q}^n)$ per questo $\mathfrak{q}$. $\chi_{\mathfrak{q}, A}$ e $\chi_{\mathfrak{m}, A}$ hanno lo stesso coefficiente direttore?
:::

::: exercise exr:hsam-d-le-delta {level=2}
Dimostra direttamente la @prop:hsam-d-le-delta, senza il teorema di Hilbert. Supponi che $r$ elementi generino l'ideale di definizione $\mathfrak{q}$. Limita $\ell(\mathfrak{q}^i/\mathfrak{q}^{i + 1})$ dall'alto con $\ell(A/\mathfrak{q})$ moltiplicato per il numero di monomi di grado $i$, e somma.
:::

::: exercise exr:hsam-cone-parameters {level=2}
Sia $A$ l'anello locale del cono $xz = y^2$ nell'origine.

1. Dimostra che $(x, z)$ è un sistema di parametri e che $(x, y)$ non lo è.
2. Dimostra che $\mathfrak{q} = (x, z)$ soddisfa $\mathfrak{m}^{n + 1} = \mathfrak{q}\mathfrak{m}^n$ per $n \ge 1$, e deduci che $e(\mathfrak{q}, A) = e(A)$.
:::

::: exercise exr:hsam-powers {level=2}
Sia $\mathfrak{q}$ un ideale di definizione di $A$, sia $d = \dim A$ e $a \ge 1$. Dimostra che $e(\mathfrak{q}^a, M) = a^d e(\mathfrak{q}, M)$. Deduci che $e(\mathfrak{q}, A) \le N^d e(A)$ se $\mathfrak{m}^N \subseteq \mathfrak{q}$.
:::

::: exercise exr:hsam-hilbert {level=3}
Dimostra il @thm:hsam-hilbert in un secondo modo, senza serie. Usa l'@eq:hsam-difference e l'induzione sul numero $r$ di generatori per mostrare che $H_M$ è un polinomio per $n$ sufficientemente grande, di grado al più $r - 1$. In quale punto della dimostrazione si usa che i generatori hanno grado $1$? Che cosa succede per $k[x, y]$ con $x$ di grado $1$ e $y$ di grado $2$?
:::

::: exercise exr:hsam-dim-le-d {level=3}
Dimostra la @prop:hsam-dim-le-d per un dominio $A$ con $d(A) = 1$, scrivendo ogni passaggio: gli unici primi sono $0$ e $\mathfrak{m}$. Poi dai il passo induttivo per un $A$ generale. Perché si deve passare a $A/\mathfrak{p}_0$ prima di dividere per $x$?
:::

::: exercise exr:hsam-dimension {level=3}
Dimostra il @thm:hsam-dimension a partire dalla @prop:hsam-d-le-delta, dalla @prop:hsam-dim-le-d e dal @thm:kpit-converse. Poi mostra che dal teorema si ricava il @thm:kpit-height: se un primo $\mathfrak{p}$ di un anello noetheriano $B$ è minimale sopra un ideale con $n$ generatori, allora $\operatorname{ht}(\mathfrak{p}) \le n$.
:::

::: exercise exr:hsam-order {level=3}
Sia $f \in k[x, y]$ non nullo di ordine $s \ge 1$, sia $R = k[x, y]_{(x, y)}$ e $A = R/(f)$. Dimostra che $e(A) = s$ senza l'anello graduato associato. Dimostra che per $n \ge s$ la moltiplicazione per $f$ dà una successione esatta
$$ 0 \longrightarrow R/\mathfrak{M}^{n - s} \longrightarrow R/\mathfrak{M}^n \longrightarrow A/\mathfrak{m}^n \longrightarrow 0 , $$
e calcola le lunghezze.
:::

::: exercise exr:hsam-associativity {level=3}
Sia $A$ di dimensione $d$, sia $\mathfrak{q}$ un ideale di definizione e $M$ un $A$-modulo finitamente generato. Dimostra che
$$ e(\mathfrak{q}, M) = \sum_{\mathfrak{p}} \ell_{A_{\mathfrak{p}}}(M_{\mathfrak{p}})\, e(\mathfrak{q}, A/\mathfrak{p}) , $$
dove $\mathfrak{p}$ varia tra i primi, in numero finito, con $\dim A/\mathfrak{p} = d$. Usa la catena della @prop:pdec-ass-finite. Verifica la formula su $k[x, y]/(x^2 y)$ nell'origine.
:::

::: exercise exr:hsam-samuel-theory {level=4 source=samuel1951}
Samuel costruì la teoria dell'intersezione sui numeri $e(\mathfrak{q}, A)$. Leggi come confronta un ideale di definizione con gli ideali generati da sistemi di parametri. Sia $k$ infinito. Dimostra con un esempio tuo, e poi in generale per gli anelli locali delle curve piane, che un certo parametro $u$ soddisfa $e((u), A) = e(A)$.
:::

::: exercise exr:hsam-serre {level=4 source=serre1965}
Per chi conosce il complesso di Koszul da A10. Siano $x_1, \dots, x_d$ un sistema di parametri, $\mathfrak{q}$ il suo ideale, e $H_i$ l'omologia del complesso di Koszul di $x_1, \dots, x_d$ su $M$. Serre dimostra che $e(\mathfrak{q}, M) = \sum_i (-1)^i \ell(H_i)$. Dimostra questo per $d = 1$. Poi leggi la dimostrazione generale e trova dove entra il lemma di Artin-Rees.
:::

::: exercise exr:hsam-compute {level=2 compute=true}
Calcola la funzione di Hilbert di $k[x, y, z, w]$ modulo i minori $xz - y^2$, $xw - yz$, $yw - z^2$ fino al grado $6$, e confrontala con $3n + 1$. Fallo una volta con l'algebra lineare: in grado $n$ trova il rango dei prodotti dei minori con i monomi di grado $n - 2$. Fallo di nuovo con l'@alg:hsam-monomial per $(y^2, yz, z^2)$.
:::

::: exercise exr:hsam-lean {level=2 lean=true}
La serie $p(t)/(1 - t)^d$ ha coefficienti che coincidono con un polinomio per $n$ sufficientemente grande. Dimostra questo in Lean con Mathlib, dove `invOneSubPow F d` rappresenta $1/(1 - t)^d$.

```lean
import Mathlib

example (F : Type*) [Field F] [CharZero F] (p : Polynomial F) (d : ℕ) :
    ∃! h : Polynomial F, ∃ N : ℕ, ∀ n > N,
      PowerSeries.coeff n (p * PowerSeries.invOneSubPow F d : PowerSeries F)
        = h.eval (n : F) := by
  sorry
```
:::
