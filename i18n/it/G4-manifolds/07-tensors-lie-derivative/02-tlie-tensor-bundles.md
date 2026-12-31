---
title: Fibrati tensoriali
source: content/G4-manifolds/07-tensors-lie-derivative/02-tlie-tensor-bundles.md
source_hash: "ca7127b1"
translator: agent
reviewed_by: ""
---

Un covettore prende un vettore tangente e restituisce un numero, linearmente. Un prodotto scalare prende due vettori ed è lineare in ognuno. Questa sezione raccoglie in fibrati vettoriali su $M$ le funzioni di $k$ vettori, lineari in ogni vettore, e definisce i campi tensoriali come sezioni di questi fibrati.

## Tensori covarianti su uno spazio vettoriale

Sia $V$ uno spazio vettoriale reale di dimensione $n$. Un **tensore covariante** di ordine $k$ su $V$, o un $k$-tensore covariante, è una funzione [[multilinear-map|multilineare]] $A \colon V^k \to \mathbb{R}$ (@def:wedge-multilinear). I $k$-tensori covarianti su $V$ formano uno spazio vettoriale $T^k(V^*)$. Un $1$-tensore è un covettore, quindi $T^1(V^*) = V^*$, e un $2$-tensore è una [[bilinear-form|forma bilineare]] (@def:form-bilinear). Poni $T^0(V^*) = \mathbb{R}$.

