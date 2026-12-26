---
title: Potenze simmetriche
source: content/A2-advanced-linear-algebra/12-exterior-algebra/07-wedge-symmetric.md
source_hash: "31df425e"
translator: agent
reviewed_by: ""
---

Un'applicazione $k$-lineare $f : V^k \to W$ è simmetrica se $f(v_{\sigma(1)}, \dots, v_{\sigma(k)}) = f(v_1, \dots, v_k)$ per ogni permutazione $\sigma$. Il prodotto scalare su $\mathbb{R}^n$ è un esempio. La costruzione della potenza esterna funziona anche per queste applicazioni, e lo spazio che si ottiene è uno spazio di polinomi.

::: definition def:wedge-symmetric-power (Potenza simmetrica)
Sia $V$ uno spazio vettoriale su $F$ e $k \ge 1$. Una **potenza simmetrica** $S^k V$ è uno spazio vettoriale dotato di un'applicazione $k$-lineare simmetrica $V^k \to S^k V$, scritta $(v_1, \dots, v_k) \mapsto v_1 v_2 \cdots v_k$. Ha la seguente proprietà universale: per ogni spazio vettoriale $W$ e ogni applicazione $k$-lineare simmetrica $f : V^k \to W$ esiste un'unica applicazione lineare $L : S^k V \to W$ tale che $L(v_1 \cdots v_k) = f(v_1, \dots, v_k)$ per ogni $v_1, \dots, v_k$. Poniamo $S^0 V = F$.
:::

::: lean def:wedge-symmetric-power
:::

La costruzione è quella della @prop:wedge-construction con un sottospazio diverso: $S^k V$ è il quoziente di $V^{\otimes k}$ per il sottospazio generato dalle differenze $\cdots \otimes v_i \otimes \cdots \otimes v_j \otimes \cdots - \cdots \otimes v_j \otimes \cdots \otimes v_i \otimes \cdots$, dove i punti indicano gli stessi vettori da entrambe le parti. La dimostrazione è identica, e l'@exr:wedge-symmetric-construction ti chiede di scriverla. In $S^k V$ i fattori commutano, quindi un prodotto di vettori della base dipende solo da quante volte appare ciascun $e_i$. Per $a = (a_1, \dots, a_n)$ con $a_i \ge 0$ scriviamo $e^a = e_1^{a_1} \cdots e_n^{a_n}$ per il prodotto con $a_i$ fattori $e_i$.

::: theorem thm:wedge-symmetric-basis (Base della potenza simmetrica) {lean="none: Mathlib has the symmetric power, but not its basis of monomials or its dimension"}
Siano $e_1, \dots, e_n$ una base di $V$ e $k \ge 0$. Gli elementi $e^a$ con $a_1 + \dots + a_n = k$ formano una base di $S^k V$, e
$$ \dim S^k V = \binom{n + k - 1}{k} . $$
L'applicazione lineare $S^k V \to F[x_1, \dots, x_n]$ definita da $e^a \mapsto x_1^{a_1} \cdots x_n^{a_n}$ è un isomorfismo sullo spazio dei polinomi omogenei di grado $k$.
:::

::: proof
Sviluppiamo $v_1 \cdots v_k$ per linearità: ogni termine è un multiplo di qualche $e^a$, quindi gli $e^a$ generano $S^k V$. Per l'indipendenza, mandiamo $v \in V$ nel polinomio lineare $\ell_v = \sum_i v_i x_i$, dove $v_i$ sono le coordinate di $v$. Il prodotto $\ell_{v_1} \cdots \ell_{v_k}$ è $k$-lineare e simmetrico, quindi induce un'applicazione lineare $L$ su $S^k V$, che manda $e^a$ nel monomio $x_1^{a_1} \cdots x_n^{a_n}$, e i monomi distinti sono linearmente indipendenti nell'anello dei polinomi. Quindi gli $e^a$ sono indipendenti e $L$ è un isomorfismo sullo spazio dei polinomi omogenei di grado $k$. Una lista $a$ con $a_1 + \dots + a_n = k$ corrisponde a una fila di $k$ palline e $n - 1$ pareti, quindi ce ne sono $\binom{n + k - 1}{k}$.
:::

A differenza di $\Lambda^k V$, lo spazio $S^k V$ non è nullo per nessun $k$, poiché $e_1^k \ne 0$. La @fig:wedge-symmetric confronta le due potenze per $n = 3$.

