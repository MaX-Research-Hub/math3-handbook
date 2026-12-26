---
title: La decomposizione in spazi delle radici
source: content/A9-lie-algebras/06-root-space-decomposition/05-rtsp-decomposition.md
source_hash: "26f967da"
translator: agent
reviewed_by: ""
---

Da qui fino alla fine del capitolo, $H$ è una sottoalgebra torale massimale fissata dell'algebra semisemplice $L$. Tutte le radici sono radici rispetto a questa $H$.

## Radici

::: definition def:rtsp-root (Radici)
Una **radice dell'algebra di Lie** $L$ rispetto a $H$ è un peso non nullo del modulo aggiunto rispetto a $H$. Quindi $\alpha \in H^*$ è una radice esattamente quando $\alpha \neq 0$ e $L_\alpha \neq 0$. L'insieme di tutte le radici è $\Phi$.
:::

::: lean def:rtsp-root
:::

::: definition def:rtsp-root-space (Spazi delle radici)
Per $\alpha \in \Phi$ lo spazio di peso $L_\alpha = \{x \in L : [h, x] = \alpha(h)x \text{ per ogni } h \in H\}$ è lo **spazio della radice** di $\alpha$. I suoi elementi non nulli sono vettori radice per $\alpha$.
:::

::: lean def:rtsp-root-space
:::

La funzione $0$ è un peso del modulo aggiunto, ma non è una radice. Il suo spazio di peso ha un altro ruolo: è $H$.

