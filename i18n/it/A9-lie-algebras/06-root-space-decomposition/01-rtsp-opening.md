---
title: La diagonale di $\mathfrak{sl}_3$
source: content/A9-lie-algebras/06-root-space-decomposition/01-rtsp-opening.md
source_hash: "2e7aaadd"
translator: agent
reviewed_by: ""
---

Cominciamo dall'algebra la cui figura viene copiata in tutto il capitolo.

## Sei autovettori per tutte le matrici diagonali

Sia $H$ lo spazio delle matrici diagonali $h = \operatorname{diag}(h_1, h_2, h_3)$ con $h_1 + h_2 + h_3 = 0$. Ha dimensione $2$. Per l'@eq:lalg-matrix-units,
$$ [h, E_{ij}] = (h_i - h_j)E_{ij}, \qquad [h, h'] = 0 \quad \text{per } h, h' \in H . $$ {#eq:rtsp-diagonal}
Quindi $E_{ij}$ è un autovettore di $\operatorname{ad} h$ per ogni $h \in H$ contemporaneamente. L'autovalore varia con $h$, e lo fa linearmente. È il valore in $h$ della funzione $\varepsilon_i - \varepsilon_j \in H^*$. Per $i \neq j$ queste sei funzioni sono diverse e nessuna di esse è $0$. Dunque
$$ \mathfrak{sl}_3 = H \oplus \mathbb{C}E_{12} \oplus \mathbb{C}E_{13} \oplus \mathbb{C}E_{23} \oplus \mathbb{C}E_{21} \oplus \mathbb{C}E_{31} \oplus \mathbb{C}E_{32}, $$ {#eq:rtsp-sl3}
con $8 = 2 + 6$. Lo spazio $H$ è la parte su cui tutto $H$ agisce come $0$. La @fig:rtsp-matrix-positions mostra quale funzione appartiene a quale posizione della matrice.

::: figure fig:rtsp-matrix-positions {fig=a9-rtsp-matrix-positions width=0.7}
Le nove posizioni di una matrice $3 \times 3$. Una posizione $(i, j)$ fuori dalla diagonale porta la funzione $\varepsilon_i - \varepsilon_j$. Le tre tonalità sopra la diagonale si ritrovano sotto di essa per le funzioni opposte. Le posizioni diagonali appartengono a $H$.
:::

Non ogni elemento di $H$ basta per questa decomposizione. Per $h = \operatorname{diag}(1, 0, -1)$ sia $E_{12}$ sia $E_{23}$ hanno autovalore $1$, quindi l'autospazio di $\operatorname{ad} h$ relativo a $1$ è un piano. L'elemento $\operatorname{diag}(1, -1, 0)$ separa questi due, con gli autovalori $2$ e $-1$. Le funzioni su tutto $H$ separano tutte e sei.

## Che cosa le funzioni sanno sui commutatori

Le sei funzioni contengono già una gran parte della moltiplicazione di $\mathfrak{sl}_3$. Per esempio, $[E_{12}, E_{23}] = E_{13}$, e $(\varepsilon_1 - \varepsilon_2) + (\varepsilon_2 - \varepsilon_3) = \varepsilon_1 - \varepsilon_3$. Inoltre $[E_{12}, E_{13}] = 0$, e la somma $2\varepsilon_1 - \varepsilon_2 - \varepsilon_3$ non è una delle sei funzioni. Il commutatore $[E_{12}, E_{21}] = \operatorname{diag}(1, -1, 0)$ sta in $H$, e le due funzioni si sommano a $0$. In ogni caso il commutatore va alla posizione che la somma indica, oppure è $0$.

::: example ex:rtsp-values (I sei valori per una matrice)
Sia $h = \operatorname{diag}(2, 1, -3)$. I valori delle sei funzioni in $h$ sono $h_1 - h_2 = 1$, $h_2 - h_3 = 4$ e $h_1 - h_3 = 5$, e i loro opposti. Perciò il polinomio caratteristico di $\operatorname{ad} h$ su $\mathfrak{sl}_3$ è $t^2(t^2 - 1)(t^2 - 16)(t^2 - 25)$. Il fattore $t^2$ proviene da $H$. Gli altri fattori vengono a coppie, poiché a $\varepsilon_i - \varepsilon_j$ corrisponde anche il suo opposto. La relazione $1 + 4 = 5$ è la somma qui sopra.
:::

## Le domande

Ogni algebra di Lie semisemplice su $\mathbb{C}$ ha una sottoalgebra $H$ e una decomposizione come nell'@eq:rtsp-sl3? Se ce l'ha, che cosa può essere l'insieme delle funzioni? L'esagono ha tre proprietà che possiamo verificare in generale.

- A ogni funzione corrisponde anche il suo opposto, e nessun altro multiplo.
- Ogni funzione appartiene a una retta in $L$.
- L'esagono si trasforma in sé stesso rispetto alla riflessione nella retta ortogonale a ciascuno dei sei vettori.

Le Sezioni da 6.2 a 6.4 costruiscono $H$, e le Sezioni da 6.5 a 6.8 dimostrano le tre proprietà per ogni $L$.

::: check chk:rtsp-opening
1. Quali delle sei funzioni hanno valore $3$ in $h = \operatorname{diag}(2, -1, -1)$?
2. Calcola $[E_{13}, E_{32}]$ e $[E_{13}, E_{21}]$, e confrontali con le somme delle funzioni.
3. Quante funzioni $\varepsilon_i - \varepsilon_j$ con $i \neq j$ ci sono per $\mathfrak{sl}_n$? Verifica che il loro numero e la dimensione di $H$ diano $n^2 - 1$.
:::
