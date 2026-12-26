---
title: Esercizi
source: content/A7-commutative-algebra/03-noetherian-artinian/exercises.md
source_hash: "2dd2b6a8"
translator: agent
reviewed_by: ""
---

::: exercise exr:nart-zn-length {level=1}
Dimostra che $\mathbb{Z}/n$ è artiniano per $n \ge 1$, e che la sua lunghezza come modulo su se stesso è il numero di fattori primi di $n$, contati con ripetizione. Calcola $\ell(\mathbb{Z}/360)$.
:::

::: exercise exr:nart-cubic {level=1}
Dimostra che $\mathbb{Q}[x]/(x^3 - x) \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}$, e trova l'elemento idempotente di ogni fattore come polinomio di grado al più $2$.
:::

::: exercise exr:nart-chain {level=1}
Dimostra che gli ideali di $k[x]/(x^n)$ sono gli $(x^i)$ per $0 \le i \le n$, e che formano una catena. Deduci che la sua lunghezza è $n$.
:::

::: exercise exr:nart-radical-power {level=2}
Dimostra la @prop:nart-radical-power. Se $a_1, \dots, a_m$ generano $\operatorname{rad}(I)$ e $a_i^{n_i} \in I$, mostra che $N = n_1 + \dots + n_m - m + 1$ funziona.
:::

::: exercise exr:nart-primes-maximal {level=2}
Dai una dimostrazione diretta della @prop:nart-primes-maximal. Per $x \neq 0$ nel dominio artiniano $A/\mathfrak{p}$, usa la catena $(x) \supseteq (x^2) \supseteq \cdots$ per trovare $y$ tale che $x^n = x^{n + 1} y$, e mostra che $xy = 1$.
:::

::: exercise exr:nart-finite-algebra {level=2}
Dimostra la formula dell'@eq:nart-finite-algebra. Mostra prima che un modulo semplice su un anello locale $(B, \mathfrak{n})$ è isomorfo a $B/\mathfrak{n}$.
:::

::: exercise exr:nart-idempotents {level=2}
Mostra che un anello artiniano con $r$ ideali massimali ha esattamente $2^r$ elementi idempotenti. Riprendi il conteggio della @prop:rcrt-idempotents-zn, per $\mathbb{Z}/n$. Metti in corrispondenza gli idempotenti di $\mathbb{Z}/n$ con gli insiemi di primi che dividono $n$.
:::

::: exercise exr:nart-embedded {level=2}
Sia $A = k[x, y]/(x^2, xy)$. Mostra che $A$ è noetheriano di dimensione $1$, e trova una catena discendente di ideali che non si arresta.
:::

::: exercise exr:nart-square-zero {level=2}
Sia $A = k[x, y]/(x, y)^2$. Mostra che gli ideali di $A$ sono $A$ e i $k$-sottospazi di $\mathfrak{m} = (x, y)$. Elenca gli ideali per $k = \mathbb{F}_2$, e trova una serie di composizione di $A$.
:::

::: exercise exr:nart-product-primes {level=2}
Sia $A$ noetheriano. Dimostra per induzione noetheriana che ogni ideale proprio $I$ contiene un prodotto $\mathfrak{p}_1 \cdots \mathfrak{p}_n$ di primi che contengono $I$. Deduci, senza la topologia del Capitolo 1, che $I$ ha un numero finito di primi minimali.
:::

::: exercise exr:nart-cohen {level=3}
Completa la dimostrazione del @thm:nart-cohen. Mostra che un'unione di una catena di ideali non finitamente generati non è finitamente generata, e dimostra l'@eq:nart-cohen.
:::

::: exercise exr:nart-structure-unique {level=3}
Dimostra l'unicità nel @thm:nart-structure. Se $A \cong B_1 \times \dots \times B_s$ con anelli locali $B_j$, trova gli ideali massimali di $A$, e mostra che la localizzazione nel $j$-esimo dà $B_j$.
:::

::: exercise exr:nart-powers {level=3}
Sia $A$ noetheriano e $\mathfrak{m}$ un ideale massimale. Mostra che $A/\mathfrak{m}^n$ è un anello locale artiniano per ogni $n \ge 1$. Per $A = k[x_1, \dots, x_d]$ e $\mathfrak{m} = (x_1, \dots, x_d)$, mostra che $\ell(A/\mathfrak{m}^n) = \binom{n + d - 1}{d}$.
:::

::: exercise exr:nart-finite-residue {level=3}
Mostra che un anello artiniano i cui campi residui sono tutti finiti è un anello finito.
:::

::: exercise exr:nart-akizuki {level=4 source=akizuki1935}
Akizuki dimostrò che un anello commutativo con $1$ le cui catene discendenti di ideali si arrestano è noetheriano.

1. Sia $A$ un anello artiniano e $K$ un ideale minimale non nullo. Mostra che $K = (a)$ per ogni $a \neq 0$ in $K$, e che $K \cong A/\mathfrak{m}$ per un ideale massimale $\mathfrak{m}$.
2. Sia $A$ un anello artiniano con $1$ e $J$ il suo radicale di Jacobson. Prendi $N$ tale che $J^N = J^{N + 1}$ e poni $I = J^N$. Se $I \neq 0$, scegli un ideale $K$ minimale tale che $IK \neq 0$. Mostra che $K = (a)$ è principale, che $Ia = (a)$, e giungi a una contraddizione con $a = ya$, $y \in J$.
3. L'@exr:jrad-hopkins1939, mostra che un anello senza $1$ può essere artiniano e non noetheriano. Dove si usa l'$1$ nel punto 2?
:::

::: exercise exr:nart-hopkins {level=4 source=hopkins1939}
Hopkins e Levitzki dimostrarono che un anello artiniano a sinistra, non necessariamente commutativo, è noetheriano a sinistra [@levitzki1940].

1. Sia $k$ un campo e $T$ l'anello delle matrici triangolari superiori $2 \times 2$ su $k$. Trova una serie di composizione di $T$ come modulo sinistro su se stesso, e la sua lunghezza.
2. Mostra che le matrici strettamente triangolari superiori formano il radicale di Jacobson di $T$, e che il suo quadrato è $0$.
3. Sia $R$ artiniano a sinistra con radicale di Jacobson $J$, tale che $J^n = 0$ e $R/J$ è semisemplice. Spiega come la dimostrazione del @lem:nart-chain-length mostra che $R$ ha lunghezza finita.
:::

::: exercise exr:nart-compute {level=2 compute=true}
Usa l'@alg:nart-split-zn e l'@alg:nart-split-poly. Scomponi $\mathbb{Z}/360$ in fattori locali con i rispettivi idempotenti. Poi verifica che gli idempotenti di $\mathbb{Q}[x]/(x^4 - 1)$ sono $e_1 = \tfrac14 (x + 1)(x^2 + 1)$, $e_{-1} = -\tfrac14 (x - 1)(x^2 + 1)$ e $e_i = \tfrac12 (1 - x^2)$, con le loro somme. Riducili modulo $5$ e confronta con l'uscita del programma per $p = 5$. Che cosa succede modulo $2$?
:::

::: exercise exr:nart-lean {level=2 lean=true}
In Mathlib un anello di dimensione $0$ è un anello in cui vale `Ring.KrullDimLE 0 R`. Enuncia il @thm:nart-akizuki e dimostralo usando la libreria.

```lean
import Mathlib

example (R : Type*) [CommRing R] :
    IsArtinianRing R ↔ IsNoetherianRing R ∧ Ring.KrullDimLE 0 R := by
  sorry
```
:::
