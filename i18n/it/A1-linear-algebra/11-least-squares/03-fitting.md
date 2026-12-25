---
title: Adattare rette e curve ai dati
source: content/A1-linear-algebra/11-least-squares/03-fitting.md
source_hash: "321fcc6a"
translator: agent
reviewed_by: ""
---

Una molla si allunga quando ci si appende dei pesi. Appendiamo 0, 1, 2 e 3 unità di peso e leggiamo le lunghezze 1, 2, 2 e 4. La legge di Hooke dice che la lunghezza è $c + dt$ per il peso $t$, ma le letture contengono errori e nessuna retta passa per tutti e quattro i punti. Vogliamo la retta che va meglio d'accordo con i dati. Questo è il problema dell'@eq:lsq-four-points, e la sua soluzione è la retta $y = 0.9 + 0.9t$ dell'@ex:lsq-normal-line. In questa sezione adattiamo ai dati rette, polinomi, circonferenze e orbite, tutti nello stesso modo.

## La retta di regressione

::: definition def:regression-line (Retta di regressione)
Siano $(t_1, y_1), \dots, (t_m, y_m)$ punti del piano, con i $t_i$ non tutti uguali. La **retta di regressione** dei punti è la retta $y = \hat c + \hat d\,t$ per cui $(\hat c, \hat d)$ è la soluzione ai minimi quadrati del sistema $c + d\,t_i = y_i$ per $i = 1, \dots, m$.
:::

La matrice del sistema ha per colonne $\mathbf{1} = (1, \dots, 1)$ e $\mathbf{t} = (t_1, \dots, t_m)$. Sono indipendenti perché i $t_i$ non sono tutti uguali, quindi per il @thm:least-squares-unique la retta di regressione è unica. La sua pendenza e la sua intercetta hanno una formula breve con le medie $\bar t = (t_1 + \dots + t_m)/m$ e $\bar y = (y_1 + \dots + y_m)/m$.

