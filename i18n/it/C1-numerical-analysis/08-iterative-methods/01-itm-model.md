---
title: Il problema modello
source: content/C1-numerical-analysis/08-iterative-methods/01-itm-model.md
source_hash: "7b7dcaef"
translator: agent
reviewed_by: ""
---

Prendi un filo di lunghezza 1, fissato alle due estremità, soggetto a un carico $f(x)$. Il suo spostamento $u$ risolve $-u'' = f$ su $(0, 1)$ con $u(0) = u(1) = 0$. Prendi $m$ punti $x_j = jh$ all'interno dell'intervallo, con $h = 1/(m + 1)$, e sostituisci $u''(x_j)$ con la seconda differenza centrale del Capitolo 6. Le incognite $u_j \approx u(x_j)$ risolvono allora le $m$ equazioni
$$ \frac{-u_{j - 1} + 2 u_j - u_{j + 1}}{h^{2}} = f(x_j) , \qquad j = 1, \dots, m , \qquad u_0 = u_{m + 1} = 0 . $$ {#eq:itm-1d}
Per la @prop:qdr-central-error le equazioni sono accurate all'ordine $h^{2}$. In una dimensione l'algoritmo di Thomas del Capitolo 7 le risolve in $8m$ flop; in due e tre dimensioni i sistemi sono molto più difficili.

## Il laplaciano discreto

Sul quadrato unità, l'equazione di Poisson $-\Delta u = -u_{xx} - u_{yy} = f$ con $u = 0$ sul bordo descrive una membrana soggetta a un carico, oppure la temperatura stazionaria di una piastra riscaldata. Usa i punti della griglia $(jh, ih)$ con $1 \le i, j \le m$, e la differenza centrale in ogni direzione.

::: definition def:itm-discrete-laplacian (Laplaciano discreto)
Sia $m \ge 1$ e $h = 1/(m + 1)$. Il **laplaciano discreto** unidimensionale è la matrice $m \times m$
$$ A_1 = \frac{1}{h^{2}} \begin{pmatrix} 2 & -1 & & \\ -1 & 2 & \ddots & \\ & \ddots & \ddots & -1 \\ & & -1 & 2 \end{pmatrix} . $$
Il laplaciano discreto bidimensionale è la matrice $A_2$ di ordine $n = m^{2}$ che associa ai valori della griglia $u_{ij}$, $1 \le i, j \le m$,
$$ (A_2 u)_{ij} = \frac{4 u_{ij} - u_{i - 1, j} - u_{i + 1, j} - u_{i, j - 1} - u_{i, j + 1}}{h^{2}} , $$ {#eq:itm-five-point}
dove $u_{ij} = 0$ quando $i$ o $j$ è 0 oppure $m + 1$. Il sistema $A_2 u = f$, con $f_{ij} = f(jh, ih)$, è il [problema modello]{.idx} di questo capitolo.
:::

::: lean def:itm-discrete-laplacian
:::

La formula @eq:itm-five-point è lo [schema a cinque punti]{.idx}: il peso 4 nel punto e $-1$ nei quattro vicini. Se numeriamo le incognite riga per riga, con $u_{ij}$ nella posizione $(i - 1) m + j$, allora $A_2$ è tridiagonale a blocchi:
$$ A_2 = \frac{1}{h^{2}} \begin{pmatrix} T & -I & & \\ -I & T & \ddots & \\ & \ddots & \ddots & -I \\ & & -I & T \end{pmatrix} , \qquad T = \begin{pmatrix} 4 & -1 & & \\ -1 & 4 & \ddots & \\ & \ddots & \ddots & -1 \\ & & -1 & 4 \end{pmatrix} , $$
con $m$ blocchi di ordine $m$. La @fig:itm-laplacian mostra lo schema a cinque punti e la struttura della matrice per $m = 4$. Nel linguaggio del Capitolo 7, $A_2$ è una matrice a banda con ampiezze di banda $p = q = m$, e ha al massimo cinque elementi non nulli per riga.

::: figure fig:itm-laplacian {fig=c1-itm-laplacian width=0.85}
(a) Lo schema a cinque punti dell'@eq:itm-five-point. (b) La posizione degli elementi non nulli di $h^{2} A_2$ per $m = 4$, numerati riga per riga: la diagonale (in colore) vale 4, gli altri elementi contrassegnati valgono $-1$, e le linee separano i blocchi $4 \times 4$.
:::

Un metodo iterativo non ha bisogno della matrice come array. Ha bisogno di una funzione che calcoli $y = A_2 x$. Il metodo Go `Apply` del tipo `Grid` legge i vicini direttamente dalla griglia:

```go file=examples/C1/iterative/iterative.go region=laplacian-2d
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        k := i*m + j
        v := 4 * x[k]
        if i > 0 {
            v -= x[k-m] // the neighbour below
        }
        if i < m-1 {
            v -= x[k+m] // the neighbour above
        }
        if j > 0 {
            v -= x[k-1] // the neighbour on the left
        }
        if j < m-1 {
            v -= x[k+1] // the neighbour on the right
        }
        y[k] = s * v
    }
}
```

Esempio: per $m = 1{,}000$ il problema modello ha $n = 10^{6}$ incognite, e un prodotto costa circa $6n = 6 \cdot 10^{6}$ flop e nessuna memoria oltre i due vettori.

Un caso contrario: la matrice $\frac{1}{h^{2}} \operatorname{tridiag}(-1, 2, -1)$ con $-1$ aggiunto nei due angoli, che appartiene a un filo periodico, non è un laplaciano discreto nel senso della @def:itm-discrete-laplacian. È singolare: ogni riga ha somma 0, quindi il vettore con tutte le componenti uguali a 1 appartiene al suo nucleo.

## Autovalori e autovettori

::: proposition prop:itm-laplacian-eigen (Autovalori del laplaciano discreto)
Sia $h = 1/(m + 1)$.

1. Per $k = 1, \dots, m$ il vettore $v_k$ con componenti $(v_k)_j = \sin(jk\pi h)$ è un autovettore di $A_1$ con autovalore $\lambda_k = \frac{4}{h^{2}} \sin^{2} \frac{k\pi h}{2}$. Questi sono tutti gli autovalori, e $0 < \lambda_1 < \dots < \lambda_m$.
2. Per $1 \le k, l \le m$ la funzione della griglia $v_{kl}$ con valori $\sin(jk\pi h) \sin(il\pi h)$ è un autovettore di $A_2$ con autovalore $\lambda_k + \lambda_l$. Questi sono tutti gli autovalori di $A_2$.
3. $A_1$ e $A_2$ sono simmetriche definite positive, ed entrambe hanno numero di condizionamento $\kappa_2 = \cot^{2} \frac{\pi h}{2}$, quindi $\kappa_2 \approx \frac{4}{\pi^{2} h^{2}}$ per $h \to 0$.
:::

::: proof
1. Poni $\theta = k\pi h$. L'identità $\sin((j - 1)\theta) + \sin((j + 1)\theta) = 2 \sin(j\theta) \cos\theta$ dà
$$ -\sin((j - 1)\theta) + 2 \sin(j\theta) - \sin((j + 1)\theta) = (2 - 2\cos\theta) \sin(j\theta) = 4 \sin^{2} \tfrac{\theta}{2} \, \sin(j\theta) . $$
Per $j = 1$ il primo termine è $\sin 0 = 0$, e per $j = m$ l'ultimo termine è $\sin((m + 1)k\pi h) = \sin(k\pi) = 0$. Quindi l'identità è la riga $j$ di $h^{2} A_1 v_k = 4 \sin^{2}(\theta/2) v_k$ per ogni $j$, comprese la prima e l'ultima riga, dove $A_1$ ha solo due elementi. Il vettore $v_k$ non è nullo, poiché $(v_k)_1 = \sin(k\pi h) > 0$. Gli angoli $k\pi h/2$ appartengono a $(0, \pi/2)$, dove $\sin^{2}$ è crescente, quindi gli $m$ autovalori sono distinti e positivi, e sono tutti gli autovalori della matrice $m \times m$ $A_1$.

2. La formula a cinque punti è la somma della formula unidimensionale in $j$ (lungo una riga della griglia) e in $i$ (lungo una colonna): $(A_2 u)_{ij} = h^{-2}(2u_{ij} - u_{i, j - 1} - u_{i, j + 1}) + h^{-2}(2u_{ij} - u_{i - 1, j} - u_{i + 1, j})$. Per $u = v_{kl}$ la prima parte è $\lambda_k v_{kl}$ per la parte 1 applicata in $j$ con $i$ fisso, e la seconda è $\lambda_l v_{kl}$. I $m^{2}$ vettori $v_{kl}$ sono ortogonali, perché i $v_k$ sono autovettori della matrice simmetrica $A_1$ relativi ad autovalori distinti, e $v_{kl}$ è il prodotto di $v_k$ in $j$ e $v_l$ in $i$. Quindi formano una base di $\mathbb{R}^{n}$, e non ci sono altri autovalori.

3. Entrambe le matrici sono simmetriche con autovalori positivi, quindi sono definite positive, e $\kappa_2$ è il rapporto tra l'autovalore massimo e quello minimo. Per $A_1$ questo vale $\sin^{2}(m\pi h/2) / \sin^{2}(\pi h/2)$. Poiché $m\pi h/2 = \pi/2 - \pi h/2$, il numeratore è $\cos^{2}(\pi h/2)$, e il rapporto è $\cot^{2}(\pi h/2)$. Per $A_2$ il rapporto è $2\lambda_m / 2\lambda_1$, lo stesso numero. Infine $\cot x \approx 1/x$ per $x$ piccolo.
:::

::: lean prop:itm-laplacian-eigen
:::

La @fig:itm-eigenvectors mostra tre autovettori per $m = 7$. Nel linguaggio del Capitolo 5, gli autovettori sono le onde sinusoidali discrete, e l'indice $k$ è una frequenza.

::: figure fig:itm-eigenvectors {fig=c1-itm-eigenvectors width=0.95}
Gli autovettori $v_1$, $v_2$ e $v_7$ di $A_1$ per $m = 7$, $h = 1/8$: i valori sulla griglia (in colore) stanno sulle curve $\sin(k\pi x)$, e i cerchi vuoti sono i valori 0 al bordo. Sotto ogni riquadro c'è $\lambda_k h^{2} = 4 \sin^{2}(k\pi/16)$. Il vettore liscio ha l'autovalore più piccolo, e quello che va a zigzag da un punto all'altro ha il più grande.
:::

Esempio: per la griglia di apertura, $m = 64$ e $h = 1/65$. L'autovalore più piccolo di $A_2$ è $\frac{8}{h^{2}} \sin^{2} \frac{\pi h}{2} \approx 2\pi^{2} \approx 19.7$, quello più grande è circa $8/h^{2} \approx 33{,}800$, e $\kappa_2 = \cot^{2}(\pi/130) \approx 1{,}712$. Per $m = 1{,}000$, $\kappa_2 \approx 4 \cdot 10^{5}$. Il numero di condizionamento cresce come $h^{-2}$: dimezzando $h$ lo si moltiplica per 4.

::: pitfall pit:itm-not-near-singular
Un numero di condizionamento grande non significa che $A_2$ sia quasi singolare. L'autovalore più piccolo tende a $2\pi^{2}$, non a 0. La crescita di $\kappa$ dipende dall'autovalore più grande $8/h^{2}$, che appartiene ai vettori a zigzag che per l'equazione differenziale non hanno importanza. Questi autovalori fissano però la velocità delle semplici iterazioni che seguono.
:::

## Perché non l'eliminazione?

La fattorizzazione di Cholesky a banda costa circa $n p^{2}$ flop per l'ampiezza di banda $p$, e il fattore riempie la banda (@prop:dls-band-lu, @fig:dls-laplacian-fill). In due dimensioni $p = m = n^{1/2}$: il fattore ha $n^{3/2}$ elementi e costa $n^{2}$ flop, il che per $m = 1{,}000$ significa 8 gigabyte e $10^{12}$ flop. In tre dimensioni l'ampiezza di banda è $m^{2} = n^{2/3}$, il fattore ha $n^{5/3}$ elementi e costa $n^{7/3}$ flop. Ordini migliori riducono il riempimento, ma non lo eliminano.

Un metodo iterativo conserva pochi vettori di lunghezza $n$ e compie circa $10n$ flop per passo. Il resto di questo capitolo riguarda il numero di passi.

::: check chk:itm-model
1. Quante incognite e quanti elementi non nulli ha $A_2$ per $m = 100$?
2. Per $m = 1$, cosa sono $A_1$ e $A_2$, e quali sono i loro autovalori?
3. Di quale fattore cresce all'incirca $\kappa_2(A_2)$ quando $h$ si divide per 10?
:::
