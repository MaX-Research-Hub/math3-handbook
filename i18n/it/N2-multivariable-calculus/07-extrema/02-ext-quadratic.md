---
title: Forme quadratiche
source: content/N2-multivariable-calculus/07-extrema/02-ext-quadratic.md
source_hash: "b0ec6623"
translator: agent
reviewed_by: ""
---

Vicino a un punto critico $\mathbf{a}$, la formula di Taylor del secondo ordine (@thm:taylor-second-order-rn) dà
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \, \mathbf{h} + o(\lVert \mathbf{h} \rVert^2) , $$ {#eq:ext-taylor-critical}
poiché il termine lineare $\nabla f(\mathbf{a}) \cdot \mathbf{h}$ è nullo. Quindi il segno di $f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a})$ per $\mathbf{h}$ piccolo dipende anzitutto dal segno della forma quadratica $\mathbf{h}^{\mathsf T} H \mathbf{h}$.

## I quattro tipi

Una matrice simmetrica $A$ di ordine $n$ definisce la forma quadratica $Q(\mathbf{h}) = \mathbf{h}^{\mathsf T} A \mathbf{h}$ (@def:quadratic-form). A1 chiama $A$ definita positiva quando $Q(\mathbf{h}) > 0$ per ogni $\mathbf{h} \ne \mathbf{0}$ (@def:positive-definite), e semidefinita positiva quando $Q(\mathbf{h}) \ge 0$ per ogni $\mathbf{h}$ (@def:positive-semidefinite). La matrice è definita negativa o semidefinita negativa quando $-A$ è definita positiva o semidefinita positiva. È indefinita quando $Q$ assume valori sia positivi sia negativi.

