---
title: Componenti principali
source: content/A1-linear-algebra/14-data-pca/03-principal-components.md
source_hash: "bc52461b"
translator: agent
reviewed_by: ""
---

Una caratteristica è una direzione in $\mathbb{R}^d$, una colonna della matrice identità. Qualsiasi versore $\mathbf{w}$ dà una nuova caratteristica, una combinazione delle vecchie: il campione $i$ prende il numero $(\mathbf{x}_i - \mathbf{m}) \cdot \mathbf{w}$. Questo numero è la lunghezza con segno della proiezione del punto centrato sulla retta di $\mathbf{w}$. Per i dati iris, $\mathbf{w} = (0, 0, 1, 1)/\sqrt2$ combina la lunghezza del petalo e la larghezza del petalo in un solo numero, una specie di grandezza del petalo.

Gli $N$ nuovi numeri formano il vettore $X_c\mathbf{w}$. I suoi elementi hanno somma 0, poiché $\mathbf{1}^{\mathsf T}X_c\mathbf{w} = 0$. Quindi la loro media è 0 e per l'@eq:pca-variance la loro varianza è
$$ \frac{\lVert X_c\mathbf{w} \rVert^2}{N - 1} = \mathbf{w}^{\mathsf T}S\mathbf{w} . $$ {#eq:pca-variance-direction}
È il numero che compare nella dimostrazione del @thm:covariance-psd. La forma quadratica di $S$ dà la varianza dei dati lungo ogni direzione. Per i cinque punti e $\mathbf{w} = (\cos\theta, \sin\theta)$,
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = 5\cos^2\theta + 8\cos\theta\sin\theta + 5\sin^2\theta = 5 + 4\sin 2\theta . $$
È massima, 9, per $\theta = 45°$, e minima, 1, per $\theta = 135°$. La @fig:variance-direction la disegna.

::: figure fig:variance-direction {fig=a1-variance-direction width=0.85}
(a) I cinque punti centrati e, per ogni direzione $\mathbf{w} = (\cos\theta, \sin\theta)$, un punto alla distanza $\mathbf{w}^{\mathsf T}S\mathbf{w}/3$ dall'origine nelle direzioni $\pm\mathbf{w}$. La curva ha la forma di un'arachide. Raggiunge la distanza maggiore lungo $(1, 1)$, dove la varianza è 9, e la minore lungo $(-1, 1)$, dove è 1. (b) La varianza $5 + 4\sin 2\theta$ in funzione di $\theta$ da $0°$ a $180°$.
:::

La direzione di varianza massima è quella lungo la quale i punti differiscono di più. Per trovarla, rendiamo massima $\mathbf{w}^{\mathsf T}S\mathbf{w}$ sui versori. È il problema di Rayleigh del Capitolo 12, e il @thm:rayleigh lo risolve: il massimo è il più grande autovalore di $S$, in un autovettore. Gli altri autovettori risolvono lo stesso problema con condizioni aggiuntive.

::: theorem thm:pca-variance (Varianza lungo una direzione)
Sia $S$ la matrice di covarianza di una matrice dei dati, con autovalori $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_d \ge 0$ e autovettori ortonormali $\mathbf{w}_1, \dots, \mathbf{w}_d$. La varianza dei dati lungo un versore $\mathbf{w}$ è $\mathbf{w}^{\mathsf T}S\mathbf{w}$ e

1. il suo valore massimo su tutti i versori è $\lambda_1$, raggiunto in $\mathbf{w} = \mathbf{w}_1$;
2. per $k = 2, \dots, d$, il suo valore massimo sui versori perpendicolari a $\mathbf{w}_1, \dots, \mathbf{w}_{k-1}$ è $\lambda_k$, raggiunto in $\mathbf{w} = \mathbf{w}_k$.
:::

::: proof
La prima frase è l'@eq:pca-variance-direction. Per il @thm:covariance-psd e il teorema spettrale, gli autovalori sono reali e almeno 0, e $S = W\Lambda W^{\mathsf T}$ con la matrice ortogonale $W = [\mathbf{w}_1 \cdots \mathbf{w}_d]$. Sia $\mathbf{y} = W^{\mathsf T}\mathbf{w}$, quindi $y_j = \mathbf{w}_j \cdot \mathbf{w}$. Per il @cor:principal-axes,
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = \lambda_1y_1^2 + \dots + \lambda_dy_d^2 , $$
e $y_1^2 + \dots + y_d^2 = \lVert \mathbf{w} \rVert^2 = 1$ perché $W^{\mathsf T}$ conserva le lunghezze. Se $\mathbf{w}$ è perpendicolare a $\mathbf{w}_1, \dots, \mathbf{w}_{k-1}$, allora $y_1 = \dots = y_{k-1} = 0$ e
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = \lambda_ky_k^2 + \dots + \lambda_dy_d^2 \le \lambda_k(y_k^2 + \dots + y_d^2) = \lambda_k . $$
In $\mathbf{w} = \mathbf{w}_k$ il vettore $\mathbf{y}$ è $\mathbf{e}_k$ e il valore è $\lambda_k$. Per $k = 1$ non c'è nessuna condizione aggiuntiva, ed è il punto 1.
:::

::: lean thm:pca-variance
:::

::: definition def:principal-direction (Direzioni principali)
Sia $S$ la matrice di covarianza di una matrice dei dati, con autovalori $\lambda_1 \ge \dots \ge \lambda_d$ e autovettori ortonormali $\mathbf{w}_1, \dots, \mathbf{w}_d$. Il vettore $\mathbf{w}_k$ è la **direzione principale** numero $k$ dei dati, e $\lambda_k$ è la varianza lungo quella direzione.
:::

Molti libri chiamano $\mathbf{w}_k$ la $k$-esima componente principale. Altri danno questo nome alla nuova caratteristica della definizione successiva; per questo motivo evitiamo il nome. Quando gli autovalori sono distinti, ogni $\mathbf{w}_k$ è unico a meno del segno. Quando due autovalori sono uguali, qualsiasi base ortonormale del loro autospazio va bene, e le direzioni non sono uniche.

::: definition def:principal-score (Punteggi)
Siano $\mathbf{w}_1, \dots, \mathbf{w}_d$ le direzioni principali di una matrice dei dati $X$ con media $\mathbf{m}$. Il **punteggio** del campione $i$ sulla direzione $k$ è $z_{ik} = (\mathbf{x}_i - \mathbf{m}) \cdot \mathbf{w}_k$. Il vettore dei punteggi sulla direzione $k$ è $\mathbf{z}_k = X_c\mathbf{w}_k$, e la matrice di tutti i punteggi è $Z = X_cW$.
:::

I punteggi sono le coordinate dei punti centrati nella base ortonormale $\mathbf{w}_1, \dots, \mathbf{w}_d$. Poiché $W$ è ortogonale, $X_c = ZW^{\mathsf T}$, e ogni punto centrato è $\mathbf{x}_i - \mathbf{m} = z_{i1}\mathbf{w}_1 + \dots + z_{id}\mathbf{w}_d$. I nuovi assi hanno una proprietà in più: i punteggi su due assi diversi hanno covarianza 0. Infatti le colonne dei punteggi hanno somma 0, e la loro matrice di covarianza è
$$ \frac{1}{N - 1}Z^{\mathsf T}Z = W^{\mathsf T}\Bigl(\frac{1}{N - 1}X_c^{\mathsf T}X_c\Bigr)W = W^{\mathsf T}SW = \Lambda . $$ {#eq:pca-scores-uncorrelated}
Negli assi vecchi, le caratteristiche si sovrappongono: la lunghezza del petalo e la lunghezza del sepalo di un fiore raccontano in parte la stessa cosa. Negli assi nuovi, nessun punteggio ripete in modo lineare una parte di un altro. L'@exr:pca-uncorrelated mostra che, per autovalori distinti, solo le direzioni principali hanno questa proprietà.

::: example ex:pca-five-directions
Per i cinque punti, $S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$ ha autovalori 9 e 1, con $\mathbf{w}_1 = (1, 1)/\sqrt2$ e $\mathbf{w}_2 = (-1, 1)/\sqrt2$. Le righe di $X_c$ sono $(-3, -3)$, $(-1, -1)$, $(0, 0)$, $(1, 3)$, $(3, 1)$, quindi
$$ \mathbf{z}_1 = \tfrac{1}{\sqrt2}(-6, -2, 0, 4, 4), \qquad \mathbf{z}_2 = \tfrac{1}{\sqrt2}(0, 0, 0, 2, -2) . $$
Verifica: $\lVert \mathbf{z}_1 \rVert^2/4 = 72/8 = 9$ e $\lVert \mathbf{z}_2 \rVert^2/4 = 8/8 = 1$, i due autovalori, e $\mathbf{z}_1 \cdot \mathbf{z}_2 = 0$.
:::

La @fig:projection-scores mostra i punteggi come lunghezze. Il punteggio $z_{i1}$ è la distanza con segno dalla media al piede della perpendicolare dal punto $i$ alla retta di $\mathbf{w}_1$. Il secondo punteggio $z_{i2}$ è la lunghezza di quella perpendicolare, con un segno. Per il teorema di Pitagora, $z_{i1}^2 + z_{i2}^2 = \lVert \mathbf{x}_i - \mathbf{m} \rVert^2$. Questa scomposizione ritorna nella @sec:best-subspace.

::: figure fig:projection-scores {fig=a1-projection-scores width=0.7}
I cinque punti centrati e la retta di $\mathbf{w}_1 = (1, 1)/\sqrt2$. Ogni punto è unito alla sua proiezione sulla retta. Le proiezioni si trovano nelle posizioni date dai primi punteggi $-3\sqrt2$, $-\sqrt2$, $0$, $2\sqrt2$, $2\sqrt2$, e le lunghezze dei segmenti sono i valori assoluti $0$, $0$, $0$, $\sqrt2$, $\sqrt2$ dei secondi punteggi.
:::

## Quanto spiega ciascuna direzione

Poiché $W$ è ortogonale, $\operatorname{tr}\Lambda = \operatorname{tr}(W^{\mathsf T}SW) = \operatorname{tr} S$ (@exr:pca-trace). Quindi la somma degli autovalori è la varianza totale: i nuovi assi si dividono lo stesso totale, in parti decrescenti.

::: definition def:explained-variance (Varianza spiegata)
Siano $\lambda_1 \ge \dots \ge \lambda_d$ gli autovalori della matrice di covarianza $S$, con $\operatorname{tr} S > 0$. La **varianza spiegata** della direzione $k$ è $\lambda_k$, e la sua quota del totale è $\lambda_k/(\lambda_1 + \dots + \lambda_d)$. Le prime $k$ direzioni spiegano la quota $(\lambda_1 + \dots + \lambda_k)/\operatorname{tr} S$.
:::

Per i cinque punti la prima direzione spiega $9/10 = 90\%$ della varianza totale. Se sostituisci ogni punto con la sua proiezione sulla retta di $\mathbf{w}_1$, tieni un numero per ogni punto al posto di due, e conservi il 90% della varianza. I dati in molte dimensioni spesso si comportano allo stesso modo: poche direzioni spiegano la maggior parte della varianza, e i punteggi su queste direzioni sono un breve riassunto di ogni campione. Una regola comune tiene il più piccolo $k$ la cui quota raggiunge un livello prefissato, come il 90% o il 95%. Un'altra regola disegna le quote in funzione di $k$ e si ferma dove la curva diventa piatta. La @sec:iris applica entrambe.

::: pitfall pit:pca-sign
Un programma può restituire $-\mathbf{w}_k$ al posto di $\mathbf{w}_k$, e allora tutti i punteggi sulla direzione $k$ cambiano segno. Entrambe le risposte sono corrette. Se confronti i risultati di due programmi, o di un programma su due versioni dei dati, stabilisci prima una regola per i segni. Il pacchetto Go di questo capitolo rende positivo l'elemento più grande in valore assoluto di ogni $\mathbf{w}_k$.
:::

::: check chk:pca-principal
1. Una matrice di covarianza è $\begin{bmatrix} 3 & 0 \\ 0 & 7 \end{bmatrix}$. Dai le direzioni principali, le varianze lungo di esse e la quota della prima.
2. Per i cinque punti, trova la varianza lungo $\mathbf{w} = (1, 0)$ e lungo $\mathbf{w} = (3, 4)/5$, e confrontale con 9.
3. Una matrice di covarianza di dimensione $3 \times 3$ ha autovalori 5, 3 e 2. Quale quota spiegano le prime due direzioni?
:::
