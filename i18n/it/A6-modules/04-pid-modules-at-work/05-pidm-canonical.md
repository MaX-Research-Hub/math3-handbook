---
title: Forme razionale e di Jordan a mano
source: content/A6-modules/04-pid-modules-at-work/05-pidm-canonical.md
source_hash: "5a9b6a09"
translator: agent
reviewed_by: ""
---

## La ricetta

Sia $A$ una matrice $n \times n$ a coefficienti in un campo $F$. Per il @thm:canf-presentation la matrice $xI - A$ presenta l'$F[x]$-modulo $V_A$, in cui $x$ agisce come $A$. Quindi la forma normale di Smith di $xI - A$ su $F[x]$ ci dà tutto:

1. i suoi elementi diagonali monici di grado almeno $1$ sono i fattori invarianti $d_1 \mid \dots \mid d_s$, e $A$ è simile a $C(d_1) \oplus \dots \oplus C(d_s)$ (@thm:canf-rational);
2. le potenze di primi $(x - \lambda)^e$ nelle scomposizioni dei $d_i$ sono i divisori elementari, e quando sono tutti di questa forma, $A$ è simile alla somma dei blocchi di Jordan $J_e(\lambda)$ (@thm:canf-jordan);
3. due matrici sono simili esattamente quando le loro matrici $xI - A$ e $xI - B$ hanno la stessa forma normale di Smith (@thm:canf-similarity).

Il prodotto $d_1 \cdots d_s$ è il polinomio caratteristico $\chi_A$, e $d_s$ è il polinomio minimo. Come controllo sulla forma di Jordan, il numero di blocchi $J_e(\lambda)$ con $e \geq k$ è $\operatorname{rank}(A - \lambda I)^{k-1} - \operatorname{rank}(A - \lambda I)^k$ (@prop:canf-block-count). La @fig:pidm-jordan mostra il passaggio dalla diagonale ai blocchi.

::: figure fig:pidm-jordan {fig=a6-pidm-jordan width=0.95}
Dalla forma normale di Smith di $xI - C$ alla forma di Jordan di $C$. A sinistra: la diagonale $1, 1, x - 1, (x - 1)^2(x + 1)$. Al centro: i divisori elementari $x - 1$, $(x - 1)^2$ e $x + 1$, ordinati per autovalore. A destra: la forma di Jordan $J_1(1) \oplus J_2(1) \oplus J_1(-1)$, con un blocco per ogni divisore elementare.
:::

## Una matrice tre per tre

::: example ex:pidm-canonical-three (Un autovalore, due blocchi)
Sia
$$ B = \begin{pmatrix} 3 & 1 & -1 \\ 0 & 2 & 0 \\ 1 & 1 & 1 \end{pmatrix}, \qquad xI - B = \begin{pmatrix} x - 3 & -1 & 1 \\ 0 & x - 2 & 0 \\ -1 & -1 & x - 1 \end{pmatrix} . $$
L'elemento $-1$ in posizione $(1, 2)$ è un elemento invertibile. Scambiamo $C_1$ e $C_2$ per portarlo nell'angolo, poi eliminiamo la sua colonna con $R_2 + (x - 2)R_1$ e $R_3 - R_1$, e la sua riga con $C_2 + (x - 3)C_1$ e $C_3 + C_1$:
$$ \begin{pmatrix} -1 & x - 3 & 1 \\ x - 2 & 0 & 0 \\ -1 & -1 & x - 1 \end{pmatrix} \to \begin{pmatrix} -1 & 0 & 0 \\ 0 & (x - 2)(x - 3) & x - 2 \\ 0 & -(x - 2) & x - 2 \end{pmatrix} . $$
Il blocco che resta è $(x - 2)M$ con $M = \begin{pmatrix} x - 3 & 1 \\ -1 & 1 \end{pmatrix}$. La matrice $M$ ha l'elemento invertibile $1$, e $\det M = (x - 3) + 1 = x - 2$, quindi la sua forma normale di Smith è $\operatorname{diag}(1, x - 2)$, e le mosse su $M$ sono mosse su $(x - 2)M$. Con il cambio di segno di $R_1$, la forma normale di Smith di $xI - B$ è
$$ \operatorname{diag}\bigl(1, \ x - 2, \ (x - 2)^2\bigr) . $$
Quindi $B$ ha fattori invarianti $x - 2$ e $(x - 2)^2$, con $\chi_B = (x - 2)^3$ e $m_B = (x - 2)^2$. La sua forma razionale è $C(x - 2) \oplus C(x^2 - 4x + 4)$ e la sua forma di Jordan è $J_1(2) \oplus J_2(2)$. Verifica: $B - 2I = \begin{pmatrix} 1 & 1 & -1 \\ 0 & 0 & 0 \\ 1 & 1 & -1 \end{pmatrix}$ ha rango $1$, quindi ci sono $3 - 1 = 2$ blocchi, e $(B - 2I)^2 = 0$.
:::

## Due matrici quattro per quattro