A1 fornisce diversi criteri (@thm:positive-definite-tests). Una matrice simmetrica è definita positiva esattamente quando tutti i suoi autovalori sono positivi, ed esattamente quando tutti i suoi minori principali $\det A_1, \dots, \det A_n$ sono positivi. Qui $A_k$ è il blocco $k \times k$ in alto a sinistra di $A$. Per il teorema spettrale (@thm:spectral-real), $A$ ammette una base ortonormale di autovettori $\mathbf{q}_1, \dots, \mathbf{q}_n$ con autovalori reali $\lambda_1, \dots, \lambda_n$. Se $\mathbf{h} = c_1 \mathbf{q}_1 + \dots + c_n \mathbf{q}_n$, allora
$$ \mathbf{h}^{\mathsf T} A \mathbf{h} = \lambda_1 c_1^2 + \dots + \lambda_n c_n^2 . $$ {#eq:ext-form-eigen}
Quindi i segni degli autovalori determinano il tipo di $A$. La matrice è definita positiva quando tutti i $\lambda_i$ sono $> 0$, definita negativa quando tutti i $\lambda_i$ sono $< 0$ e indefinita quando alcuni $\lambda_i > 0$ e alcuni $\lambda_j < 0$. È semidefinita ma non definita quando i $\lambda_i$ non nulli hanno tutti lo stesso segno e qualche $\lambda_i = 0$. Per una matrice definita negativa i minori principali si alternano di segno, a partire da $\det A_1 < 0$ (@pit:sym-minors-negative).

## Una stima uniforme

In una variabile, $f''(a) > 0$ è una condizione su un solo numero positivo. In $\mathbb{R}^n$ serve una stima che valga contemporaneamente in tutte le direzioni, e la compattezza ce lo fornisce.

::: lemma lem:ext-definite-bound (Una forma definita positiva è limitata dal basso)
Sia $A$ una matrice simmetrica definita positiva $n \times n$. Allora esiste un $m > 0$ tale che
$$ \mathbf{h}^{\mathsf T} A \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2 \qquad \text{per ogni } \mathbf{h} \in \mathbb{R}^n . $$
Il più grande di tali $m$ è il più piccolo autovalore di $A$.
:::

::: proof
La sfera unitaria $S = \{\mathbf{u} : \lVert \mathbf{u} \rVert = 1\}$ è chiusa e limitata, quindi è compatta per il @thm:heine-borel. La funzione $Q(\mathbf{u}) = \mathbf{u}^{\mathsf T} A \mathbf{u}$ è un polinomio nelle coordinate, quindi è continua. Per il @thm:extreme-value-rn essa assume un valore minimo $m = Q(\mathbf{u}_0)$ su $S$. Poiché $\mathbf{u}_0 \ne \mathbf{0}$, si ha $m > 0$. Per $\mathbf{h} \ne \mathbf{0}$ scriviamo $\mathbf{h} = \lVert \mathbf{h} \rVert \mathbf{u}$ con $\mathbf{u} \in S$. Allora $Q(\mathbf{h}) = \lVert \mathbf{h} \rVert^2 Q(\mathbf{u}) \ge m \lVert \mathbf{h} \rVert^2$, e per $\mathbf{h} = \mathbf{0}$ entrambi i membri valgono 0.

Per l'ultima affermazione usiamo l'@eq:ext-form-eigen. Poiché $\lVert \mathbf{h} \rVert^2 = c_1^2 + \dots + c_n^2$, la forma è almeno $\lambda_{\min} \lVert \mathbf{h} \rVert^2$, con uguaglianza in un autovettore relativo a $\lambda_{\min}$. Quindi nessun $m$ più grande funziona.
:::

::: lean lem:ext-definite-bound
:::

## Matrici due per due

In due variabili il tipo di una matrice simmetrica si ricava dal suo determinante e da un suo elemento. Scriviamo
$$ A = \begin{bmatrix} a & b \\ b & c \end{bmatrix}, \qquad Q(h, k) = ah^2 + 2bhk + ck^2, \qquad D = \det A = ac - b^2 . $$

::: proposition prop:ext-two-by-two-forms (Il tipo di una matrice simmetrica 2 per 2)
1. Se $D > 0$ e $a > 0$, allora $A$ è definita positiva.
2. Se $D > 0$ e $a < 0$, allora $A$ è definita negativa.
3. Se $D < 0$, allora $A$ è indefinita.
4. Se $D = 0$, allora $A$ è semidefinita e non definita.
:::

::: proof
Per $a \ne 0$ completiamo il quadrato:
$$ a \, Q(h, k) = a^2 h^2 + 2abhk + ack^2 = (ah + bk)^2 + D k^2 . $$ {#eq:ext-complete-square}
Sia $D > 0$. Allora $ac > b^2 \ge 0$, quindi $a \ne 0$. Per $(h, k) \ne (0, 0)$ il secondo membro dell'@eq:ext-complete-square è positivo: se $k \ne 0$, allora $Dk^2 > 0$, e se $k = 0$, allora $h \ne 0$ e $(ah)^2 > 0$. Quindi $Q(h, k)$ ha il segno di $a$. Questo dimostra i punti 1 e 2.

Sia $D < 0$. Se $a \ne 0$, allora $a Q(1, 0) = a^2 > 0$ e $a Q(-b, a) = 0 + D a^2 < 0$, quindi $Q$ assume entrambi i segni. Se $a = 0$, allora $D = -b^2 < 0$ dà $b \ne 0$, e $Q(h, 1) = 2bh + c$ assume entrambi i segni al variare di $h$ in $\mathbb{R}$.

Sia $D = 0$. Se $a \ne 0$, allora $aQ(h, k) = (ah + bk)^2 \ge 0$, quindi $Q$ ha il segno di $a$ oppure è nulla, e $Q(-b, a) = 0$. Se $a = 0$, allora $b = 0$, quindi $Q = ck^2$, che ha un solo segno e si annulla in $(1, 0)$.
:::

::: lean prop:ext-two-by-two-forms
:::

Gli autovalori danno lo stesso risultato. Per il @thm:trace-det-eigenvalues, i due autovalori di $A$ hanno prodotto $D$ e somma $a + c$, la traccia. Se $D > 0$, hanno lo stesso segno, che è il segno della traccia e anche di $a$. Se $D < 0$, hanno segni opposti.

::: example ex:ext-three-forms (Tre forme e le loro curve di livello)
La forma $x^2 + xy + y^2$ ha matrice con $a = c = 1$ e $b = \tfrac12$, quindi $D = \tfrac34 > 0$ e $a > 0$. È definita positiva, e le sue curve di livello sono ellissi. La forma $x^2 + 3xy + y^2$ ha $b = \tfrac32$ e $D = 1 - \tfrac94 = -\tfrac54 < 0$. È indefinita, e le sue curve di livello sono iperboli. La forma $(x + y)^2 = x^2 + 2xy + y^2$ ha $D = 1 - 1 = 0$. È semidefinita positiva, è nulla sulla retta $x + y = 0$, e le sue curve di livello sono coppie di rette parallele. La @fig:ext-contour-classification mostra i tre disegni.
:::

::: figure fig:ext-contour-classification {fig=n2-contour-classification width=0.95}
Curve di livello di tre forme quadratiche. (a) La forma definita positiva $x^2 + xy + y^2$: ellissi attorno all'origine. (b) La forma indefinita $x^2 + 3xy + y^2$: iperboli, con il livello 0 dato da due rette per l'origine. (c) La forma semidefinita $(x + y)^2$: rette parallele, con il livello 0 sulla retta $x + y = 0$.
:::

::: example ex:ext-three-by-three (Una matrice definita negativa 3 per 3)
Sia
$$ A = \begin{bmatrix} -2 & 1 & 0 \\ 1 & -2 & 1 \\ 0 & 1 & -2 \end{bmatrix} . $$
I suoi minori principali sono $\det A_1 = -2$, $\det A_2 = 4 - 1 = 3$ e $\det A = -2(4 - 1) - 1(-2 - 0) = -4$. I segni sono $-, +, -$, quindi $-A$ ha i minori $2, 3, 4$ ed è definita positiva. Dunque $A$ è definita negativa. La forma è
$$ \mathbf{h}^{\mathsf T} A \mathbf{h} = -2h_1^2 - 2h_2^2 - 2h_3^2 + 2h_1h_2 + 2h_2h_3 = -h_1^2 - (h_1 - h_2)^2 - (h_2 - h_3)^2 - h_3^2 , $$
e l'ultima espressione è negativa a meno che $\mathbf{h} = \mathbf{0}$.
:::

::: check chk:ext-quadratic
Determina il tipo di ciascuna matrice.

1. $\begin{bmatrix} 2 & 3 \\ 3 & 5 \end{bmatrix}$
2. $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$
3. $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$
:::
