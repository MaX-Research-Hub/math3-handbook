---
title: La migliore approssimazione di rango inferiore
source: content/A1-linear-algebra/13-svd/06-low-rank.md
source_hash: "c22fbcec"
translator: agent
reviewed_by: ""
---

Le somme parziali $A_k$ della @sec:reading-the-svd conservano i $k$ pezzi più grandi di $A$. Il teorema di questa sezione dice che nessun'altra matrice di rango $k$ è più vicina ad $A$. Ecco perché la SVD viene usata per comprimere dati: trova il miglior riassunto di una certa grandezza.

::: theorem thm:eckart-young (Eckart e Young)
Sia $A$ una matrice con la SVD ridotta dell'@eq:svd-reduced e, per $k < r$, sia $A_k = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \dots + \sigma_k\mathbf{u}_k\mathbf{v}_k^{\mathsf T}$. Per ogni matrice $B$ della stessa dimensione con $\operatorname{rank} B \le k$,
$$ \lVert A - B \rVert \ge \lVert A - A_k \rVert = \sigma_{k+1} \qquad\text{e}\qquad \lVert A - B \rVert_F \ge \lVert A - A_k \rVert_F = \sqrt{\sigma_{k+1}^2 + \dots + \sigma_r^2} . $$ {#eq:eckart-young}
:::

::: lean thm:eckart-young
:::

Cominciamo dalle due uguaglianze. La differenza $A - A_k = \sigma_{k+1}\mathbf{u}_{k+1}\mathbf{v}_{k+1}^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T}$ ha già la forma di una SVD ridotta, con i valori singolari $\sigma_{k+1}, \dots, \sigma_r$. Perciò il @thm:norm-sigma fornisce entrambe le norme. Il lavoro vero sta nelle due disuguaglianze.

::: proof
*Norma spettrale.* Sia $B$ di rango al massimo $k$. Per il @thm:rank-nullity il suo spazio nullo ha dimensione almeno $n - k$. Il sottospazio generato $S$ da $\mathbf{v}_1, \dots, \mathbf{v}_{k+1}$ ha dimensione $k + 1$. La somma delle due dimensioni supera $n$, quindi $N(B)$ e $S$ hanno in comune un versore $\mathbf{x}$. Scriviamo $\mathbf{x} = c_1\mathbf{v}_1 + \dots + c_{k+1}\mathbf{v}_{k+1}$ con $c_1^2 + \dots + c_{k+1}^2 = 1$. Allora $B\mathbf{x} = \mathbf{0}$ e i vettori $\sigma_i c_i \mathbf{u}_i$ sono ortogonali, quindi
$$ \lVert (A - B)\mathbf{x} \rVert^2 = \lVert A\mathbf{x} \rVert^2 = \sigma_1^2c_1^2 + \dots + \sigma_{k+1}^2c_{k+1}^2 \ge \sigma_{k+1}^2(c_1^2 + \dots + c_{k+1}^2) = \sigma_{k+1}^2 . $$
Quindi $\lVert A - B \rVert \ge \sigma_{k+1}$. Il ragionamento vale per ogni $k$ se poniamo $\sigma_i = 0$ per $i > r$.

*Norma di Frobenius.* Usiamo il lemma qui sotto con $X = A - B$, $Y = B$ e $j = k + 1$. Poiché $\operatorname{rank} B \le k$, si ha $\sigma_{k+1}(B) = 0$ e il lemma dà $\sigma_{i+k}(A) \le \sigma_i(A - B)$ per ogni $i$. Sommando i quadrati,
$$ \lVert A - B \rVert_F^2 = \sum_{i \ge 1} \sigma_i(A - B)^2 \ge \sum_{i \ge 1} \sigma_{i+k}(A)^2 = \sigma_{k+1}^2 + \dots + \sigma_r^2 . $$
:::

