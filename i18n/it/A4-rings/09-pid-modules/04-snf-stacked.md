---
title: Basi adattate
source: content/A4-rings/09-pid-modules/04-snf-stacked.md
source_hash: "ab621413"
translator: agent
reviewed_by: ""
---

Un sottospazio $W$ di $F^n$ ha una base che si estende a una base di $F^n$. Un sottomodulo di $R^n$ non sempre ce l'ha: la base $2$ di $2\mathbb{Z}$ non si estende a una base di $\mathbb{Z}$. La forma normale di Smith dà il miglior risultato possibile. Le basi di $R^n$ e del sottomodulo possono essere scelte in modo che ogni vettore del secondo sia un multiplo di un vettore del primo.

::: definition def:snf-stacked (Basi adattate)
Sia $N$ un sottomodulo di $R^n$. Una base $e_1, \dots, e_n$ di $R^n$ ed elementi non nulli $d_1, \dots, d_r$ di $R$, con $r \leq n$, formano **basi adattate** per $N \subseteq R^n$ quando $d_1 \mid d_2 \mid \dots \mid d_r$ e $d_1 e_1, \dots, d_r e_r$ è una base di $N$.
:::

::: proposition prop:snf-stacked (Esistenza delle basi adattate)
Sia $R$ un dominio a ideali principali. Ogni sottomodulo $N$ di $R^n$ ha basi adattate.
:::

::: proof
Per il @thm:snf-submodule-free, $N$ ha una base $c_1, \dots, c_r$ con $r \leq n$. Sia $A$ la matrice $n \times r$ con colonne $c_j$. Per il @thm:snf-smith esistono $P$ e $Q$ invertibili tali che $PAQ = D$ sia in forma normale di Smith.

Siano $e_1, \dots, e_n$ le colonne di $P^{-1}$. Formano una base di $R^n$, poiché $v \mapsto P^{-1}v$ è un automorfismo di $R^n$ che manda la base standard in questi vettori. Le colonne di $AQ$ generano $N$, poiché $Q$ è invertibile. Sono anche linearmente indipendenti: se $AQv = 0$, allora $Qv = 0$, poiché le colonne di $A$ sono linearmente indipendenti, e quindi $v = 0$. Quindi le colonne di $AQ = P^{-1}D$ formano una base di $N$. La colonna $j$ di $D$ è $d_j$ volte il $j$-esimo vettore della base standard, quindi la colonna $j$ di $P^{-1}D$ è $d_j e_j$. Una base non contiene vettori nulli, quindi $d_1, \dots, d_r$ sono tutti non nulli, e ciascuno divide il successivo, poiché $D$ è in forma normale di Smith.
:::

Nelle basi adattate l'inclusione $N \to R^n$ ha matrice $D$: manda il $j$-esimo vettore di base di $N$ in $d_j e_j$. Una scelta opportuna delle basi da entrambe le parti rende diagonale l'inclusione. In questa forma A2 enuncia il teorema per i sottospazi, con tutti i $d_j = 1$.

::: example ex:snf-stacked (Basi adattate nel piano)
Sia $N \subseteq \mathbb{Z}^2$ generato da $(4, 2)$ e $(2, 4)$. La matrice $A = \begin{pmatrix} 4 & 2 \\ 2 & 4 \end{pmatrix}$ ha forma normale di Smith $\operatorname{diag}(2, 6)$: gli elementi hanno massimo comune divisore $2$, e $\det A = 12$. Un'esecuzione dell'@alg:snf-smith scambia le colonne, sottrae $2$ volte la riga $1$ dalla riga $2$, e azzera il resto della riga $1$. Prima dell'ultimo cambio di segno si ha
$$ P = \begin{pmatrix} 1 & 0 \\ -2 & 1 \end{pmatrix}, \qquad PAQ = \begin{pmatrix} 2 & 0 \\ 0 & -6 \end{pmatrix}, \qquad P^{-1} = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix} . $$
Quindi $e_1 = (1, 2)$ e $e_2 = (0, 1)$ formano una base di $\mathbb{Z}^2$, e $2e_1 = (2, 4)$ e $-6e_2$ formano una base di $N$. Lo stesso vale per $2e_1$ e $6e_2$, con $6e_2 = (0, 6)$. Infatti $(4, 2) = 2 \cdot (2, 4) - (0, 6)$. La @fig:snf-stacked mostra le basi originali e quelle adattate. Entrambi i parallelogrammi di $N$ hanno area $12$, l'indice di $N$ in $\mathbb{Z}^2$, e $\mathbb{Z}^2 / N \cong \mathbb{Z}/2 \oplus \mathbb{Z}/6$.
:::

::: figure fig:snf-stacked {fig=a4-snf-stacked width=0.85}
Basi adattate per il reticolo $N$ generato da $(4, 2)$ e $(2, 4)$. I punti grandi sono i punti di $N$. A sinistra: la base standard di $\mathbb{Z}^2$ e la base data di $N$, con il suo parallelogramma. A destra: la base $e_1 = (1, 2)$, $e_2 = (0, 1)$ di $\mathbb{Z}^2$ e la base $2e_1$, $6e_2$ di $N$. Ogni vettore della seconda base è un multiplo di un vettore della prima.
:::

Le basi non sono uniche. Nell'esempio, $e_1$ e $e_2 + e_1 = (1, 3)$ funzionano altrettanto bene, con $2e_1$ e $6(e_2 + e_1)$ come base di $N$, poiché $6e_1 = 3 \cdot 2e_1$ appartiene a $N$. Gli elementi $d_j$ sono unici a meno di elementi invertibili, come mostra la @sec:snf-uniqueness, poiché sono determinati dal modulo $R^n / N$.

::: corollary cor:snf-quotient-of-stacked (Il quoziente per un sottomodulo adattato)
Se $e_1, \dots, e_n$ e $d_1, \dots, d_r$ sono basi adattate per $N \subseteq R^n$, allora
$$ R^n / N \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} . $$
:::

::: proof
L'applicazione $\varphi: R^n \to R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r}$ definita da
$$ \varphi(a_1 e_1 + \dots + a_n e_n) = (a_1 + (d_1), \dots, a_r + (d_r), a_{r+1}, \dots, a_n) $$
è ben definita, poiché gli $e_i$ formano una base, ed è un omomorfismo suriettivo. Il suo nucleo è formato dagli $\sum a_i e_i$ con $d_i \mid a_i$ per $i \leq r$ e $a_i = 0$ per $i > r$. Questi sono le combinazioni di $d_1 e_1, \dots, d_r e_r$, cioè $N$. Il primo teorema di isomorfismo (@thm:modh-isomorphism-theorems) dà il risultato.
:::

Su $\mathbb{Z}$ con $r = n$, il quoziente ha $|d_1 d_2 \cdots d_n|$ elementi, e questo è $|\det A|$ per ogni matrice $A$ le cui colonne formano una base di $N$, per la @prop:snf-minors. È la @prop:fab-index-det di A3.

::: check chk:snf-stacked
1. Sia $N \subseteq \mathbb{Z}^2$ generato da $(2, 0)$ e $(0, 3)$. Dimostra che $e_1 = (2, 3)$, $e_2 = (1, 1)$ con $d_1 = 1$, $d_2 = 6$ sono basi adattate per $N$.
2. Trova basi adattate per $N = 2\mathbb{Z}^2$. Quali basi di $\mathbb{Z}^2$ possono fungere da $e_1, e_2$?
3. Per un sottomodulo $N \subseteq \mathbb{Z}^n$ di rango $n$, dimostra che $|\mathbb{Z}^n / N| = |d_1 \cdots d_n|$.
:::