::: example ex:pidm-canonical-four (Stesso polinomio caratteristico, non simili)
Sia
$$ C = \begin{pmatrix} 0 & 1 & 0 & 0 \\ -1 & 2 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 3 & -1 & 2 & -1 \end{pmatrix}, \qquad D = \begin{pmatrix} 0 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 1 & -1 & 2 & 0 \\ 3 & -1 & 2 & -1 \end{pmatrix} . $$
Entrambe hanno $\chi = (x - 1)^3(x + 1)$. L'ultima colonna di ciascuna è $-e_4$, quindi $\chi$ è $x + 1$ volte il polinomio caratteristico del blocco $3 \times 3$ in alto a sinistra, ed entrambi i blocchi hanno polinomio caratteristico $(x - 1)^3$.

Per $C$, scambiamo $C_1$ e $C_2$ in $xI - C$ per portare l'elemento $-1$ nell'angolo, ed eliminiamo con $R_2 + (x - 2)R_1$, $R_4 + R_1$ e $C_2 + xC_1$. La riga $2$ diventa $(0, (x - 1)^2, 0, 0)$, poiché $1 + x(x - 2) = (x - 1)^2$. Il blocco $3 \times 3$ che resta è
$$ \begin{pmatrix} (x - 1)^2 & 0 & 0 \\ 0 & x - 1 & 0 \\ x - 3 & -2 & x + 1 \end{pmatrix} . $$
La suo elemento $-2$ è un elemento invertibile di $\mathbb{Q}[x]$. Eliminare la sua colonna e la sua riga con i moltiplicatori $\tfrac{x - 1}{2}$, $\tfrac{x - 3}{2}$ e $\tfrac{x + 1}{2}$ lascia l'elemento invertibile $-2$ e il blocco $2 \times 2$
$$ (x - 1) \begin{pmatrix} x - 1 & 0 \\ \tfrac{x - 3}{2} & \tfrac{x + 1}{2} \end{pmatrix} . $$
Nella matrice interna, sottraendo la colonna $2$ dalla colonna $1$ si ottiene nel posto $(2, 1)$ l'elemento invertibile $-2$, e il determinante della matrice è $\tfrac{1}{2}(x - 1)(x + 1)$. Quindi la sua forma normale di Smith è $\operatorname{diag}(1, (x - 1)(x + 1))$, e la forma normale di Smith di $xI - C$ è
$$ \operatorname{diag}\bigl(1, \ 1, \ x - 1, \ (x - 1)^2(x + 1)\bigr) . $$
I divisori elementari sono $x - 1$, $(x - 1)^2$ e $x + 1$, quindi $C$ è simile a $J_1(1) \oplus J_2(1) \oplus J_1(-1)$, come nella @fig:pidm-jordan. Verifica: $C - I$ ha rango $2$, quindi l'autovalore $1$ ha $4 - 2 = 2$ blocchi.

Per $D$ usiamo i minori. Il minore $3 \times 3$ di $xI - D$ sulle righe $1, 2, 3$ e le colonne $1, 2, 3$ è $(x - 1)^3$, e il minore sulle righe $1, 2, 4$ e le colonne $2, 3, 4$ è $x + 1$:
$$ \det \begin{pmatrix} x & -1 & 0 \\ 0 & x - 1 & -1 \\ -1 & 1 & x - 2 \end{pmatrix} = (x - 1)^3, \qquad \det \begin{pmatrix} -1 & 0 & 0 \\ x - 1 & -1 & 0 \\ 1 & -2 & x + 1 \end{pmatrix} = x + 1 . $$
Questi sono coprimi, quindi $\Delta_3 = 1$, e la forma normale di Smith è $\operatorname{diag}(1, 1, 1, (x - 1)^3(x + 1))$. Quindi $D$ ha un solo fattore invariante, $V_D$ è ciclico, e $D$ è simile a $J_3(1) \oplus J_1(-1)$. Verifica: $D - I$ ha rango $3$, quindi l'autovalore $1$ ha un blocco.

Per il @thm:canf-similarity, $C$ e $D$ non sono simili, benché abbiano lo stesso polinomio caratteristico. Non hanno nemmeno lo stesso polinomio minimo: $m_C = (x - 1)^2(x + 1)$ e $m_D = (x - 1)^3(x + 1)$.
:::

I due esempi mostrano i due modi di lavorare. Le mosse danno $P$ e $Q$, che non abbiamo registrato qui, ma richiedono attenzione con gli elementi invertibili. I minori danno la diagonale rapidamente quando un minore è invertibile o quando due sono coprimi, ma ci sono $\binom{n}{k}^2$ minori di dimensione $k$.

::: check chk:pidm-canonical
1. Trova la forma normale di Smith di $xI - J_2(5)$ e di $xI - 5I_2$, e concludi che le due matrici non sono simili.
2. Una matrice $3 \times 3$ ha fattori invarianti $x$ e $x^2$. Trova la sua forma razionale e la sua forma di Jordan.
3. Una matrice $3 \times 3$ può avere fattori invarianti $x - 1$ e $(x - 2)^2$?
:::