Il lemma è dovuto a Weyl. Qui $\sigma_i(X)$ è l'$i$-esimo valore singolare di $X$, e $\sigma_i(X) = 0$ quando $i$ supera il numero dei valori singolari.

::: lemma lem:weyl-singular (Disuguaglianza di Weyl)
Per matrici $X$ e $Y$ della stessa dimensione e per ogni $i, j \ge 1$,
$$ \sigma_{i+j-1}(X + Y) \le \sigma_i(X) + \sigma_j(Y) . $$
:::

::: proof
Siano $X_{i-1}$ e $Y_{j-1}$ le somme parziali delle SVD di $X$ e $Y$ con $i - 1$ e $j - 1$ termini. La loro somma ha rango al massimo $i + j - 2$. Per la parte sulla norma spettrale del @thm:eckart-young, applicata a $X + Y$ con $k = i + j - 2$, e per la disuguaglianza triangolare,
$$ \sigma_{i+j-1}(X + Y) \le \lVert (X + Y) - (X_{i-1} + Y_{j-1}) \rVert \le \lVert X - X_{i-1} \rVert + \lVert Y - Y_{j-1} \rVert = \sigma_i(X) + \sigma_j(Y) . $$
:::

Nel nostro esempio, per $k = 1$, la matrice d'errore è il secondo pezzo $\begin{bmatrix} 1.5 & -1.5 \\ -0.5 & 0.5 \end{bmatrix}$ della @sec:reading-the-svd. Ha rango uno, quindi entrambe le sue norme valgono $\sigma_2 = \sqrt5$. Nessuna matrice di rango uno si avvicina ad $A$ più di $\sqrt5$, in nessuna delle due norme.

Gli errori relativi $\sigma_{k+1}/\sigma_1$ e $\lVert A - A_k \rVert_F/\lVert A \rVert_F$ indicano quanto di $A$ l'approssimazione trascura. La @fig:eckart-young-error li rappresenta per l'immagine $128 \times 128$ della sezione successiva. L'errore cala in fretta all'inizio e lentamente dopo. Entrambe le curve raggiungono zero per $k = 66$, il rango dell'immagine.

::: figure fig:eckart-young-error {fig=a1-eckart-young-error width=0.7}
Gli errori relativi della migliore approssimazione di rango $k$ dell'immagine $128 \times 128$ della @sec:image-compression, nella norma spettrale ($\sigma_{k+1}/\sigma_1$) e nella norma di Frobenius, in funzione di $k$. I segni sono a $k = 1, 5, 20, 50$, i ranghi della @fig:compression-ranks.
:::

::: pitfall pit:low-rank-entries
La migliore approssimazione di rango $k$ è la migliore nelle due norme, ma può uscire dall'intervallo dei dati. L'immagine della sezione successiva ha valori di grigio da 35 a 250, ma la sua approssimazione $A_{20}$ ha elementi fino a 282.5, oltre il valore massimo 255 che un file di immagine può contenere. Un programma che scrive $A_k$ come immagine deve limitare gli elementi all'intervallo da 0 a 255.
:::

Il teorema fu dimostrato per la norma di Frobenius da Schmidt nel 1907, in un articolo sulle equazioni integrali [@schmidt1907], e ritrovato da Eckart e Young nel 1936 [@eckart1936] per l'analisi dei test psicologici. Mirsky lo estese nel 1960 a tutte le norme invarianti per matrici ortogonali; Stewart ne racconta la storia [@stewart1993].

::: check chk:svd-low-rank
1. Una matrice ha valori singolari 10, 3, 1, 0.5. Qual è l'errore della migliore approssimazione di rango 2 in entrambe le norme?
2. Perché nessuna matrice di rango 1 può essere più vicina a $\operatorname{diag}(5, 5)$ di $5$ nella norma spettrale? La migliore è unica?
3. Quanti numeri conserva l'approssimazione di rango $k$ di una matrice $m \times n$, se si conservano $\mathbf{u}_i$, $\sigma_i$ e $\mathbf{v}_i$?
:::
