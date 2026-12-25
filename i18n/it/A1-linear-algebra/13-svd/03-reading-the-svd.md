---
title: Leggere la decomposizione
source: content/A1-linear-algebra/13-svd/03-reading-the-svd.md
source_hash: "2554f994"
translator: agent
reviewed_by: ""
---

Una decomposizione ai valori singolari contiene le risposte alla maggior parte delle domande dei primi capitoli. Il rango, le basi dei quattro sottospazi, il determinante e l'inversa si possono tutti leggere dai tre fattori.

::: theorem thm:svd-rank (La SVD e i quattro sottospazi)
Sia $A = U\Sigma V^{\mathsf T}$ una decomposizione ai valori singolari della matrice $A$ di dimensioni $m \times n$, con $r$ valori singolari positivi. Allora $r$ è il rango di $A$, e
1. $\mathbf{v}_1, \dots, \mathbf{v}_r$ è una base ortonormale dello spazio delle righe $C(A^{\mathsf T})$;
2. $\mathbf{v}_{r+1}, \dots, \mathbf{v}_n$ è una base ortonormale dello spazio nullo $N(A)$;
3. $\mathbf{u}_1, \dots, \mathbf{u}_r$ è una base ortonormale dello spazio delle colonne $C(A)$;
4. $\mathbf{u}_{r+1}, \dots, \mathbf{u}_m$ è una base ortonormale dello spazio nullo sinistro $N(A^{\mathsf T})$.
:::

::: proof
Poiché $V$ è ortogonale, $AV = U\Sigma$ dà $A\mathbf{v}_i = \sigma_i\mathbf{u}_i$ per ogni $i$, con $\sigma_i = 0$ per $i > r$. Allo stesso modo $A^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}$ dà $A^{\mathsf T}\mathbf{u}_i = \sigma_i\mathbf{v}_i$, di nuovo con $\sigma_i = 0$ per $i > r$.

I vettori $A\mathbf{v}_1, \dots, A\mathbf{v}_n$ generano $C(A)$, e sono $\sigma_1\mathbf{u}_1, \dots, \sigma_r\mathbf{u}_r$ e zeri. Quindi $\mathbf{u}_1, \dots, \mathbf{u}_r$ generano $C(A)$, ed essendo ortonormali sono linearmente indipendenti. Questo dimostra il punto 3 e $r = \operatorname{rank} A$. Lo stesso ragionamento con $A^{\mathsf T}$ dimostra il punto 1.

I vettori $\mathbf{v}_{r+1}, \dots, \mathbf{v}_n$ appartengono a $N(A)$ e sono ortonormali, quindi sono linearmente indipendenti. Il loro numero è $n - r$, che è $\dim N(A)$ per il @thm:rank-nullity. Quindi sono una base di $N(A)$, cioè vale il punto 2. Il punto 4 è il punto 2 per $A^{\mathsf T}$, il cui spazio nullo ha dimensione $m - r$.
:::

::: lean thm:svd-rank
:::

Il teorema dà in una volta sola basi ortonormali di tutti e quattro i sottospazi, e li accoppia. La @fig:svd-subspaces è la figura dei sottospazi fondamentali del Capitolo 5 con le basi disegnate. La matrice $A$ manda il vettore di base $\mathbf{v}_i$ dello spazio delle righe in $\sigma_i$ volte il vettore di base $\mathbf{u}_i$ dello spazio delle colonne. In queste basi, la restrizione di $A$ allo spazio delle righe è la matrice diagonale $\Sigma_r$, e lo spazio nullo va a zero. L'ortogonalità tra lo spazio delle righe e lo spazio nullo della @prop:fundamental-orthogonality si vede nell'ortogonalità delle colonne di $V$.

::: figure fig:svd-subspaces {fig=a1-svd-subspaces width=0.9}
I quattro sottospazi con le basi del @thm:svd-rank. I vettori singolari destri $\mathbf{v}_1, \dots, \mathbf{v}_r$ generano lo spazio delle righe e $\mathbf{v}_{r+1}, \dots, \mathbf{v}_n$ generano lo spazio nullo. I vettori singolari sinistri dividono $\mathbb{R}^m$ nello stesso modo. $A$ manda $\mathbf{v}_i$ in $\sigma_i\mathbf{u}_i$, $A^{\mathsf T}$ rimanda $\mathbf{u}_i$ in $\sigma_i\mathbf{v}_i$, ed entrambe mandano gli altri vettori di base a zero.
:::

::: example ex:svd-subspaces
Per la matrice alta $B$ dell'@ex:svd-tall, il rango è 2 e $N(B) = \{\mathbf{0}\}$, poiché entrambe le colonne di $V$ corrispondono a valori singolari positivi. Lo spazio delle colonne è il piano generato da $\mathbf{u}_1 = (2, 1, 1)/\sqrt6$ e $\mathbf{u}_2 = (0, 1, -1)/\sqrt2$, e lo spazio nullo sinistro è la retta per $\mathbf{u}_3 = (1, -1, -1)/\sqrt3$. Un vettore $\mathbf{b}$ appartiene a $C(B)$ esattamente quando $\mathbf{u}_3 \cdot \mathbf{b} = 0$, cioè $b_1 = b_2 + b_3$.
:::

## Una somma di pezzi di rango uno

