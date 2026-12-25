---
title: La circonferenza e l'ellisse
source: content/A1-linear-algebra/13-svd/01-circle-to-ellipse.md
source_hash: "5f4117cb"
translator: agent
reviewed_by: ""
---

Applica $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ ai versori $\mathbf{x} = (\cos t, \sin t)$. La lunghezza $\lVert A\mathbf{x} \rVert$ varia con $t$, e la @fig:circle-ellipse (c) la rappresenta. È massima per $t = \pi/4$ e minima per $t = 3\pi/4$, e queste due direzioni formano un angolo retto. La lunghezza massima è $3\sqrt5 \approx 6.71$ e la minima è $\sqrt5 \approx 2.24$.

::: figure fig:circle-ellipse {fig=a1-circle-ellipse width=0.98}
(a) La circonferenza goniometrica con $\mathbf{v}_1 = (1, 1)/\sqrt2$ e $\mathbf{v}_2 = (-1, 1)/\sqrt2$. (b) La sua immagine tramite $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$, un'ellisse con semiassi $A\mathbf{v}_1 = \sigma_1\mathbf{u}_1$ e $A\mathbf{v}_2 = \sigma_2\mathbf{u}_2$; la circonferenza grigia è quella goniometrica, nella scala di (b). (c) La lunghezza $\lVert A\mathbf{x} \rVert$ lungo la circonferenza: il suo massimo $\sigma_1 = 3\sqrt5$ è in $\mathbf{v}_1$ e il suo minimo $\sigma_2 = \sqrt5$ in $\mathbf{v}_2$.
:::

Per trovare queste direzioni senza un disegno, eleviamo la lunghezza al quadrato. Per la regola $(A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y})$ dell'@eq:transpose-dot,
$$ \lVert A\mathbf{x} \rVert^2 = (A\mathbf{x}) \cdot (A\mathbf{x}) = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} . $$ {#eq:svd-length-squared}
Il quadrato della lunghezza è la forma quadratica della matrice $A^{\mathsf T}A$. Questa matrice è simmetrica, poiché $(A^{\mathsf T}A)^{\mathsf T} = A^{\mathsf T}A$, ed è semidefinita positiva, poiché la sua forma quadratica è il quadrato di una lunghezza. Quindi possiamo usare il Capitolo 12. Sui versori la forma quadratica è il quoziente di Rayleigh e, per il @thm:rayleigh, il suo valore massimo è il più grande autovalore di $A^{\mathsf T}A$, raggiunto in un autovettore.

Per la nostra matrice,
$$ A^{\mathsf T}A = \begin{bmatrix} 3 & 4 \\ 0 & 5 \end{bmatrix}\begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix} = \begin{bmatrix} 25 & 20 \\ 20 & 25 \end{bmatrix} , $$
con autovalori $45$ e $5$ e autovettori unitari $\mathbf{v}_1 = (1, 1)/\sqrt2$ e $\mathbf{v}_2 = (-1, 1)/\sqrt2$. La lunghezza massima di $A\mathbf{x}$ è $\sqrt{45} = 3\sqrt5$, in $\mathbf{v}_1$, e la minima è $\sqrt5$, in $\mathbf{v}_2$. Le radici quadrate degli autovalori di $A^{\mathsf T}A$ hanno un nome.

::: definition def:singular-value (Valori singolari)
Sia $A$ una matrice reale $m \times n$, sia $p = \min(m, n)$ e siano $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n \ge 0$ gli autovalori di $A^{\mathsf T}A$. I **valori singolari** di $A$ sono i $p$ numeri
$$ \sigma_i = \sqrt{\lambda_i} , \qquad i = 1, \dots, p , $$
nell'ordine $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_p \ge 0$.
:::

Per il teorema spettrale e l'@exr:sym-ata gli autovalori sono reali e maggiori o uguali a 0, quindi le radici quadrate esistono. Quando $n > m$, la matrice $A^{\mathsf T}A$ di ordine $n$ ha rango al massimo $m$, quindi i suoi ultimi $n - m$ autovalori sono 0, e la definizione li lascia fuori. L'@exr:svd-transpose mostra che $A$ e $A^{\mathsf T}$ hanno gli stessi valori singolari.

::: example ex:svd-first-values
Per una matrice diagonale i valori singolari sono i valori assoluti degli elementi diagonali. Se $D = \begin{bmatrix} 2 & 0 \\ 0 & -3 \end{bmatrix}$, allora $D^{\mathsf T}D = \operatorname{diag}(4, 9)$, quindi $\sigma_1 = 3$ e $\sigma_2 = 2$. Il segno di $-3$ scompare nell'elevamento al quadrato, e nell'ordine il 3 viene per primo.

Per la colonna $\mathbf{a} = (1, 2, 2)$, vista come matrice $3 \times 1$, $\mathbf{a}^{\mathsf T}\mathbf{a} = 9$ è una matrice $1 \times 1$. C'è un solo valore singolare, $\sigma_1 = 3 = \lVert \mathbf{a} \rVert$.
:::

## L'immagine della circonferenza

