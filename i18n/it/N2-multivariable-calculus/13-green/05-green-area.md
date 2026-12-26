---
title: Area tramite un integrale di linea
source: content/N2-multivariable-calculus/13-green/05-green-area.md
source_hash: "abec0b9b"
translator: agent
reviewed_by: ""
---

Se il rotore scalare di un campo è 1, il teorema di Green trasforma l'integrale doppio nell'area della regione. Tre campi con questa proprietà danno tre formule per l'area.

::: proposition prop:area-line-integral (Area come integrale di linea)
Sia $D$ una regione per cui vale il teorema di Green, come nel @thm:green-general. Allora
$$ \operatorname{area}(D) = \int_{\partial D} x \, dy = -\int_{\partial D} y \, dx = \frac{1}{2} \int_{\partial D} x \, dy - y \, dx . $$ {#eq:green-area}
:::

::: proof
I campi $(0, x)$, $(-y, 0)$ e $\tfrac{1}{2}(-y, x)$ sono di classe $C^1$ su $\mathbb{R}^2$ e ciascuno ha rotore scalare 1. Per il teorema di Green ogni integrale di linea vale $\iint_D 1 \, dA = \operatorname{area}(D)$.
:::

::: lean prop:area-line-integral
:::

::: example ex:green-ellipse-area (L'area di un'ellisse)
L'ellisse $x^2/a^2 + y^2/b^2 = 1$ è la curva $(a\cos t, b\sin t)$ per $0 \le t \le 2\pi$, percorsa in senso antiorario. Con la terza formula,
$$ \operatorname{area} = \frac{1}{2} \int_0^{2\pi} \big( a\cos t \cdot b\cos t - b\sin t \cdot (-a\sin t) \big) \, dt = \frac{1}{2} \int_0^{2\pi} ab \, dt = \pi ab . $$
Per $a = b = r$ si ottiene l'area $\pi r^2$ di un disco.
:::

## La formula dei lacci delle scarpe

Per un poligono l'integrale di linea diventa una somma finita. Siano i vertici di un poligono $\mathbf{p}_1 = (x_1, y_1), \dots, \mathbf{p}_n = (x_n, y_n)$, in ordine antiorario, e poniamo $\mathbf{p}_{n+1} = \mathbf{p}_1$.

::: proposition prop:shoelace (Formula dei lacci delle scarpe) {lean="none: the proof needs Green's theorem in general for a polygon, which this library has not stated yet"}
Se il bordo del poligono è una curva chiusa semplice, allora
$$ \operatorname{area} = \frac{1}{2} \sum_{i=1}^{n} \big( x_i \, y_{i+1} - x_{i+1} \, y_i \big) . $$ {#eq:green-shoelace}
:::

::: proof
Il poligono si può suddividere in triangoli, che sono regioni elementari, quindi si applica la @prop:area-line-integral. Calcoliamo $\tfrac{1}{2} \int x \, dy - y \, dx$ lato per lato. Il lato da $\mathbf{p}_i$ a $\mathbf{p}_{i+1}$ è $\mathbf{p}_i + t(\mathbf{p}_{i+1} - \mathbf{p}_i)$ per $0 \le t \le 1$. Poniamo $\Delta x = x_{i+1} - x_i$ e $\Delta y = y_{i+1} - y_i$. Allora $dx = \Delta x \, dt$ e $dy = \Delta y \, dt$, e
$$ x \, dy - y \, dx = \big( (x_i + t \Delta x) \Delta y - (y_i + t \Delta y) \Delta x \big) \, dt = (x_i \Delta y - y_i \Delta x) \, dt . $$
I termini con $t$ si annullano a vicenda. Quindi il lato dà $\tfrac{1}{2}(x_i \Delta y - y_i \Delta x) = \tfrac{1}{2}(x_i y_{i+1} - x_{i+1} y_i)$, e la somma sui lati è l'@eq:green-shoelace.
:::

Il termine $\tfrac{1}{2}(x_i y_{i+1} - x_{i+1} y_i)$ è l'area con segno del triangolo di vertici $\mathbf{0}$, $\mathbf{p}_i$ e $\mathbf{p}_{i+1}$. È metà del determinante della matrice con colonne $\mathbf{p}_i$ e $\mathbf{p}_{i+1}$ e, per il @thm:det-volume, il suo valore assoluto è metà dell'area del parallelogramma su questi due vettori. Il segno è positivo quando $\mathbf{p}_{i+1}$ si trova in senso antiorario rispetto a $\mathbf{p}_i$. Quindi la formula somma i triangoli visti dall'origine, con un segno. Una traslazione del poligono non ne cambia l'area, così possiamo prendere i triangoli da un punto qualsiasi al posto dell'origine. La @fig:green-shoelace mostra come i triangoli negativi tolgano le parti esterne al poligono. Il nome deriva dal disegno dei prodotti quando scriviamo le coordinate in due colonne: i prodotti $x_i y_{i+1}$ e $x_{i+1} y_i$ si incrociano come i lacci di una scarpa. Questa regola è la **formula dei lacci delle scarpe**.

::: figure fig:green-shoelace {fig=n2-shoelace width=0.95}
La formula dei lacci delle scarpe per il pentagono di vertici $(0, 0)$, $(4, 0)$, $(5, 3)$, $(2, 5)$ e $(-1, 2)$, calcolata dal punto $\mathbf{o} = (8, 2)$ esterno al pentagono al posto dell'origine. A sinistra ci sono i triangoli da $\mathbf{o}$ ai tre lati lontani, che hanno area con segno positiva. A destra ci sono i triangoli verso i due lati vicini, che hanno area con segno negativa. I triangoli positivi coprono il pentagono e anche qualcosa in più, e i triangoli negativi tolgono esattamente la parte in eccesso. La somma è l'area 20.
:::

::: example ex:green-pentagon (Un pentagono)
Per il pentagono della @fig:green-shoelace i cinque termini $x_i y_{i+1} - x_{i+1} y_i$ sono
$$ 0 \cdot 0 - 4 \cdot 0 = 0, \quad 4 \cdot 3 - 5 \cdot 0 = 12, \quad 5 \cdot 5 - 2 \cdot 3 = 19, \quad 2 \cdot 2 - (-1) \cdot 5 = 9, \quad (-1) \cdot 0 - 0 \cdot 2 = 0 . $$
La loro somma è 40, quindi l'area è 20.
:::

::: algorithm alg:shoelace (Formula dei lacci delle scarpe)
1. dati i vertici $(x_1, y_1), \ldots, (x_n, y_n)$ di un poligono
2. Poni $s = 0$
3. per $i = 1, \ldots, n$
4. | poni $j = i + 1$, oppure $j = 1$ quando $i = n$
5. | aggiungi $x_i y_j - x_j y_i$ a $s$
6. restituisci $s/2$
:::

Il risultato è l'area con segno: è positiva quando i vertici sono percorsi in senso antiorario e negativa quando sono percorsi in senso orario. La funzione `Area` degli esempi segue l'algoritmo.

```go file=examples/N2/shoelace/shoelace.go region=shoelace
n := len(x)
s := 0.0
for i := 0; i < n; i++ {
    j := (i + 1) % n // the next corner; the last corner is followed by the first
    s += x[i]*y[j] - x[j]*y[i]
}
return s / 2
```

Il suo test controlla il pentagono, un esagono a forma di L di area 3 e un quadrato percorso in senso orario di area con segno $-1$. Controlla anche gli $n$-agoni regolari inscritti nella circonferenza unitaria, la cui area è $\tfrac{n}{2}\sin(2\pi/n)$:

```text
    n           area  pi - area
    6   2.5980762114   5.44e-01
   12   3.0000000000   1.42e-01
   96   3.1393502030   2.24e-03
 1000   3.1415719828   2.07e-05
```

L'errore decresce come $1/n^2$, poiché $\tfrac{n}{2}\sin(2\pi/n) = \pi - \tfrac{2\pi^3}{3n^2} + \dots$ per la serie di Taylor del seno.

::: pitfall pit:green-shoelace-simple (Un poligono che incrocia se stesso)
La formula dell'@eq:green-shoelace richiede un bordo chiuso semplice. Per una figura a forma di otto restituisce l'area dell'ansa percorsa in senso antiorario meno l'area dell'ansa percorsa in senso orario. In generale ogni punto conta con il numero di avvolgimento del poligono rispetto a esso, quindi il risultato può essere 0 per un poligono che racchiude un'area grande.
:::

## Il planimetro

Un [planimetro]{.idx} è uno strumento meccanico che misura l'area di una regione su una carta o su un disegno. Facciamo scorrere un puntatore, il tracciatore, una volta lungo il bordo della regione e una piccola ruota registra un numero. Il teorema di Green spiega perché questo numero è proporzionale all'area.

La @fig:green-planimeter mostra il tipo più semplice, un planimetro lineare. Un braccio di lunghezza $L$ unisce il tracciatore $T = (x, y)$ a un gomito $E = (e, 0)$, che scorre lungo l'asse $x$. Sia $\theta$ l'angolo del braccio, in modo che $x = e + L\cos\theta$ e $y = L\sin\theta$. La ruota è montata sul braccio, con il suo asse lungo il braccio. Rotola quando il braccio si muove nella direzione perpendicolare al braccio stesso e striscia senza rotolare quando il braccio si muove lungo la propria direzione. Quindi quando il tracciatore si sposta di $d\mathbf{r} = (dx, dy)$, una ruota posta nel tracciatore rotola di una quantità pari alla componente di $d\mathbf{r}$ lungo il versore normale $\mathbf{n} = (-\sin\theta, \cos\theta)$ del braccio.

Finché il tracciatore resta nella striscia $|y| < L$, l'angolo $\theta$ sta in $(-\pi/2, \pi/2)$, con $\sin\theta = y/L$ e $\cos\theta = \sqrt{L^2 - y^2}/L$. La rotazione totale della ruota è l'integrale di linea
$$ \int_{\partial D} \mathbf{n} \cdot d\mathbf{r} = \int_{\partial D} -\frac{y}{L} \, dx + \frac{\sqrt{L^2 - y^2}}{L} \, dy . $$
Il secondo coefficiente dipende solo da $y$, quindi la sua derivata parziale rispetto a $x$ è 0. Il rotore scalare del campo è $0 - (-1/L) = 1/L$. Per il teorema di Green la rotazione vale $\operatorname{area}(D)/L$. Lo strumento moltiplica la rotazione per $L$ e mostra l'area.

::: figure fig:green-planimeter {fig=n2-planimeter width=0.8}
Un planimetro lineare. Il gomito $E$ scorre sulla guida orizzontale e il braccio di lunghezza $L$ lo unisce al tracciatore $T$ sul bordo di un'ellisse. La ruota in $T$ rotola secondo il moto di $T$ lungo la normale $\mathbf{n}$ del braccio. Dopo un giro completo attorno all'ellisse la rotazione totale è l'area divisa per $L$.
:::

Una ruota posta in un altro punto del braccio, alla distanza $\ell$ dal gomito, rotola di $\mathbf{n} \cdot d\mathbf{r} - (L - \ell) \, d\theta$. L'angolo $\theta$ torna al suo valore iniziale dopo un giro completo, quindi l'integrale del termine in più è 0 e la posizione della ruota non conta. La funzione `Planimeter` degli esempi simula lo strumento su un poligono con molti lati corti. Il suo test usa l'ellisse con semiassi 2 e 1 e un braccio di lunghezza $L = 4$. Stampa il numero di lati $m$, il prodotto di $L$ per la rotazione e l'errore rispetto all'area $2\pi$:

```text
     m       L * roll      error
    16   6.1229349178   1.60e-01
    64   6.2730969811   1.01e-02
   256   6.2825545019   6.31e-04
  1024   6.2831458807   3.94e-05
```

::: check chk:green-area
1. Calcola l'area del triangolo di vertici $(1, 1)$, $(4, 2)$ e $(2, 5)$ con la formula dei lacci delle scarpe.
2. Usa l'@eq:green-area per calcolare l'area interna alla curva $(\cos t, \sin 2t)$ per $-\pi/2 \le t \le \pi/2$, l'ansa destra di una curva a otto.
:::