La forma ridotta dell'@eq:svd-reduced scrive $A$ come somma di $r$ matrici di rango uno,
$$ A = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \sigma_2\mathbf{u}_2\mathbf{v}_2^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T} . $$ {#eq:svd-rank-one-sum}
Ogni pezzo $\mathbf{u}_i\mathbf{v}_i^{\mathsf T}$ è un prodotto esterno di due versori, quindi tutti i suoi elementi valgono al massimo 1 in valore assoluto, e il fattore $\sigma_i$ dice quanto pesa il pezzo. I pezzi sono ortogonali tra loro in due sensi: le loro colonne stanno sulle rette ortogonali degli $\mathbf{u}_i$, e le loro righe sulle rette ortogonali dei $\mathbf{v}_i$.

Nel nostro esempio i due pezzi sono
$$ \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix} = 3\sqrt5\,\frac{1}{\sqrt{20}}\begin{bmatrix} 1 & 1 \\ 3 & 3 \end{bmatrix} + \sqrt5\,\frac{1}{\sqrt{20}}\begin{bmatrix} 3 & -3 \\ -1 & 1 \end{bmatrix} = \begin{bmatrix} 1.5 & 1.5 \\ 4.5 & 4.5 \end{bmatrix} + \begin{bmatrix} 1.5 & -1.5 \\ -0.5 & 0.5 \end{bmatrix} . $$
Il primo pezzo è il più grande. Togliendo il secondo resta una matrice di rango uno, con un errore di grandezza $\sqrt5$ nelle due norme, come mostra la @sec:low-rank.

Le somme parziali $A_k = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \dots + \sigma_k\mathbf{u}_k\mathbf{v}_k^{\mathsf T}$ sono matrici di rango $k$. La @fig:rank-one-sum le mostra per una matrice $8 \times 8$ di zeri e uni, disegnata come l'immagine di una finestra. Le sue righe sono solo di tre tipi, quindi il suo rango è 3, e tre pezzi la ricostruiscono esattamente. Il primo pezzo dà già la forma a grandi linee. Questa è l'idea alla base della compressione delle immagini nella @sec:image-compression.

::: figure fig:rank-one-sum {fig=a1-rank-one-sum width=0.95}
Riga superiore: i tre pezzi $\sigma_i\mathbf{u}_i\mathbf{v}_i^{\mathsf T}$ di una matrice $A$ di dimensioni $8 \times 8$ di rango 3, disegnati come immagini con il nero per gli elementi grandi. Riga inferiore: le somme parziali $A_1$, $A_2$ e $A_3 = A$. Ogni pezzo è un prodotto esterno, quindi tutte le sue righe hanno lo stesso schema, e così le sue colonne.
:::

## Determinante, inversa e potenze

Per una matrice quadrata $A = U\Sigma V^{\mathsf T}$, il determinante è $\det A = \det U \det\Sigma \det V$, e $\det U$ e $\det V$ valgono $\pm 1$. Quindi
$$ |\det A| = \sigma_1\sigma_2\cdots\sigma_n . $$ {#eq:svd-det}
Il fattore di volume della @fig:svd-opening è il prodotto delle dilatazioni, perché rotazioni e riflessioni non cambiano il volume. Nel nostro esempio $\det A = 15 = 3\sqrt5 \cdot \sqrt5$.

La matrice $A$ è invertibile quando tutti gli $n$ valori singolari sono positivi, e allora
$$ A^{-1} = V\Sigma^{-1}U^{\mathsf T} = \frac{1}{\sigma_1}\mathbf{v}_1\mathbf{u}_1^{\mathsf T} + \dots + \frac{1}{\sigma_n}\mathbf{v}_n\mathbf{u}_n^{\mathsf T} . $$ {#eq:svd-inverse}
I ruoli di $\mathbf{u}$ e $\mathbf{v}$ si scambiano, e la massima dilatazione di $A^{-1}$ è $1/\sigma_n$. Un piccolo valore singolare di $A$ vuol dire un'inversa grande. La @sec:norms trasforma questo in una misura di sensibilità, e la @sec:pseudoinverse estende la formula a tutte le matrici.

La SVD non dà le potenze come fa la decomposizione spettrale: $A^2 = U\Sigma V^{\mathsf T}U\Sigma V^{\mathsf T}$, e $V^{\mathsf T}U$ in generale non è l'identità. Dà invece i prodotti $A^{\mathsf T}A = V\Sigma^{\mathsf T}\Sigma V^{\mathsf T}$ e $AA^{\mathsf T} = U\Sigma\Sigma^{\mathsf T}U^{\mathsf T}$. Queste sono decomposizioni spettrali delle due matrici simmetriche, con autovalori $\sigma_i^2$ e zeri.

::: check chk:svd-reading
1. Una matrice $5 \times 3$ ha valori singolari 4, 2, 0. Quali sono le dimensioni dei suoi quattro sottospazi?
2. Quali colonne di $U$ e $V$ nell'@ex:svd-tall danno una base dello spazio nullo sinistro di $B$, e quali dello spazio nullo?
3. Una matrice $3 \times 3$ ha valori singolari 5, 2, 0.1. Quanto vale $|\det A|$, e quanto è il massimo valore singolare di $A^{-1}$?
:::