Nell'esempio le immagini $A\mathbf{v}_1 = (3, 9)/\sqrt2$ e $A\mathbf{v}_2 = (-3, 1)/\sqrt2$ sono perpendicolari, poiché $-9 + 9 = 0$. Non è un caso. Per l'@eq:transpose-dot, per due autovettori qualsiasi $\mathbf{v}_i$, $\mathbf{v}_j$ di $A^{\mathsf T}A$,
$$ (A\mathbf{v}_i) \cdot (A\mathbf{v}_j) = \mathbf{v}_i^{\mathsf T}A^{\mathsf T}A\mathbf{v}_j = \lambda_j\,\mathbf{v}_i \cdot \mathbf{v}_j . $$ {#eq:svd-images-orthogonal}
Per autovettori ortonormali il membro di destra è $0$ quando $i \neq j$, ed è $\lambda_i = \sigma_i^2$ quando $i = j$. Quindi le immagini $A\mathbf{v}_i$ sono perpendicolari, con lunghezze $\sigma_i$. Quando $\sigma_i > 0$ scriviamo $A\mathbf{v}_i = \sigma_i\mathbf{u}_i$ con un versore $\mathbf{u}_i$. Nell'esempio, $\mathbf{u}_1 = (1, 3)/\sqrt{10}$ e $\mathbf{u}_2 = (-3, 1)/\sqrt{10}$.

::: proposition prop:ellipse (L'immagine della sfera unitaria)
Sia $A$ una matrice invertibile $n \times n$ con valori singolari $\sigma_1 \ge \dots \ge \sigma_n$. Esistono basi ortonormali $\mathbf{v}_1, \dots, \mathbf{v}_n$ e $\mathbf{u}_1, \dots, \mathbf{u}_n$ di $\mathbb{R}^n$ tali che $A\mathbf{v}_i = \sigma_i\mathbf{u}_i$. L'immagine della sfera unitaria tramite $A$ è l'ellissoide
$$ \frac{z_1^2}{\sigma_1^2} + \frac{z_2^2}{\sigma_2^2} + \dots + \frac{z_n^2}{\sigma_n^2} = 1 , $$
dove $z_1, \dots, z_n$ sono le coordinate nella base $\mathbf{u}_1, \dots, \mathbf{u}_n$. I suoi semiassi sono $\sigma_1\mathbf{u}_1, \dots, \sigma_n\mathbf{u}_n$.
:::

::: proof
Per il teorema spettrale (@thm:spectral-real), la matrice simmetrica $A^{\mathsf T}A$ ha una base ortonormale di autovettori $\mathbf{v}_1, \dots, \mathbf{v}_n$ con autovalori $\sigma_1^2 \ge \dots \ge \sigma_n^2$. Se qualche $\sigma_i$ fosse 0, allora $\lVert A\mathbf{v}_i \rVert = 0$ per l'@eq:svd-images-orthogonal, e $A$ non sarebbe invertibile. Quindi ogni $\sigma_i > 0$, e i vettori $\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$ sono $n$ vettori ortonormali per l'@eq:svd-images-orthogonal, una base di $\mathbb{R}^n$.

Un versore è $\mathbf{x} = y_1\mathbf{v}_1 + \dots + y_n\mathbf{v}_n$ con $y_1^2 + \dots + y_n^2 = 1$, per la @prop:orth-parseval. La sua immagine è
$$ A\mathbf{x} = y_1\sigma_1\mathbf{u}_1 + \dots + y_n\sigma_n\mathbf{u}_n , $$
con coordinate $z_i = \sigma_iy_i$ nella base dei $\mathbf{u}_i$. Allora $\sum z_i^2/\sigma_i^2 = \sum y_i^2 = 1$. Viceversa, un punto con coordinate $z_i$ sull'ellissoide è l'immagine del versore con $y_i = z_i/\sigma_i$.
:::

::: lean prop:ellipse
:::

La proposizione vale in ogni dimensione. La @fig:svd-sphere-3d la rappresenta in $\mathbb{R}^3$: tre versori perpendicolari sulla sfera vanno sui tre assi di un ellissoide. Per una matrice non invertibile, alcuni $\sigma_i$ sono 0, e l'ellissoide è piatto in quelle direzioni: la sfera va in un'ellisse piena, in un segmento o in un punto.

::: figure fig:svd-sphere-3d {fig=a1-svd-sphere-3d width=0.95}
Una matrice $A$ di dimensioni $3 \times 3$ con valori singolari $2.2$, $1.3$ e $0.5$. (a) La sfera unitaria con gli autovettori $\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3$. (b) La sua immagine, un ellissoide con semiassi $\sigma_1\mathbf{u}_1, \sigma_2\mathbf{u}_2, \sigma_3\mathbf{u}_3$. Le linee sul retro sono più chiare.
:::

::: pitfall pit:svd-not-eigenvalues
I valori singolari non sono i valori assoluti degli autovalori. La matrice $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ ha autovalori 3 e 5, ma i valori singolari sono $3\sqrt5 \approx 6.71$ e $\sqrt5 \approx 2.24$. Gli autovalori descrivono le direzioni che una matrice quadrata conserva, i valori singolari quelle in cui dilata di più e di meno. Per una matrice simmetrica i valori singolari sono i valori assoluti $\lvert \lambda_i \rvert$ degli autovalori, come mostra l'@exr:svd-symmetric.
:::

::: check chk:svd-circle
1. Trova i valori singolari di $\begin{bmatrix} 0 & 2 \\ 3 & 0 \end{bmatrix}$ e i versori $\mathbf{x}$ per i quali $\lVert A\mathbf{x} \rVert$ è massimo.
2. Trova i valori singolari della riga $\begin{bmatrix} 3 & 4 \end{bmatrix}$.
3. I valori singolari di una matrice invertibile $2 \times 2$ sono 4 e 1. Qual è l'area dell'immagine del disco unitario?
:::
