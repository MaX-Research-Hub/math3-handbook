---
title: Esercizi
source: content/A6-modules/04-pid-modules-at-work/exercises.md
source_hash: "8cdc235a"
translator: agent
reviewed_by: ""
---

::: exercise exr:pidm-smith-three {level=1}
Trova la forma normale di Smith di $\begin{pmatrix} 2 & 4 & 4 \\ -6 & 6 & 12 \\ 10 & -4 & -16 \end{pmatrix}$ con le mosse, e verificala con i minori. Quale gruppo abeliano ha questa matrice come matrice delle relazioni?
:::

::: exercise exr:pidm-order-72 {level=1}
1. Elenca i fattori invarianti dei sei gruppi abeliani di ordine $72$.
2. Quale di essi è $\mathbb{Z}/4 \oplus \mathbb{Z}/18$, e quale è $\mathbb{Z}/6 \oplus \mathbb{Z}/12$?
3. Conta gli elementi di ordine $2$ e di ordine $3$ in ciascun gruppo.
:::

::: exercise exr:pidm-relations-two {level=1}
Trova il gruppo abeliano con generatori $e_1, e_2$ e relazioni $2e_1 + 4e_2 = 0$ e $6e_1 + 2e_2 = 0$.
:::

::: exercise exr:pidm-hermite-two {level=1}
Trova la forma normale di Hermite di $\begin{pmatrix} 3 & 6 & 9 \\ 4 & 5 & 6 \end{pmatrix}$. Il vettore $(1, 2, 3)$ appartiene al sottogruppo di $\mathbb{Z}^3$ generato dalle righe?
:::

::: exercise exr:pidm-cycle-four {level=1}
Prendi il ciclo $C_4$ con vertici $1, 2, 3, 4$ in ordine e pozzo $4$.

1. Elenca le otto configurazioni stabili sui vertici $1, 2, 3$.
2. Esegui la prova della @def:pidm-recurrent su $(0, 1, 1)$, su $(1, 0, 0)$ e su $(0, 1, 0)$.
3. Trova le quattro configurazioni ricorrenti.
:::

::: exercise exr:pidm-integer-solutions {level=2}
Trova tutte le soluzioni intere di $6x + 10y + 15z = 7$. Dai una base delle soluzioni di $6x + 10y + 15z = 0$, e verifica che sia una base.
:::

::: exercise exr:pidm-square-diagonal {level=2}
Sia $G$ il quadrato $1, 2, 3, 4$ con la diagonale $13$.

1. Scrivi il laplaciano $L$ e il laplaciano ridotto $L_4$.
2. Trova la forma normale di Smith di $L_4$ con le mosse, e concludi che $K(G) \cong \mathbb{Z}/8$.
3. Trova le configurazioni stabili, e verifica che $8$ di esse sono ricorrenti.
:::

::: exercise exr:pidm-jordan-four {level=2}
Per una matrice complessa $A$ di tipo $4 \times 4$, la forma normale di Smith di $xI - A$ è $\operatorname{diag}(1, 1, x - 2, (x - 2)(x - 3)^2)$.

1. Trova il polinomio caratteristico e il polinomio minimo di $A$.
2. Trova la forma razionale e la forma di Jordan di $A$.
3. Trova i ranghi di $A - 2I$ e $A - 3I$.
:::

::: exercise exr:pidm-repeated-root {level=2}
Trova la soluzione generale di $a_{n+3} = -a_{n+2} + a_{n+1} + a_n$, e la soluzione con $a_0 = 1$, $a_1 = 0$, $a_2 = 3$.
:::

::: exercise exr:pidm-system-ode {level=2}
Sia $A = \begin{pmatrix} 1 & 1 \\ -1 & 3 \end{pmatrix}$.

1. Trova la forma di Jordan di $A$.
2. Usa la @prop:pidm-exp-jordan per dire quali funzioni compaiono nelle soluzioni di $x' = Ax$.
3. Trova la soluzione con $x(0) = (1, 0)$, e verificala.
:::

::: exercise exr:pidm-compute {level=2 compute=true}
La ruota $W_n$ è il ciclo $C_n$ con un vertice in più unito a tutti gli $n$ vertici del ciclo.

1. Con `examples/A6/pidwork`, oppure con un programma tuo, calcola i fattori invarianti di $K(W_n)$ per $n = 3, \dots, 12$.
2. Confronta i numeri con i numeri di Fibonacci $F_n$ e i numeri di Lucas $L_n$ ($F_1 = F_2 = 1$, $L_1 = 1$, $L_2 = 3$), e indovina $K(W_n)$ per $n$ dispari e per $n$ pari.
:::

