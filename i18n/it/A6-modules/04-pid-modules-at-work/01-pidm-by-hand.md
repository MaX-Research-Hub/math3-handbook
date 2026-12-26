---
title: La forma normale di Smith a mano
source: content/A6-modules/04-pid-modules-at-work/01-pidm-by-hand.md
source_hash: "cfff9aec"
translator: agent
reviewed_by: ""
---

## Gli strumenti

Sia $R$ un dominio a ideali principali. Per il @thm:snf-smith ogni matrice $A$ di tipo $n \times k$ a coefficienti in $R$ è equivalente a una matrice $D = PAQ$ in forma normale di Smith, con $P$ e $Q$ invertibili. A mano o con un programma, l'@alg:snf-smith calcola $D$, $P$ e $Q$ quando $R$ è $\mathbb{Z}$ o $F[x]$. Gli elementi diagonali $d_1 \mid d_2 \mid \dots$ di $D$ danno il modulo che $A$ presenta:
$$ R^n / AR^k \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} , $$ {#eq:pidm-presented}
dove $r$ è il rango di $D$. Un addendo $R/(d_i)$ con $d_i$ invertibile è $0$.

Questa sezione esegue l'algoritmo a mano su cinque matrici. Usiamo le operazioni elementari di A4, che producono una matrice equivalente alla prima nel senso della @def:snf-equivalent. Scambiano due righe o due colonne, aggiungono un multiplo di una riga (o di una colonna) a un'altra, o moltiplicano una riga o una colonna per un elemento invertibile. Scriviamo $R_i$ per la riga $i$ e $C_j$ per la colonna $j$, così che $R_2 - 4R_1$ significhi «sottrai $4$ volte la riga $1$ dalla riga $2$». Il prodotto delle operazioni sulle righe, applicato a $I_n$ nello stesso ordine, è $P$, e il prodotto delle operazioni sulle colonne, applicato a $I_k$, è $Q$.

Per verificare un risultato usiamo la @prop:snf-minors. Sia $\Delta_j(A)$ un massimo comune divisore dei minori $j \times j$ di $A$. Allora $d_1 d_2 \cdots d_j \sim \Delta_j(A)$, quindi $d_1 \sim \Delta_1$ e $d_j \sim \Delta_j / \Delta_{j-1}$ quando $\Delta_{j-1} \neq 0$. La @fig:pidm-opening mostra la prima esecuzione, sulla matrice dell'@ex:pidm-diag-246.


## Tre matrici a coefficienti interi

::: example ex:pidm-diag-246 (Una matrice diagonale non in forma di Smith)
La matrice $A = \operatorname{diag}(2, 4, 6)$ è diagonale, ma $4 \nmid 6$. Le sue operazioni sono $C_2 + C_3$, poi $R_3 - R_2$, uno scambio tra $R_2$ e $R_3$, poi $R_3 - 2R_2$, $C_3 - 3C_2$, e il cambio di segno $-R_3$:
$$ \begin{pmatrix} 2 & 0 & 0 \\ 0 & 4 & 0 \\ 0 & 6 & 6 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 6 \\ 0 & 4 & 0 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 6 \\ 0 & 0 & -12 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 12 \end{pmatrix} . $$
Le operazioni sulle righe e sulle colonne danno
$$ P = \begin{pmatrix} 1 & 0 & 0 \\ 0 & -1 & 1 \\ 0 & -3 & 2 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & -3 \\ 0 & 1 & -2 \end{pmatrix}, \qquad PAQ = \operatorname{diag}(2, 2, 12) . $$
I minori concordano: $\Delta_1 = 2$, i minori $2 \times 2$ sono $8$, $12$ e $24$ con massimo comune divisore $4 = 2 \cdot 2$, e $\Delta_3 = 48 = 2 \cdot 2 \cdot 12$. Quindi $\mathbb{Z}/2 \oplus \mathbb{Z}/4 \oplus \mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/12$.
:::

L'operazione $C_2 + C_3$ porta $4$ e $6$ nella stessa colonna, così che l'algoritmo di Euclide possa agire su di essi.

::: example ex:pidm-unimodular-block (Una matrice con un elemento invertibile)
Sia $A = \begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{pmatrix}$. L'elemento $1$ nell'angolo azzera la sua riga e la sua colonna: $R_2 - 4R_1$, $R_3 - 7R_1$, $C_2 - 2C_1$, $C_3 - 3C_1$. Ciò che resta è il blocco $\begin{pmatrix} -3 & -6 \\ -6 & -11 \end{pmatrix}$, e $R_3 - 2R_2$ trasforma la sua seconda riga in $(0, 1)$. Scambiamo $R_2$ e $R_3$, scambiamo $C_2$ e $C_3$, azzeriamo con $R_3 + 6R_2$, e cambiamo il segno di $R_3$:
$$ \begin{pmatrix} 1 & 0 & 0 \\ 0 & -3 & -6 \\ 0 & 0 & 1 \end{pmatrix} \to \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & -6 & -3 \end{pmatrix} \to \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 3 \end{pmatrix} , $$
$$ P = \begin{pmatrix} 1 & 0 & 0 \\ 1 & -2 & 1 \\ -2 & 11 & -6 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & -3 & -2 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix} . $$
Qui $\det A = -3$, e $\Delta_2 = 1$, poiché i minori $1 \cdot 5 - 2 \cdot 4 = -3$ e $5 \cdot 10 - 6 \cdot 8 = 2$ sono coprimi. Quindi $\mathbb{Z}^3 / A\mathbb{Z}^3 \cong \mathbb{Z}/3$, un gruppo ciclico.
:::

