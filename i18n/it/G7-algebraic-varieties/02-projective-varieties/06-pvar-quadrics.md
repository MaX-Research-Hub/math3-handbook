---
title: Cambiamenti di coordinate e quadriche
source: content/G7-algebraic-varieties/02-projective-varieties/06-pvar-quadrics.md
source_hash: "89befd87"
translator: agent
reviewed_by: ""
---

## Il gruppo lineare proiettivo

Una matrice invertibile $A$ di ordine $n + 1$ trasforma le rette per $0$ in rette per $0$. Induce quindi una biiezione $[a] \mapsto [Aa]$ di $\mathbb{P}^n$, che chiamiamo *applicazione proiettiva* o *cambiamento di coordinate*.

::: lemma lem:pvar-pgl (Applicazioni proiettive uguali) {lean="none: Mathlib has the projective linear group as a quotient of GL by the scalars, but not the action of a matrix on Projectivization with this criterion"}
Due matrici invertibili $A$ e $B$ definiscono la stessa applicazione proiettiva di $\mathbb{P}^n$ esattamente quando $B = \lambda A$ per qualche $\lambda \ne 0$ in $k$.
:::

::: proof
Se $B = \lambda A$, allora $[Ba] = [Aa]$ per ogni $a$. Viceversa, supponi che le applicazioni siano uguali. Allora $M = A^{-1}B$ fissa ogni punto, quindi ogni vettore non nullo è un autovettore di $M$. Per $u$ e $v$ indipendenti, sia $Mu = \lambda u$, $Mv = \mu v$ e $M(u + v) = \nu(u + v)$. Confrontando i coefficienti ottieni $\lambda = \nu = \mu$. Quindi tutti gli autovalori sono uguali, $M = \lambda I$ e $B = \lambda A$.
:::

Il gruppo delle applicazioni proiettive è quindi $\mathrm{PGL}_{n + 1}(k)$, il gruppo $\mathrm{GL}_{n + 1}(k)$ modulo i multipli non nulli dell'identità. Un'applicazione proiettiva $T : [a] \mapsto [Aa]$ trasforma l'insieme degli zeri di una forma $F(x)$ nell'insieme degli zeri di $F(A^{-1}x)$, che è una forma dello stesso grado. Quindi $T$ è un omeomorfismo e trasforma gli spazi lineari in spazi lineari della stessa dimensione. Due varietà sono *proiettivamente equivalenti* se un'applicazione proiettiva trasforma una nell'altra. Un'applicazione proiettiva può portare un iperpiano qualsiasi in un altro qualsiasi, quindi qui l'iperpiano all'infinito non ha un ruolo speciale.