::: exercise exr:pidm-lean {level=2 lean=true}
In Mathlib, `ZMod.chineseRemainder` prende una dimostrazione che $m$ e $n$ sono coprimi e dà un isomorfismo di anelli `ZMod (m * n) ≃+* ZMod m × ZMod n`. Dimostra che $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$ come anelli.

```lean
example : ZMod 6 ≃+* ZMod 2 × ZMod 3 :=
  sorry
```
:::

::: exercise exr:pidm-hermite-count {level=3}
1. Usa il @thm:pidm-hermite per dimostrare che i sottogruppi di indice $N$ di $\mathbb{Z}^3$ corrispondono alle matrici $3 \times 3$ in forma normale di Hermite con $\det = N$.
2. Dimostra che $\mathbb{Z}^3$ ha $p^2 + p + 1$ sottogruppi di indice $p$, per $p$ primo.
3. Elenca i sette sottogruppi di indice $2$.
:::

::: exercise exr:pidm-local-global {level=3}
Sia $A$ una matrice intera $m \times n$ e $b \in \mathbb{Z}^m$. Dimostra che $Ax = b$ ha una soluzione in $\mathbb{Z}^n$ esattamente quando $Ax \equiv b \pmod N$ ha una soluzione per ogni $N \geq 2$. Dai un esempio in cui $Ax = b$ ha una soluzione razionale ma nessuna soluzione intera.
:::

::: exercise exr:pidm-critical-tree {level=3}
Sia $T$ un albero con almeno due vertici, e $q$ un vertice. Sia $u \neq q$ una foglia, con vicino $w$.

1. Dimostra che una mossa di colonna e una mossa di riga trasformano $L_q(T)$ in $(1) \oplus L_q(T - u)$.
2. Deduci che $K(T) = 0$, così che $T$ ha esattamente una configurazione ricorrente. Dimostra che questa configurazione mette $\deg v - 1$ gettoni su ogni $v \neq q$.
:::

::: exercise exr:pidm-recurrence-module {level=3}
Sia $f = x^d + c_{d-1}x^{d-1} + \dots + c_0$ su un campo $k$.

1. Sia $u \in S_f$ la soluzione con $u_0 = \dots = u_{d-2} = 0$ e $u_{d-1} = 1$. Dimostra che $u, x \cdot u, \dots, x^{d-1} \cdot u$ è una base di $S_f$ su $k$.
2. Deduci che $g \mapsto g \cdot u$ dà un isomorfismo $k[x]/(f) \cong S_f$ di $k[x]$-moduli.
3. Deduci che l'annullatore di $S_f$ è $(f)$.
:::

::: exercise exr:pidm-hermite1851 {level=4 source=hermite1851}
Hermite ridusse un sistema di forme lineari a coefficienti interi a una forma triangolare, e la forma della @def:pidm-hermite-form porta il suo nome.

1. Dimostra che il numero dei sottogruppi di indice $N$ di $\mathbb{Z}^n$ è la somma di $d_2 d_3^2 \cdots d_n^{n-1}$ su tutte le scomposizioni ordinate $N = d_1 d_2 \cdots d_n$ con $d_i$ positivi.
2. Verifica che per $n = 2$ questa è la somma dei divisori di $N$, come nella @prop:snf-sublattice-count.
3. Dimostra che $\mathbb{Z}^3$ ha $1 + p + 2p^2 + p^3 + p^4$ sottogruppi di indice $p^2$, che è $35$ per $p = 2$.
:::

::: exercise exr:pidm-sandpile {level=4 source=dhar1990}
Sia $G$ connesso con pozzo $q$, e sia $\beta_v$ il numero di lati da $v$ a $q$.

1. Dimostra che lo scatto di tutti i vertici $v \neq q$, una volta ciascuno, cambia $c$ in $c - \beta$. Deduci che una configurazione ricorrente $c$ è la stabilizzazione di $c + \beta$.
2. Dimostra che lo scatto di un vertice non cambia la classe laterale di $c$ in $\mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$.
3. Su $C_4$ con pozzo $4$, dimostra che $(1, 0, 1)$ è la configurazione ricorrente nella classe laterale di $0$, e che $c \mapsto c_1 + 2c_2 + 3c_3 \bmod 4$ manda le quattro configurazioni ricorrenti su $\mathbb{Z}/4$.
4. Leggi la dimostrazione del @thm:pidm-recurrent-group in [@biggs1999], e verificala su $K_3$ con pozzo $3$.
:::