::: example ex:pidm-circulant (Una matrice circolante)
Sia $A = \begin{pmatrix} 4 & 6 & 2 \\ 2 & 4 & 6 \\ 6 & 2 & 4 \end{pmatrix}$, le cui righe sono le traslazioni cicliche di una riga. L'elemento più piccolo è $2$. Scambiamo $C_1$ e $C_3$ per portare un $2$ nell'angolo, azzeriamo con $R_2 - 3R_1$, $R_3 - 2R_1$, $C_2 - 3C_1$, $C_3 - 2C_1$, e lavoriamo sul blocco restante:
$$ \begin{pmatrix} 2 & 0 & 0 \\ 0 & -14 & -10 \\ 0 & -10 & -2 \end{pmatrix} \xrightarrow{\text{scambio }  R_2, R_3;\ C_2, C_3} \begin{pmatrix} 2 & 0 & 0 \\ 0 & -2 & -10 \\ 0 & -10 & -14 \end{pmatrix} \xrightarrow{R_3 - 5R_2,\ C_3 - 5C_2,\ -R_2} \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 36 \end{pmatrix} , $$
$$ P = \begin{pmatrix} 1 & 0 & 0 \\ 2 & 0 & -1 \\ 7 & 1 & -5 \end{pmatrix}, \qquad Q = \begin{pmatrix} 0 & 1 & -5 \\ 0 & 0 & 1 \\ 1 & -2 & 7 \end{pmatrix} . $$
Ogni elemento è pari, quindi $\Delta_1 = 2$. I minori $2 \times 2$ assumono i valori $\pm 4$, $\pm 20$ e $\pm 28$, con massimo comune divisore $4$, e $\det A = 144$. Quindi $d_1 = 2$, $d_2 = 4/2 = 2$, $d_3 = 144/4 = 36$, e $\mathbb{Z}^3 / A\mathbb{Z}^3 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/36$.
:::

L'ordine delle mosse non è fissato, quindi $P$ e $Q$ non sono univoche. Un'altra esecuzione sulla matrice circolante dà altre matrici, ma lo stesso $D$, per la @prop:snf-minors.

## Due matrici a coefficienti polinomiali

Su $F[x]$ la grandezza di un elemento è il suo grado, e gli elementi invertibili sono le costanti non nulle.

::: example ex:pidm-poly-crt (Due fattori coprimi)
Sia $A = \begin{pmatrix} x & 0 \\ 0 & x - 1 \end{pmatrix}$ su $\mathbb{Q}[x]$. L'operazione $C_1 + C_2$ seguita da $R_1 - R_2$ fa comparire un elemento invertibile, poiché $x - (x - 1) = 1$:
$$ \begin{pmatrix} x & 0 \\ x - 1 & x - 1 \end{pmatrix} \to \begin{pmatrix} 1 & 1 - x \\ x - 1 & x - 1 \end{pmatrix} \to \begin{pmatrix} 1 & 1 - x \\ 0 & x(x - 1) \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ 0 & x(x - 1) \end{pmatrix} , $$
con le operazioni $R_2 - (x - 1)R_1$ e $C_2 + (x - 1)C_1$ alla fine. Quindi $\mathbb{Q}[x]/(x) \oplus \mathbb{Q}[x]/(x - 1) \cong \mathbb{Q}[x]/(x(x - 1))$. Questo è il teorema cinese dei resti per i polinomi coprimi $x$ e $x - 1$, ottenuto per operazioni elementari.
:::

::: example ex:pidm-poly-two (Un fattore comune)
Sia $A = \begin{pmatrix} x^2 & x \\ x & x^2 \end{pmatrix}$ su $\mathbb{Q}[x]$. L'elemento di grado minimo è $x$. Scambiamo $C_1$ e $C_2$, poi azzeriamo con $R_2 - xR_1$ e $C_2 - xC_1$, e cambiamo il segno di $R_2$:
$$ \begin{pmatrix} x & x^2 \\ x^2 & x \end{pmatrix} \to \begin{pmatrix} x & x^2 \\ 0 & x - x^3 \end{pmatrix} \to \begin{pmatrix} x & 0 \\ 0 & x^3 - x \end{pmatrix} . $$
Verifichiamo: $\Delta_1 = x$ e $\Delta_2 = \det A = x^4 - x^2$, quindi $d_2 = x^3 - x = x(x - 1)(x + 1)$.
:::

::: check chk:pidm-by-hand
1. Calcola la forma normale di Smith di $\operatorname{diag}(4, 6)$ e le matrici $P$ e $Q$.
2. Usa i minori per trovare la forma normale di Smith di $\begin{pmatrix} 2 & 4 & 4 \\ 2 & 6 & 8 \end{pmatrix}$.
3. Calcola la forma normale di Smith di $\begin{pmatrix} x - 1 & 0 \\ 0 & (x - 1)^2 \end{pmatrix}$ su $\mathbb{Q}[x]$. È già in forma di Smith?
:::
