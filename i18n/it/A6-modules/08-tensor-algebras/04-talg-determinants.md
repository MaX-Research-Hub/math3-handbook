---
title: Determinanti su un anello commutativo
source: content/A6-modules/08-tensor-algebras/04-talg-determinants.md
source_hash: "a76eb8c8"
translator: agent
reviewed_by: ""
---

## Il determinante dalla potenza superiore

Sia $A$ una matrice $n \times n$ su $R$. L'applicazione $(x_1, \dots, x_k) \mapsto Ax_1 \wedge \dots \wedge Ax_k$ è alternante, quindi induce un'applicazione lineare $\Lambda^k(A)$ su $\Lambda^k(R^n)$, e $\Lambda^k(AB) = \Lambda^k(A)\Lambda^k(B)$. Il modulo $\Lambda^n(R^n)$ è libero con base $e_{1 \dots n} = e_1 \wedge \dots \wedge e_n$.

::: proposition prop:talg-det-top (Il determinante sulla potenza superiore) {lean="none: this library has not stated the formula for the wedge product yet"}
Per ogni matrice $A$ di tipo $n \times n$ su $R$,
$$ Ae_1 \wedge Ae_2 \wedge \dots \wedge Ae_n = (\det A)\, e_1 \wedge e_2 \wedge \dots \wedge e_n . $$ {#eq:talg-det-top}
Quindi $\det(AB) = \det A \det B$ per tutte le matrici $A$ e $B$ di tipo $n \times n$ su $R$.
:::

::: proof
Sviluppiamo con $Ae_j = \sum_i a_{ij} e_i$. I termini con un $e_i$ ripetuto sono $0$, e $e_{\sigma(1)} \wedge \dots \wedge e_{\sigma(n)} = \operatorname{sgn}(\sigma)\, e_{1 \dots n}$. Quindi il coefficiente è $\sum_\sigma \operatorname{sgn}(\sigma) a_{\sigma(1)1} \cdots a_{\sigma(n)n}$, che è l'@eq:det-formula con $\sigma^{-1}$ al posto di $\sigma$. Allora $\Lambda^n(AB) = \Lambda^n(A)\Lambda^n(B)$ dà la regola del prodotto.
:::

Questo è il @thm:wedge-det-top su un anello e, a differenza del @thm:det-product non usa alcuna divisione.

## L'aggiunta

L'aggiunta della @def:adjugate ha senso su $R$.

::: proposition prop:talg-adjugate (L'aggiunta su un anello)
Per ogni matrice $A$ di tipo $n \times n$ su un anello commutativo $R$,
$$ A \operatorname{adj}(A) = \operatorname{adj}(A) A = (\det A)\, I . $$ {#eq:talg-adjugate}
:::

::: proof
Sia $X = (x_{ij})$ la matrice delle variabili su $P = \mathbb{Z}[x_{11}, \dots, x_{nn}]$. Ogni elemento $g$ di $X \operatorname{adj}(X) - (\det X) I$ è un polinomio che si annulla in ogni punto a coordinate intere, per la @prop:adjugate su $\mathbb{Q}$. Quindi $g = 0$, per il @thm:pring-roots e per induzione sul numero di variabili. Applichiamo ora l'omomorfismo $P \to R$ con $x_{ij} \mapsto a_{ij}$ (@prop:pring-universal, applicato una volta per ogni variabile). L'altro prodotto è analogo.
:::

::: lean prop:talg-adjugate
:::

::: proposition prop:talg-det-unit (Matrici invertibili)
Una matrice $A$ di tipo $n \times n$ su $R$ è invertibile esattamente quando $\det A$ è un elemento invertibile di $R$. Allora $A^{-1} = (\det A)^{-1} \operatorname{adj}(A)$.
:::

::: proof
Se $AB = I$, allora $\det A \det B = \det I = 1$ per la @prop:talg-det-top, quindi $\det A$ è un elemento invertibile. Se $\det A$ è un elemento invertibile $u$, allora $u^{-1} \operatorname{adj}(A)$ è un'inversa bilatera di $A$ per l'@eq:talg-adjugate.
:::

::: lean prop:talg-det-unit
:::

::: example ex:talg-adjugate-zt (Una matrice su $\mathbb{Z}[t]$)
Sia
$$ A = \begin{bmatrix} t & 1 & 0 \\ 0 & t & 1 \\ 1 & 0 & t \end{bmatrix} , \qquad \operatorname{adj}(A) = \begin{bmatrix} t^2 & -t & 1 \\ 1 & t^2 & -t \\ -t & 1 & t^2 \end{bmatrix} . $$
La prima riga dà $\det A = t \cdot t^2 - 1 \cdot (0 - 1) = t^3 + 1$, e la @fig:talg-adjugate verifica l'@eq:talg-adjugate. Gli elementi invertibili di $\mathbb{Z}[t]$ sono $\pm 1$, quindi $A$ non è invertibile. Per $t = 0$ è una matrice di permutazione con inversa $\operatorname{adj}(A)$; per $t = 1$ il determinante è $2$, quindi è invertibile su $\mathbb{Q}$ ma non su $\mathbb{Z}$.
:::

::: figure fig:talg-adjugate {fig=a6-talg-adjugate width=0.95}
Il prodotto $A \operatorname{adj}(A)$ per l'@ex:talg-adjugate-zt. Fuori dalla diagonale i termini si cancellano, come indicato per l'elemento $(1, 2)$.
:::

## Cayley-Hamilton su un anello

Il polinomio caratteristico $\chi_A(x) = \det(xI - A)$ (@def:characteristic-polynomial) è monico di grado $n$. A4 ha dimostrato il @thm:canf-cayley-hamilton su un campo; l'aggiunta lo estende a ogni anello commutativo.

::: theorem thm:talg-cayley-hamilton (Cayley-Hamilton su un anello commutativo)
Sia $A$ una matrice $n \times n$ su $R$, con $\chi_A(x) = x^n + c_{n-1}x^{n-1} + \dots + c_0$. Allora
$$ \chi_A(A) = A^n + c_{n-1} A^{n-1} + \dots + c_1 A + c_0 I = 0 . $$
:::

::: proof
Applichiamo la @prop:talg-adjugate sull'anello $R[x]$ alla matrice $xI - A$:
$$ (xI - A)\, B(x) = \chi_A(x)\, I , \qquad B(x) = \operatorname{adj}(xI - A) . $$
Gli elementi di $B(x)$ hanno grado al più $n - 1$. Scriviamo $B(x) = \sum_{k=0}^{n-1} B_k x^k$, poniamo $B_{-1} = B_n = 0$ e $c_n = 1$. Confrontiamo i coefficienti di $x^k$:
$$ B_{k-1} - AB_k = c_k I \qquad (0 \leq k \leq n) . $$
Moltiplichiamo a sinistra per $A^k$ e sommiamo; la somma è telescopica:
$$ \chi_A(A) = \sum_{k=0}^{n} c_k A^k = \sum_{k=0}^{n} \left( A^k B_{k-1} - A^{k+1} B_k \right) = A^0 B_{-1} - A^{n+1} B_n = 0 . $$
:::

::: lean thm:talg-cayley-hamilton
:::

Per $A$ nell'@ex:talg-adjugate-zt, $\chi_A(x) = (x - t)^3 - 1$, quindi $(A - tI)^3 = I$: infatti $A - tI$ è la matrice di un $3$-ciclo.

## Applicazioni suriettive di moduli finitamente generati

::: proposition prop:talg-surjective-injective (Suriettiva implica iniettiva)
Sia $M$ un $R$-modulo finitamente generato e $f: M \to M$ un'applicazione $R$-lineare suriettiva. Allora $f$ è iniettiva, quindi è un isomorfismo.
:::

::: proof
Rendiamo $M$ un $R[x]$-modulo ponendo $x \cdot m = f(m)$. Siano $m_1, \dots, m_n$ generatori di $M$. Poiché $f$ è suriettiva, $m_i = \sum_j b_{ij} x \cdot m_j$ per opportuni $b_{ij} \in R$. Con $P = (b_{ij}x)$, la matrice $I - P$ annulla la colonna degli $m_j$. Moltiplichiamo per $\operatorname{adj}(I - P)$: $\det(I - P)\, m_j = 0$ per l'@eq:talg-adjugate. Ora $\det(I - P) = 1 + x q(x)$, quindi $m + q(f)(f(m)) = 0$ per ogni $m$. Se $f(m) = 0$, allora $m = 0$.
:::

::: lean prop:talg-surjective-injective
:::

La moltiplicazione per $p$ sul gruppo di Prüfer della @prop:injf-prufer è suriettiva con nucleo di $p$ elementi: quel gruppo non è finitamente generato. La moltiplicazione per $2$ su $\mathbb{Z}$ è iniettiva ma non suriettiva. Come corollario, $n$ elementi che generano $R^n$ formano una base.

::: check chk:talg-determinants
1. Su $\mathbb{Z}/6$, la matrice $\begin{bmatrix} 1 & 2 \\ 3 & 1 \end{bmatrix}$ è invertibile? E la matrice $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$?
2. Scrivi $\chi_A$ e verifica $\chi_A(A) = 0$ per $A = \begin{bmatrix} 0 & 1 \\ t & 0 \end{bmatrix}$ su $\mathbb{Z}[t]$.
3. Sia $f$ l'applicazione su $\bigoplus_{i \geq 1} \mathbb{Z}$ con $f(e_1) = 0$ e $f(e_{i+1}) = e_i$. Dimostra che $f$ è suriettiva ma non iniettiva. Quale condizione della @prop:talg-surjective-injective non è soddisfatta?
:::