::: figure fig:wedge-symmetric {fig=a2-wedge-symmetric width=1}
(a) La base di $S^3 F^3$: i dieci monomi $x^a y^b z^c$ con $a + b + c = 3$, disposti in un triangolo con $x^3$, $y^3$ e $z^3$ nei vertici. (b) Le dimensioni di $S^k F^3$ e $\Lambda^k F^3$ per $k = 0, \dots, 5$. Le prime sono $\binom{k + 2}{2} = 1, 3, 6, 10, 15, 21$; le seconde sono $\binom{3}{k} = 1, 3, 3, 1, 0, 0$.
:::

## Forme quadratiche

Una forma bilineare simmetrica $b$ su $V$ equivale a un funzionale lineare su $S^2 V$, e la sua forma quadratica $q(v) = b(v, v)$ è il valore di quel funzionale in $v^2 \in S^2 V$. In coordinate, $q(x) = x^{\mathsf T} B x$ con la matrice simmetrica $B = [b(e_i, e_j)]$, che è una [[quadratic-form|forma quadratica]] di A1 (@def:quadratic-form) quando $F = \mathbb{R}$.

Se $1 + 1 \ne 0$ in $F$, allora $q$ determina $b$:
$$ b(u, v) = \tfrac{1}{2} \big( q(u + v) - q(u) - q(v) \big) . $$ {#eq:wedge-polarization}
Questa è l'espansione $(u + v)^2 = u^2 + 2uv + v^2$ in $S^2 V$. Su $\mathbb{F}_2$ non funziona: le forme $b(x, y) = x_1 y_2 + x_2 y_1$ e $b = 0$ su $\mathbb{F}_2^2$ hanno la stessa forma quadratica $q(x) = 2 x_1 x_2 = 0$.

## Due metà del quadrato del prodotto tensoriale

Per $k = 2$ entrambe le potenze sono quozienti di $V \otimes V$, e se $1 + 1 \ne 0$ le due potenze lo scompongono. Sia $\tau$ lo scambio $u \otimes v \mapsto v \otimes u$ dell'@exr:tp-sym-alt, e siano $\mathrm{Sym}$ e $\mathrm{Alt}$ i tensori con $\tau t = t$ e $\tau t = -t$ rispettivamente.

::: proposition prop:wedge-tensor-square (Il quadrato del prodotto tensoriale si scompone) {lean="none: Mathlib has no splitting of the tensor square into its symmetric and alternating parts"}
Se $1 + 1 \ne 0$ in $F$, allora $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$. L'applicazione quoziente $V \otimes V \to \Lambda^2 V$ manda $\mathrm{Alt}$ isomorficamente su $\Lambda^2 V$ e ha nucleo $\mathrm{Sym}$, e l'applicazione quoziente $V \otimes V \to S^2 V$ manda $\mathrm{Sym}$ isomorficamente su $S^2 V$ e ha nucleo $\mathrm{Alt}$. In termini di dimensioni, $n^2 = \binom{n + 1}{2} + \binom{n}{2}$.
:::

::: proof
Ogni tensore è $t = \frac{1}{2}(t + \tau t) + \frac{1}{2}(t - \tau t)$, e un tensore che appartiene a entrambe le parti soddisfa $t = -t$, quindi $t = 0$. Per la @prop:wedge-construction il nucleo di $V \otimes V \to \Lambda^2 V$ è generato dai tensori $v \otimes v$. Essi appartengono a $\mathrm{Sym}$ e lo generano, poiché $u \otimes v + v \otimes u = (u + v) \otimes (u + v) - u \otimes u - v \otimes v$. Quindi il nucleo è $\mathrm{Sym}$ e l'applicazione è un isomorfismo su $\mathrm{Alt}$. Il nucleo di $V \otimes V \to S^2 V$ è generato dagli $u \otimes v - v \otimes u$, che generano $\mathrm{Alt}$, e vale lo stesso ragionamento.
:::

In termini di matrici, interpretando $u \otimes v$ come $u v^{\mathsf T}$ come nel Capitolo 11, lo scambio è la trasposizione, e la proposizione corrisponde alla scomposizione di una matrice quadrata in parte simmetrica e parte antisimmetrica, $M = \frac{1}{2}(M + M^{\mathsf T}) + \frac{1}{2}(M - M^{\mathsf T})$. Per $k \ge 3$ i tensori simmetrici e quelli alternanti non riempiono più $V^{\otimes k}$.

::: check chk:wedge-symmetric
1. Calcola $\dim S^2 F^3$ e $\dim S^3 F^2$, ed elenca gli elementi della base $e^a$ di $S^2 F^3$.
2. Quale matrice simmetrica corrisponde alla forma quadratica $q(x) = x_1^2 + 4 x_1 x_2 + 3 x_2^2$?
3. Scomponi $M = \begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$ in una parte simmetrica e una parte antisimmetrica.
:::