::: proposition prop:rtsp-decomposition (La decomposizione)
Sia $H$ una sottoalgebra torale massimale dell'algebra di Lie semisemplice $L$ su $\mathbb{C}$, e sia $\Phi$ l'insieme delle radici. Allora $\Phi$ è finito, e
$$ L = H \oplus \bigoplus_{\alpha \in \Phi} L_\alpha . $$ {#eq:rtsp-decomposition}
Questa è la **decomposizione in spazi delle radici** di $L$. Gli addendi soddisfano:

1. $[H, H] = 0$, e $[h, x] = \alpha(h)x$ per $h \in H$ e $x \in L_\alpha$;
2. $[L_\alpha, L_\beta] \subseteq L_{\alpha + \beta}$ per $\alpha, \beta \in \Phi$. Quindi questa parentesi è in $H$ quando $\beta = -\alpha$, ed è $0$ quando $\alpha + \beta$ non è né una radice né $0$;
3. $\kappa(H, L_\alpha) = 0$, e $\kappa(L_\alpha, L_\beta) = 0$ quando $\alpha + \beta \neq 0$.
:::

::: proof
Per la @prop:rtsp-weight-decomposition, $L$ è la somma diretta di un numero finito di spazi di peso del modulo aggiunto. I pesi non nulli sono le radici, e $L_0 = C_L(H) = H$ per il @thm:rtsp-centralizer. Il punto 1 segue dalla @prop:rtsp-toral-abelian e dalla definizione di $L_\alpha$. Il punto 2 segue dalla @prop:rtsp-additive con $L_0 = H$, dove $L_{\alpha + \beta} = 0$ quando $\alpha + \beta$ non è un peso. Il punto 3 segue dalla @prop:rtsp-orthogonality.
:::

::: lean prop:rtsp-decomposition
:::

::: example ex:rtsp-sln-roots (Le radici di $\mathfrak{sl}_n$)
Sia $n \geq 2$, e sia $H$ lo spazio delle matrici diagonali di traccia $0$ in $\mathfrak{sl}_n$. È torale, poiché per l'@eq:lalg-matrix-units ogni $\operatorname{ad} h$ è diagonale nella base formata dalle $E_{ij}$ con $i \neq j$ e da una base di $H$. Una matrice che commuta con tutto $H$ è diagonale, quindi $H$ è massimale. Le radici sono
$$ \Phi = \{\varepsilon_i - \varepsilon_j : 1 \leq i, j \leq n,\ i \neq j\}, \qquad L_{\varepsilon_i - \varepsilon_j} = \mathbb{C}E_{ij} . $$
Queste funzioni sono distinte su $H$. Per $n = 2$ ce ne sono due. Per $n \geq 3$ possiamo scegliere gli elementi di $h$ con $h_1 + \dots + h_n = 0$ in modo che tutte le differenze $h_i - h_j$ siano distinte. Il conteggio è $n^2 - 1 = (n - 1) + n(n - 1)$.
:::

## La forma di Killing a blocchi

Scegliamo una base di $L$ a partire da una base di $H$ e basi degli spazi delle radici, ponendo $\alpha$ accanto a $-\alpha$. Per il punto 3 della proposizione, la matrice di $\kappa$ ha blocchi lungo la diagonale: un blocco per $H$, e uno per ogni coppia $\pm\alpha$. Nel blocco della coppia, gli elementi relative a $L_\alpha$ con sé stesso sono $0$. La @fig:rtsp-orthogonality mostra $\mathfrak{sl}_3$, dove $\kappa(x, y) = 6\operatorname{tr}(xy)$. Nella base $E_{11} - E_{22}$, $E_{22} - E_{33}$ di $H$ il blocco è
$$ \begin{bmatrix} 12 & -6 \\ -6 & 12 \end{bmatrix} . $$ {#eq:rtsp-sl3-gram}

::: figure fig:rtsp-orthogonality {fig=a9-rtsp-orthogonality width=0.65}
La matrice di $\kappa = 6\operatorname{tr}(xy)$ su $\mathfrak{sl}_3$ nella base formata da due matrici diagonali e le sei $E_{ij}$, ordinate in coppie opposte. Tutte gli elementi fuori dai quattro blocchi di dimensione $2$ sono $0$.
:::

Su $H$ le radici danno direttamente la forma di Killing.

::: proposition prop:rtsp-form-sum (La forma di Killing su $H$)
Per $h, h' \in H$,
$$ \kappa(h, h') = \sum_{\alpha \in \Phi} \dim(L_\alpha)\,\alpha(h)\alpha(h') . $$ {#eq:rtsp-form-sum}
:::

::: proof
L'operatore $\operatorname{ad} h \operatorname{ad} h'$ è $0$ su $H$ e moltiplica $L_\alpha$ per $\alpha(h)\alpha(h')$. La sua traccia è la somma a destra.
:::

::: lean prop:rtsp-form-sum
:::

::: example ex:rtsp-form-sum (Una verifica in $\mathfrak{sl}_3$)
Sia $h = E_{11} - E_{22} = \operatorname{diag}(1, -1, 0)$. Le sei radici assumono i valori $\pm2$, $\pm1$, $\pm1$ in $h$. La somma dei quadrati è $8 + 2 + 2 = 12$, che è il primo elemento dell'@eq:rtsp-sl3-gram. Per $h' = \operatorname{diag}(0, 1, -1)$ le radici $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2 - \varepsilon_3$, $\varepsilon_1 - \varepsilon_3$ assumono i valori $-1, 2, 1$. Quindi $\kappa(h, h') = 2(2 \cdot (-1) + (-1) \cdot 2 + 1 \cdot 1) = -6$.
:::

## Che cosa la decomposizione non dice ancora

In $\mathfrak{sl}_3$ ogni spazio della radice è una retta, e $[L_\alpha, L_\beta]$ è tutto $L_{\alpha + \beta}$ quando questo è uno spazio della radice. La proposizione non dà nessuna di queste informazioni. Non esclude che $2\alpha$ sia una radice insieme a $\alpha$. Per questi fatti serve uno strumento in più, una copia di $\mathfrak{sl}_2$ per ogni radice.

::: check chk:rtsp-decomposition
1. Sia $\alpha$ una radice, e sia $x \in L_\alpha$. Quanto vale $\kappa(x, x)$? Può $\kappa$ essere $0$ su tutto $L_\alpha \oplus L_{-\alpha}$?
2. Scrivi $x = E_{12} + 2E_{21} + \operatorname{diag}(1, 1, -2)$ in $\mathfrak{sl}_3$ come somma secondo la decomposizione in spazi delle radici, e calcola $\kappa(x, x)$ da essa.
3. $L$ ha dimensione $14$, e $H$ ha dimensione $2$. Quanto vale la somma delle dimensioni degli spazi delle radici? Perché il numero delle radici deve essere pari?
:::