Il prodotto tensoriale di $A \in T^k(V^*)$ e $B \in T^l(V^*)$ è il $(k + l)$-tensore
$$ (A \otimes B)(v_1, \dots, v_{k + l}) = A(v_1, \dots, v_k) \, B(v_{k + 1}, \dots, v_{k + l}) . $$
È bilineare in $(A, B)$ e associativo. Sia $e_1, \dots, e_n$ una base di $V$ con la base duale $\varepsilon^1, \dots, \varepsilon^n$. Un $k$-tensore $A$ è determinato dalle sue componenti $A_{i_1 \dots i_k} = A(e_{i_1}, \dots, e_{i_k})$, poiché $A$ è multilineare, e
$$ A = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, \varepsilon^{i_1} \otimes \dots \otimes \varepsilon^{i_k} . $$ {#eq:tlie-tensor-basis}
Tutti e due i membri assumono lo stesso valore su ogni elenco $(e_{j_1}, \dots, e_{j_k})$ di vettori della base, poiché $\varepsilon^i(e_j) = \delta^i_j$. Quindi gli $n^k$ tensori $\varepsilon^{i_1} \otimes \dots \otimes \varepsilon^{i_k}$ generano $T^k(V^*)$. I loro valori sulle liste di vettori della base mostrano che sono indipendenti, quindi formano una base, e $\dim T^k(V^*) = n^k$. Per il @thm:tp-basis, $T^k(V^*)$ è il [[tensor-product|prodotto tensoriale]] $V^* \otimes \dots \otimes V^*$ con $k$ fattori.

Un $k$-tensore è simmetrico quando non cambia se si scambiano due dei suoi argomenti. Per $k = 2$, la matrice di $A$ nella base (@def:form-matrix) è la matrice $(A_{ij})$, e $A$ è simmetrico esattamente quando questa matrice è simmetrica. Il prodotto simmetrico di due covettori è il tensore simmetrico
$$ \alpha \beta = \tfrac{1}{2} (\alpha \otimes \beta + \beta \otimes \alpha) , \qquad \alpha^2 = \alpha\alpha = \alpha \otimes \alpha . $$ {#eq:tlie-symmetric-product}
Un $2$-tensore simmetrico è $A = \sum_{i, j} A_{ij} \, \varepsilon^i \varepsilon^j$, e i prodotti $\varepsilon^i \varepsilon^j$ con $i \le j$ formano una base dei $2$-tensori simmetrici, che hanno dimensione $n(n + 1)/2$. In questa notazione il prodotto scalare di $\mathbb{R}^2$ è $dx^2 + dy^2$, e la prima forma fondamentale $E \, du^2 + 2F \, du \, dv + G \, dv^2$ di G3 è un $2$-tensore simmetrico in ogni punto.

Quando la base cambia in $\tilde{e}_j = \sum_i P^i_j e_i$, le componenti cambiano in
$$ \tilde{A}_{j_1 \dots j_k} = A(\tilde{e}_{j_1}, \dots, \tilde{e}_{j_k}) = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, P^{i_1}_{j_1} \cdots P^{i_k}_{j_k} , $$ {#eq:tlie-tensor-change}
per multilinearietà. Per $k = 2$ questo è $\tilde{A} = P^{\mathsf T} A P$, la regola per la matrice di una forma bilineare.

## I fibrati tensoriali

Sia $M$ una varietà liscia di dimensione $n$. Applica la costruzione a ogni spazio tangente. Il **fibrato tensoriale** dei $k$-tensori covarianti su $M$ è
$$ T^k T^*M = \bigsqcup_{p \in M} T^k(T_p^*M) , $$
con la proiezione che manda un tensore su $T_pM$ in $p$. Una carta $(U, (x^i))$ dà la base $\partial/\partial x^i|_p$ di $T_pM$, e quindi le componenti di ogni tensore in $p$. La sua carta naturale manda un tensore $A$ in $p$ in $(x^1(p), \dots, x^n(p))$ e le $n^k$ componenti $A_{i_1 \dots i_k}$. La proposizione seguente è l'@eq:tlie-tensor-change per le basi di due carte.

::: proposition prop:tlie-change-of-components (Cambio di componenti) {lean="none: this library has not stated it yet"}
Siano $(U, (x^i))$ e $(\tilde{U}, (\tilde{x}^j))$ carte di $M$, e sia $A$ un $k$-tensore covariante in $p \in U \cap \tilde{U}$. Le sue componenti nelle due carte sono legate da
$$ \tilde{A}_{j_1 \dots j_k} = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, \frac{\partial x^{i_1}}{\partial \tilde{x}^{j_1}}(p) \cdots \frac{\partial x^{i_k}}{\partial \tilde{x}^{j_k}}(p) . $$ {#eq:tlie-change-of-components}
Per $k = 2$ questo si scrive $\tilde{A} = J^{\mathsf T} A J$, dove $J$ è la matrice con elementi $J^i_j = \partial x^i/\partial \tilde{x}^j(p)$.
:::

::: proof
Per la @prop:tgt-change-of-coordinates con i ruoli delle carte scambiati, $\partial/\partial \tilde{x}^j|_p = \sum_i (\partial x^i/\partial \tilde{x}^j)(p) \, \partial/\partial x^i|_p$. Quindi la matrice $P$ dell'@eq:tlie-tensor-change ha elementi $P^i_j = \partial x^i/\partial \tilde{x}^j(p)$, cioè è $J$.
:::

Per $k = 1$ questa è la regola @eq:tgt-covector-change per i covettori, letta dall'altro lato. Gli elementi di $J$ sono funzioni lisce di $p$, e $J$ è invertibile, con inversa $(\partial \tilde{x}^j/\partial x^i)$. Quindi il cambio di componenti è una famiglia liscia di applicazioni lineari invertibili di $\mathbb{R}^{n^k}$: è la potenza tensoriale $(J^{\mathsf T}) \otimes \dots \otimes (J^{\mathsf T})$ della funzione di transizione di $T^*M$. Queste applicazioni soddisfano la condizione di cociclo, quindi per il @thm:vbd-cocycle e la @sec:vbd-constructions, $T^kT^*M$ è un fibrato vettoriale di rango $n^k$, la potenza tensoriale $T^*M \otimes \dots \otimes T^*M$. I tensori simmetrici formano un sottofibrato, poiché il cambio di componenti conserva la simmetria. Il suo rango è $\binom{n + k - 1}{k}$, che vale $n(n + 1)/2$ per $k = 2$.

::: definition def:tlie-tensor-field (Campo tensoriale)
Un **campo tensoriale** covariante di ordine $k$ su $M$ è una sezione $A$ di $T^kT^*M$: assegna a ogni punto $p$ un $k$-tensore $A_p$ su $T_pM$. È liscio quando è un'applicazione liscia $M \to T^kT^*M$, e simmetrico quando ogni $A_p$ è simmetrico.
:::

::: lean def:tlie-tensor-field
:::

In una carta un campo tensoriale è
$$ A = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, dx^{i_1} \otimes \dots \otimes dx^{i_k} , \qquad A_{i_1 \dots i_k} = A\Big( \frac{\partial}{\partial x^{i_1}}, \dots, \frac{\partial}{\partial x^{i_k}} \Big) , $$ {#eq:tlie-tensor-components}
e $A$ è liscio esattamente quando le funzioni componenti sono lisce in ogni carta di un atlante. Un campo tensoriale di ordine $1$ è un campo di covettori, e un campo tensoriale di ordine $0$ è una funzione.

Un campo tensoriale e $k$ campi vettoriali danno una funzione $A(X_1, \dots, X_k)$, con valore $A_p(X_{1,p}, \dots, X_{k,p})$ in $p$. Se $A$ e gli $X_i$ sono lisci, questa funzione è liscia, poiché in una carta è $\sum A_{i_1 \dots i_k} X_1^{i_1} \cdots X_k^{i_k}$. Viceversa, se $A(X_1, \dots, X_k)$ è liscia per tutti i campi lisci $X_i$, allora $A$ è liscio. Per vederlo vicino a un punto $p$ di una carta, sia $\psi$ una funzione a gobba che vale $1$ vicino a $p$ e ha supporto nella carta (@prop:pou-cutoff). I campi $\psi \, \partial/\partial x^i$ si prolungano con $0$ a campi lisci su $M$, e vicino a $p$ la funzione $A(\psi \, \partial/\partial x^{i_1}, \dots)$ è la componente $A_{i_1 \dots i_k}$.

La funzione $A(X_1, \dots, X_k)$ è lineare su $C^\infty(M)$ in ogni campo: $A(\dots, fX_i, \dots) = f A(\dots, X_i, \dots)$, poiché il valore in $p$ dipende solo dai vettori in $p$. La parentesi di Lie non supera questo test, poiché $[X, fY] = f[X, Y] + (Xf) Y$ per la regola di derivazione. Quindi l'applicazione $(X, Y) \mapsto \omega([X, Y])$ non è un campo tensoriale, a meno che $\omega = 0$.

## Pullback di campi tensoriali

Sia $F \colon M \to N$ un'applicazione liscia, e sia $A$ un campo tensoriale covariante di ordine $k$ su $N$. Il suo pullback è il campo tensoriale su $M$ con
$$ (F^*A)_p(v_1, \dots, v_k) = A_{F(p)}\big( dF_p(v_1), \dots, dF_p(v_k) \big) . $$ {#eq:tlie-pullback-tensor}
Per $k = 1$ questa è l'@eq:tlie-pullback-covector. La definizione dà $F^*(A \otimes B) = F^*A \otimes F^*B$ e $F^*(hA) = (h \circ F) \, F^*A$. Con l'@eq:tlie-pullback-rules, il pullback in coordinate è una sostituzione: sostituisci $y^j$ con $F^j(\mathbf{x})$ e ogni $dy^j$ con $\sum_i (\partial F^j/\partial x^i) \, dx^i$, e moltiplica. Quindi $F^*A$ è liscio quando $A$ lo è. Per $k = 2$, la matrice di $F^*A$ è $DF^{\mathsf T} \, (A \circ F) \, DF$, che è la @prop:tlie-change-of-components quando $F$ è un cambio di carta.

::: example ex:tlie-polar-metric (Il piano in coordinate polari)
Sia $g = dx^2 + dy^2$ su $\mathbb{R}^2$, e sia $P(r, t) = (r\cos t, r\sin t)$ come nell'@ex:tlie-polar-pullback. Con $dx = \cos t \, dr - r\sin t \, dt$ e $dy = \sin t \, dr + r\cos t \, dt$, i termini con $dr \, dt$ si cancellano, e
$$ P^*g = (\cos t \, dr - r\sin t \, dt)^2 + (\sin t \, dr + r\cos t \, dt)^2 = dr^2 + r^2 \, dt^2 . $$ {#eq:tlie-polar-metric}
La matrice è $\operatorname{diag}(1, r^2)$, che è $J^{\mathsf T} J$ per la matrice $J = DP$ con colonne $(\cos t, \sin t)$ e $(-r\sin t, r\cos t)$.
:::

::: check chk:tlie-tensor-bundles
1. Qual è la dimensione di $T^3(V^*)$ quando $\dim V = 2$? Qual è la dimensione dello spazio dei $2$-tensori simmetrici su $\mathbb{R}^3$?
2. $dx \otimes dy$ è simmetrico? Scrivilo come somma di un tensore simmetrico e di un tensore che cambia segno quando si scambiano i suoi argomenti.
3. Sia $c(s) = (\cos s, \sin s)$ da $\mathbb{R}$ a $\mathbb{R}^2$. Calcola $c^*(dx^2 + dy^2)$ e $c^*(x \, dx + y \, dy)$.
:::