::: example ex:pvar-swap (Dalla parabola all'iperbole)
L'applicazione proiettiva $[x : y : z] \mapsto [y : z : x]$ trasforma la curva $x^2 = yz$ nella curva $z^2 = xy$. Nel pezzo $z = 1$ la prima curva è la parabola $y = x^2$ e la seconda è l'iperbole $xy = 1$. In coordinate affini l'applicazione è $(x, y) \mapsto (y/x, \, 1/x)$. La retta $x = 0$ va all'infinito.
:::

## Quadriche per rango

Supponi $\operatorname{char} k \ne 2$. Una forma $Q$ di grado $2$ in $x_0, \dots, x_n$ è $Q(x) = x^{\mathsf T}Mx$ per un'unica matrice simmetrica $M$: l'elemento $m_{ii}$ è il coefficiente di $x_i^2$, e $m_{ij}$ è la metà del coefficiente di $x_ix_j$ (A2, @thm:form-polarization). Il *rango* di $Q$ è il rango di $M$. Un cambio di coordinate sostituisce $M$ con una [[congruent-matrices|matrice congruente]] $P^{\mathsf T}MP$, quindi non ne cambia il rango.

::: theorem thm:pvar-quadrics (Quadriche per rango) {lean="none: Mathlib has the diagonalization of quadratic forms, but not the normal form x_0^2 + ... + x_(r-1)^2 over an algebraically closed field with the classes of quadrics in P^n"}
Sia $k$ algebricamente chiuso con $\operatorname{char} k \ne 2$. Sia $n \ge 1$ e sia $Q$ una forma non nulla di grado $2$ su $\mathbb{P}^n$, di rango $r$.

1. Esiste una matrice invertibile $P$ tale che $Q(Px) = x_0^2 + x_1^2 + \dots + x_{r - 1}^2$.
2. Due quadriche $V(Q)$ e $V(Q')$ sono proiettivamente equivalenti se e solo se $Q$ e $Q'$ hanno lo stesso rango. Esistono quindi $n + 1$ classi di quadriche in $\mathbb{P}^n$, per $r = 1, \dots, n + 1$.
3. $Q$ è prodotto di due forme lineari se e solo se $r \le 2$.
:::

::: proof
1. La matrice $M$ è congruente a una matrice diagonale $\operatorname{diag}(d_0, \dots, d_n)$ (A2, @thm:form-orthogonal-basis). La congruenza conserva il rango, quindi esattamente $r$ tra i $d_i$ sono diversi da $0$ e, dopo una permutazione delle coordinate, sono $d_0, \dots, d_{r - 1}$. Il campo contiene i $c_i$ con $c_i^2 = d_i$. Sostituisci $x_i$ con $x_i/c_i$ per $i < r$.
2. Se i ranghi coincidono, la parte 1 dà un'applicazione proiettiva da ogni quadrica alla quadrica $x_0^2 + \dots + x_{r - 1}^2 = 0$, quindi sono equivalenti. Viceversa, supponi che un'applicazione proiettiva trasformi $V(Q)$ in $V(Q')$. Cambia le coordinate in $Q'$, e questo non ne cambia il rango, e supponi $V(Q) = V(Q')$. Per il @thm:pvar-nullstellensatz, $\operatorname{rad}(Q) = \operatorname{rad}(Q')$, poiché $V(Q) \ne \emptyset$ per la @prop:pvar-line-hypersurface. Se $Q$ non ha fattori ripetuti, allora $\operatorname{rad}(Q) = (Q)$, quindi $Q$ divide $Q'$. Tutte e due hanno grado $2$, quindi $Q' = cQ$ e i ranghi coincidono. Lo stesso vale se $Q'$ non ha fattori ripetuti. Se li hanno tutte e due, allora ognuna è una costante per il quadrato di una forma lineare e tutte e due hanno rango $1$.
3. Se $r \le 2$, allora per la parte 1 possiamo prendere $Q = x_0^2$ oppure $Q = x_0^2 + x_1^2 = (x_0 + ix_1)(x_0 - ix_1)$ con $i^2 = -1$. Viceversa, sia $Q = \ell m$ con $\ell$ e $m$ forme lineari. Scegli le coordinate in cui $\ell$ è $y_0$ e $m$ è $cy_0$ oppure $y_1$. La matrice di $Q$ in queste coordinate è $0$ ovunque tranne nel blocco in alto a sinistra di ordine $2$, quindi $r \le 2$.
:::

Il nucleo di $M$ ha un significato geometrico. Nelle coordinate della parte 1 è lo spazio $x_0 = \dots = x_{r - 1} = 0$, e lo spazio lineare $\mathbb{P}(\ker M)$ di dimensione $n - r$ è il *vertice* della quadrica. Per $n \ge 2$ una quadrica di rango $r \le n$ è un cono: è l'unione delle rette che collegano i suoi punti a un punto $v$ del vertice. Infatti $Q(sa + tv) = s^2Q(a)$ quando $Mv = 0$. La @fig:pvar-ranks mostra i quattro casi in $\mathbb{P}^3$.

::: figure fig:pvar-ranks {fig=g7-pvar-ranks width=0.98}
Le quadriche in $\mathbb{P}^3$ per rango, in un pezzo affine. (a) Rango $4$, la superficie $x^2 + y^2 - z^2 = 1$ con due famiglie di rette. (b) Rango $3$, un cono con un vertice. (c) Rango $2$, due piani. (d) Rango $1$, un piano contato due volte. Le figure mostrano solo punti reali.
:::

Su $\mathbb{R}$ ci sono più classi: $x_0^2 + x_1^2 - x_2^2$ e $x_0^2 + x_1^2 + x_2^2$ hanno lo stesso rango, ma solo la prima ha uno zero reale. Per le coniche su $k$ ci sono tre classi: una conica di rango $3$, una coppia di rette e una retta doppia.

::: example ex:pvar-rank-example (Trovare il rango)
Sia $Q = x^2 + 2xy + 4yz - 4z^2$. Completa il quadrato: $Q = (x + y)^2 - y^2 + 4yz - 4z^2 = (x + y)^2 - (y - 2z)^2$. Quindi il rango è $2$ e $Q = (x + 2y - 2z)(x + 2z)$. La conica è una coppia di rette, che si incontrano nel vertice $[-2 : 2 : 1]$.
:::

## La conica di rango 3

Per il @thm:pvar-quadrics tutte le coniche di rango $3$ sono proiettivamente equivalenti quando $\operatorname{char} k \ne 2$. Questo risponde alla domanda della Sezione 1. Le chiusure di un'ellisse, di una parabola e di un'iperbole su $\mathbb{C}$ sono un'unica curva, vista in tre pezzi. Una buona equazione per essa è $xz = y^2$, perché dà un elenco completo dei suoi punti.

::: proposition prop:pvar-conic-line (La conica come retta) {lean="none: the bijection from P^1 to the conic xz = y^2 is a computation with representatives in Projectivization that Mathlib does not give as a short proof"}
L'applicazione $[s : t] \mapsto [s^2 : st : t^2]$ è una biiezione da $\mathbb{P}^1$ alla conica $V(xz - y^2)$ in $\mathbb{P}^2$. Questo vale su ogni campo.
:::

::: proof
L'applicazione è ben definita: moltiplicando $s$ e $t$ per $\lambda$, le tre coordinate vengono moltiplicate per $\lambda^2$, e non sono tutte nulle. L'immagine appartiene alla conica. Sia $[a : b : c]$ un punto tale che $ac = b^2$. Se $a \ne 0$, possiamo supporre $a = 1$, quindi $c = b^2$ e il punto è l'immagine di $[1 : b]$. Non è l'immagine di nessun altro punto, poiché $s \ne 0$ e $t/s = b$ sono determinati. Se $a = 0$, allora $b = 0$ e il punto è $[0 : 0 : 1]$, immagine soltanto di $[0 : 1]$.
:::

Con $s = 1$ si ottiene l'applicazione $t \mapsto [1 : t : t^2]$ da $\mathbb{A}^1$ alla conica. Manca un punto della conica, l'immagine di $t = \infty$. Il Capitolo 3 dimostra che la conica e $\mathbb{P}^1$ sono varietà isomorfe.

::: pitfall pit:pvar-char-two (Caratteristica 2)
In caratteristica $2$ una forma di grado $2$ in generale non è definita da una matrice simmetrica, poiché non si può prendere la metà di un coefficiente. Una forma diagonale $\sum_i d_ix_i^2$ in questo caso è il quadrato della forma lineare $\sum_i c_ix_i$ con $c_i^2 = d_i$. Quindi $x^2 + yz$, che non è un quadrato, non ha forma diagonale. L'@exr:pvar-char-two mostra una proprietà di questa conica che nessuna conica di rango $3$ ha in un'altra caratteristica.
:::

::: check chk:pvar-quadrics
1. Qual è il rango di $x_0x_1 + x_2x_3$ e qual è quello di $x_0x_1$?
2. Quali matrici definiscono l'applicazione identità di $\mathbb{P}^n$?
3. Una quadrica in $\mathbb{P}^3$ di rango $3$: qual è il suo vertice?
:::
