---
title: La decomposizione ai valori singolari
source: content/A1-linear-algebra/13-svd/index.md
source_hash: "e3c262f9"
translator: agent
reviewed_by: ""
---

Il Capitolo 12 ha mostrato che una matrice simmetrica dilata il piano lungo due direzioni perpendicolari. La maggior parte delle matrici non è simmetrica e molte non sono nemmeno quadrate. Prendiamo $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$. I suoi autovettori $(0, 1)$ e $(1, -2)$ non sono perpendicolari, quindi il teorema spettrale non si applica. Tuttavia $A$ trasforma comunque la circonferenza goniometrica in un'ellisse, e un'ellisse ha due assi perpendicolari. La @fig:svd-opening mostra come $A$ ci arriva in tre passi: ruota il piano, lo dilata lungo i due assi e lo ruota di nuovo.

::: figure fig:svd-opening {fig=a1-svd-opening width=0.95}
La matrice $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ in tre passi, applicata alla circonferenza goniometrica e ai due vettori perpendicolari $\mathbf{v}_1 = (1, 1)/\sqrt2$ (rosso) e $\mathbf{v}_2 = (-1, 1)/\sqrt2$ (nero). (a) La circonferenza. (b) La rotazione $V^{\mathsf T}$ porta $\mathbf{v}_1$ e $\mathbf{v}_2$ sugli assi. (c) La dilatazione $\Sigma$ moltiplica il primo asse per $3\sqrt5$ e il secondo per $\sqrt5$. (d) La rotazione $U$ colloca gli assi dell'ellisse. I pannelli (a) e (b) sono disegnati in scala maggiore rispetto a (c) e (d).
:::

I tre passi sono i fattori della decomposizione ai valori singolari $A = U\Sigma V^{\mathsf T}$. I fattori esterni $U$ e $V$ sono matrici ortogonali e il fattore centrale $\Sigma$ è diagonale con elementi $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$, i valori singolari. Ogni matrice reale ammette una tale scomposizione, di ogni dimensione e di ogni rango. Questo è il teorema principale del capitolo e segue dal teorema spettrale applicato alla matrice simmetrica $A^{\mathsf T}A$.

I valori singolari rispondono a molte domande su una matrice. Il loro numero indica il rango e i vettori singolari sono basi ortonormali dei quattro sottospazi fondamentali del Capitolo 5. Il valore singolare massimo è la massima dilatazione, la norma della matrice. Il rapporto tra il valore massimo e il valore minimo dice quante cifre può perdere un calcolo. La pseudoinversa $A^{+}$ inverte $A$ per quanto è possibile e dà la soluzione ai minimi quadrati di minima norma di ogni sistema. I primi $k$ termini della decomposizione danno la matrice di rango $k$ più vicina, e il capitolo si conclude con questo risultato applicato a un'immagine in scala di grigi memorizzata come matrice.

## Obiettivi

Dopo questo capitolo saprai:

- spiegare perché ogni matrice trasforma la circonferenza goniometrica (o la sfera) in un'ellisse (o in un ellissoide) e determinarne gli assi;
- calcolare a mano la decomposizione ai valori singolari di matrici piccole, nella forma completa e in quella ridotta;
- leggere il rango, le basi dei quattro sottospazi fondamentali e le componenti di rango uno dalla decomposizione;
- calcolare la norma spettrale, la norma di Frobenius e il numero di condizionamento dai valori singolari, e usarli per stimare l'errore di una soluzione;
- determinare la pseudoinversa e usarla per la soluzione ai minimi quadrati di minima norma;
- enunciare e dimostrare il teorema di Eckart-Young e usarlo per comprimere un'immagine;
- calcolare la decomposizione in Go con il metodo di Jacobi unilaterale e spiegare perché evita la matrice $A^{\mathsf T}A$.

## Prerequisiti

Ti servono la [[transpose|trasposta]], il [[rank-of-matrix|rango]] e i quattro sottospazi fondamentali dei Capitoli 3 e 5: lo [[column-space|spazio delle colonne]], lo [[null-space|spazio nullo]], lo [[row-space|spazio delle righe]] e lo [[left-null-space|spazio nullo sinistro]]. Dal Capitolo 8 ti servono gli [[eigenvalue|autovalori]] e gli [[eigenvector|autovettori]], e dal Capitolo 10 le [[orthonormal-basis|basi ortonormali]], le [[orthogonal-matrix|matrici ortogonali]] e la [[orthogonal-projection|proiezione ortogonale]] con la sua proprietà di migliore approssimazione. Il Capitolo 12 dà lo strumento principale, il [[spectral-decomposition|teorema spettrale]], con il [[rayleigh-quotient|quoziente di Rayleigh]] e il fatto che $A^{\mathsf T}A$ è [[positive-semidefinite|semidefinita positiva]]. La @sec:pseudoinverse usa le soluzioni ai minimi quadrati, trattate nel Capitolo 11; la sezione richiama ciò che serve.