::: proposition prop:regression-line (Formule per la retta di regressione)
La retta di regressione dei punti $(t_1, y_1), \dots, (t_m, y_m)$ passa per il punto delle medie $(\bar t, \bar y)$, e la sua pendenza è
$$ \hat d = \frac{\sum_{i=1}^{m} (t_i - \bar t)(y_i - \bar y)}{\sum_{i=1}^{m} (t_i - \bar t)^2}, \qquad \hat c = \bar y - \hat d\,\bar t . $$ {#eq:lsq-regression-line}
I residui $r_i = y_i - \hat c - \hat d\,t_i$ hanno somma $0$.
:::

::: proof
Le equazioni normali dicono $\mathbf{1} \cdot \mathbf{r} = 0$ e $\mathbf{t} \cdot \mathbf{r} = 0$ per il residuo $\mathbf{r}$. La prima dice che i residui hanno somma 0. È $\sum y_i - m\hat c - \hat d \sum t_i = 0$, e dividendo per $m$ si ottiene $\hat c + \hat d\,\bar t = \bar y$. Quindi la retta passa per $(\bar t, \bar y)$. Sottraiamo $\bar t$ volte la prima equazione dalla seconda per ottenere $\sum (t_i - \bar t)\,r_i = 0$. Con $\hat c = \bar y - \hat d\,\bar t$, il residuo è $r_i = (y_i - \bar y) - \hat d\,(t_i - \bar t)$, quindi
$$ \sum_{i=1}^{m} (t_i - \bar t)(y_i - \bar y) - \hat d \sum_{i=1}^{m} (t_i - \bar t)^2 = 0 . $$
La seconda somma è positiva perché i $t_i$ non sono tutti uguali a $\bar t$, e dividendo per essa si ottiene $\hat d$.
:::

::: lean prop:regression-line
:::

::: example ex:lsq-regression (La molla)
Per i punti $(0, 1)$, $(1, 2)$, $(2, 2)$ e $(3, 4)$, le medie sono $\bar t = 1.5$ e $\bar y = 2.25$. Gli scarti $t_i - \bar t$ sono $-1.5, -0.5, 0.5, 1.5$, e gli scarti $y_i - \bar y$ sono $-1.25, -0.25, -0.25, 1.75$. Quindi
$$ \hat d = \frac{1.875 + 0.125 - 0.125 + 2.625}{2.25 + 0.25 + 0.25 + 2.25} = \frac{4.5}{5} = 0.9, \qquad \hat c = 2.25 - 0.9 \cdot 1.5 = 0.9 . $$
I residui sono $0.1$, $0.2$, $-0.7$ e $0.4$. La loro somma è 0, e la somma dei loro quadrati è $0.70$. La @fig:regression-line disegna la retta e i residui.
:::

::: figure fig:regression-line {fig=a1-regression-line width=0.7}
La retta di regressione $y = 0.9 + 0.9t$ dei quattro punti $(0, 1)$, $(1, 2)$, $(2, 2)$ e $(3, 4)$. I segmenti verticali sono i residui $0.1$, $0.2$, $-0.7$ e $0.4$. La retta passa per il punto delle medie $(\bar t, \bar y) = (1.5, 2.25)$.
:::

Il nome «minimi quadrati» si può disegnare. Disegna un quadrato su ogni residuo, con il residuo come lato. Il quadrato della lunghezza, $\lVert \mathbf{r} \rVert^2$, è l'area totale dei quadrati, e la retta di regressione rende quest'area minima. Qualsiasi altra retta ha un'area maggiore, come mostra la @fig:residuals-squares per la retta $y = 1 + 0.8t$, i cui residui sono $0$, $0.2$, $-0.6$ e $0.6$.

::: figure fig:residuals-squares {fig=a1-residuals-squares width=0.95}
I quadrati sui residui. A sinistra: la retta di regressione, area totale $0.70$. A destra: la retta $y = 1 + 0.8t$, area totale $0.76$. Nessuna retta ha un'area totale minore della retta di regressione.
:::

::: example ex:lsq-regression-nonexample (Punti uno sopra l'altro)
Se tutti i $t_i$ sono uguali, diciamo $t_i = 2$, allora le colonne $\mathbf{1}$ e $\mathbf{t} = 2\cdot\mathbf{1}$ sono dipendenti. Ogni retta per il punto $(2, \bar y)$ è una soluzione ai minimi quadrati, poiché il suo valore in $t = 2$ è $\bar y$, e la media è il miglior valore singolo, per l'@ex:lsq-mean. Quindi non esiste un'unica retta di regressione. I dati non contengono informazioni sulla pendenza.
:::

## Polinomi

Una retta può non andare bene per i dati. Un modello $y = c_0 + c_1 t + \dots + c_d t^d$ con $d + 1$ coefficienti incogniti è comunque lineare nelle incognite, benché non sia lineare in $t$. Ogni punto dà un'equazione $c_0 + c_1 t_i + \dots + c_d t_i^d = y_i$, e la matrice del sistema ha le righe $(1, t_i, t_i^2, \dots, t_i^d)$. Questa è una [matrice di Vandermonde]{.idx}.

::: proposition prop:lsq-vandermonde (L'approssimazione polinomiale è unica)
Se almeno $d + 1$ dei numeri $t_1, \dots, t_m$ sono distinti, la matrice $m \times (d + 1)$ con righe $(1, t_i, \dots, t_i^d)$ ha colonne indipendenti. Esiste allora esattamente un polinomio di grado al massimo $d$ che approssima i punti $(t_i, y_i)$ ai minimi quadrati.
:::

::: proof
Sia $A\mathbf{c} = \mathbf{0}$. Allora il polinomio $c_0 + c_1 t + \dots + c_d t^d$ ha valore 0 in ogni $t_i$, quindi ha almeno $d + 1$ radici distinte. Un polinomio non nullo di grado al massimo $d$ ha al massimo $d$ radici, quindi tutti i $c_j$ sono 0. Quindi $N(A) = \{\mathbf{0}\}$, e il @thm:least-squares-unique completa la dimostrazione.
:::

::: algorithm alg:polyfit (Approssimazione polinomiale)
1. se $m \le d$: fermati, i punti sono troppo pochi
2. per $i = 1, \dots, m$ e $j = 0, \dots, d$:
3. | $a_{ij} \leftarrow t_i^{\,j}$
4. restituisci la soluzione ai minimi quadrati di $A\mathbf{c} = \mathbf{y}$ con QR (@alg:lsq-qr)
:::

La funzione Go `PolyFit` del pacchetto `lsq` segue questi passi. Chiama la funzione `QR` della @sec:least-squares-qr, e il suo test ritrova la retta dell'@ex:lsq-regression.

```go file=examples/A1/lsq/fit.go region=polyfit
if len(t) <= d {
    return nil, ErrTooFewPoints
}
a := qr.Zero(len(t), d+1)
for i, ti := range t {
    p := 1.0
    for j := 0; j <= d; j++ {
        a[i][j] = p // the entry t_i^j of the matrix
        p *= ti
    }
}
return QR(a, y)
```

Un grado più alto va sempre d'accordo con i dati almeno altrettanto bene, perché i polinomi di grado $d$ sono tra quelli di grado $d + 1$. Con $m$ punti e grado $m - 1$, la matrice di Vandermonde quadrata è invertibile, e il polinomio passa per tutti i punti, con residuo $\mathbf{0}$. La @fig:polyfit-degrees mostra che non sempre è ciò che si vuole.

::: figure fig:polyfit-degrees {fig=a1-polyfit-degrees width=1}
Dieci campioni con rumore di $\sin 2\pi t$ su $[0, 1]$, approssimati da polinomi di grado 1, 3 e 9. Le somme dei quadrati dei residui sono $2.48$, $0.18$ e $0$. Il polinomio di grado 9 passa per ogni punto, ma oscilla lontano dalla curva tra i punti.
:::

::: pitfall pit:lsq-overfitting
Un residuo piccolo non dimostra che un modello sia buono. L'approssimazione di grado 9 nella @fig:polyfit-degrees ha residuo $\mathbf{0}$, eppure segue il rumore, e prevede i valori tra i punti peggio del polinomio di terzo grado. Tieni il numero di incognite ben al di sotto del numero di dati, e verifica un modello su dati che non hai usato per costruirlo.
:::

## Circonferenze e orbite

Un modello può essere lineare nelle incognite dopo un cambio di incognite. Una circonferenza di centro $(a, b)$ e raggio $\rho$ è l'insieme dei punti con $(x - a)^2 + (y - b)^2 = \rho^2$. Questa equazione non è lineare in $a$, $b$ e $\rho$. Sviluppiamo i quadrati e spostiamo i termini:
$$ 2a\,x + 2b\,y + c = x^2 + y^2, \qquad c = \rho^2 - a^2 - b^2 . $$
Ora le incognite $a$, $b$ e $c$ compaiono in modo lineare. Ogni punto $(x_i, y_i)$ dà un'equazione con riga $(2x_i, 2y_i, 1)$ e membro di destra $x_i^2 + y_i^2$.

::: example ex:lsq-circle (Una circonferenza per cinque punti)
Cerchiamo la circonferenza migliore per i punti $(1, 0)$, $(-1, 0)$, $(0, 1)$, $(0, -1)$ e $(1, 1)$. Il sistema e le sue equazioni normali sono
$$ \begin{bmatrix} 2 & 0 & 1 \\ -2 & 0 & 1 \\ 0 & 2 & 1 \\ 0 & -2 & 1 \\ 2 & 2 & 1 \end{bmatrix} \begin{bmatrix} a \\ b \\ c \end{bmatrix} = \begin{bmatrix} 1 \\ 1 \\ 1 \\ 1 \\ 2 \end{bmatrix}, \qquad \begin{bmatrix} 12 & 4 & 2 \\ 4 & 12 & 2 \\ 2 & 2 & 5 \end{bmatrix} \begin{bmatrix} a \\ b \\ c \end{bmatrix} = \begin{bmatrix} 4 \\ 4 \\ 6 \end{bmatrix} . $$
Sottraendo la seconda equazione normale dalla prima si ottiene $8a - 8b = 0$, quindi $a = b$. Poi $16a + 2c = 4$ e $4a + 5c = 6$ danno $a = \tfrac19$ e $c = \tfrac{10}{9}$. Il centro è $(\tfrac19, \tfrac19)$, e $\rho^2 = c + a^2 + b^2 = \tfrac{92}{81}$, quindi $\rho = \sqrt{92}/9 \approx 1.066$. Il quinto punto spinge la circonferenza un po' verso l'alto e a destra rispetto alla circonferenza goniometrica, che passa per i primi quattro, come mostra la @fig:circle-fit.
:::

::: figure fig:circle-fit {fig=a1-circle-fit width=0.6}
La circonferenza ai minimi quadrati dei cinque punti $(\pm 1, 0)$, $(0, \pm 1)$ e $(1, 1)$, con centro $(\tfrac19, \tfrac19)$ e raggio $\sqrt{92}/9 \approx 1.066$. La curva tratteggiata è la circonferenza goniometrica, che passa per i primi quattro punti.
:::

Questa approssimazione rende piccoli gli errori $x_i^2 + y_i^2 - 2a x_i - 2b y_i - c$. Ognuno di questi errori è $d_i^2 - \rho^2$, dove $d_i$ è la distanza del punto dal centro. Non è la distanza $|d_i - \rho|$ del punto dalla circonferenza, e le due approssimazioni sono un po' diverse. Minimizzare le distanze vere porta a equazioni non lineari. L'approssimazione lineare è una buona prima risposta, e un computer può migliorarla.

La stessa idea trova un'orbita. Un pianeta si muove su un'ellisse, e un'ellisse è una conica
$$ a\,x^2 + b\,xy + c\,y^2 + d\,x + e\,y = 1 $$
quando non passa per l'origine. Ogni posizione osservata $(x_i, y_i)$ dà un'equazione lineare nelle cinque incognite $a, b, c, d, e$. Con più di cinque osservazioni, i minimi quadrati danno la conica. Questo è il tipo di problema che Gauss risolse per il pianeta nano Cerere nel 1801. Le note raccontano questa storia. La @fig:orbit-fit adatta una conica a 15 osservazioni simulate lungo una parte di un'orbita.

::: figure fig:orbit-fit {fig=a1-orbit-fit width=0.7}
Una conica adattata con i minimi quadrati a 15 osservazioni simulate, con piccoli errori, lungo 150 gradi dell'orbita $r = 2/(1 + 0.25\cos\theta)$ attorno al Sole, posto nell'origine. L'ellisse trovata (tratto pieno) resta entro $0.02$ dall'orbita vera (tratteggiata) lungo le osservazioni e si discosta fino a $0.09$ sul lato opposto, dove non ci sono dati.
:::

::: check chk:fitting
1. Trova la retta di regressione dei punti $(0, 0)$, $(1, 1)$ e $(2, 1)$.
2. Perché la retta di regressione passa sempre per $(\bar t, \bar y)$?
3. Quale matrice usi per adattare $y = c_0 + c_1 t + c_2 t^2$ ai punti $(-1, 2)$, $(0, 0)$, $(1, 1)$ e $(2, 5)$?
4. Scrivi il sistema lineare per una circonferenza per i punti $(0, 0)$, $(2, 0)$, $(0, 2)$ e $(2, 2)$.
:::
