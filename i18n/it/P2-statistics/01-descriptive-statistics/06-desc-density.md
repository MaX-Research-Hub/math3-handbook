---
title: Istogrammi e stime a nucleo della densità
source: content/P2-statistics/01-descriptive-statistics/06-desc-density.md
source_hash: "8c63edfc"
translator: agent
reviewed_by: ""
---

Quando $F$ ha una densità $f$, l'immagine di $f$ mostra più di quella di $F$: dove si addensano i valori, se c'è un picco o due, quanto in fretta decrescono le code. La funzione di ripartizione empirica non ha densità, quindi bisogna renderla liscia. Questa sezione presenta i due metodi più comuni, l'istogramma e la stima a nucleo della densità. Ognuno ha un numero che regola quanto la stima è liscia, e ognuno scambia una distorsione con una varianza.

## L'istogramma come stima

L'istogramma di S13 conta i valori in classi di uguale ampiezza. Per farne una stima di $f$, dividi il conteggio per $n$ e per l'ampiezza $h$ della classe. Siano le classi gli intervalli $B_j = (a + (j-1)h, \, a + jh]$ per numeri interi $j$, e sia $N_j$ il numero di valori campionari in $B_j$. La stima con l'istogramma è
$$ \hat{f}(x) = \frac{N_j}{nh} \quad \text{per } x \in B_j . $$
È una funzione a gradini con area totale $\sum_j h \frac{N_j}{nh} = 1$, quindi è una densità.

Fissa $x$ nella classe $B_j$ e sia $p_j = F(a + jh) - F(a + (j-1)h)$ la probabilità della classe. Il conteggio $N_j$ è binomiale con parametri $n$ e $p_j$, come nella @prop:desc-ecdf-moments. Quindi
$$ \mathbb{E}[\hat{f}(x)] = \frac{p_j}{h}, \qquad \operatorname{Var}(\hat{f}(x)) = \frac{p_j (1 - p_j)}{n h^2} . $$
La media $\frac{p_j}{h}$ è la media di $f$ sulla classe, non $f(x)$. Se $f$ ha derivata limitata, differisce da $f(x)$ al più di $h \sup \lvert f' \rvert$. Per $h$ piccolo, $p_j \approx f(x) h$ e la varianza è circa $\frac{f(x)}{nh}$.

I due errori tirano in direzioni opposte. Una classe stretta ha una distorsione piccola ma pochi valori, quindi le altezze saltano da una classe all'altra. Una classe larga ha molti valori e una distorsione grande, quindi appiattisce i picchi. L'errore quadratico medio è circa $C_1 h^2 + \frac{C_2}{nh}$, che è minimo quando $h$ è dell'ordine di $n^{-1/3}$. La @fig:desc-histogram-bins mostra i tre casi su un campione simulato.

::: figure fig:desc-histogram-bins {fig=p2-desc-histogram-bins width=1}
Tre istogrammi di un campione simulato di 200 valori da una miscela di due distribuzioni normali. I pesi sono 0.6 sulla media 0 e 0.4 sulla media 2, e tutte e due le distribuzioni hanno deviazione standard 0.5. La densità vera è tratteggiata. (a) L'ampiezza di classe 0.1 dà un'immagine rumorosa. (b) L'ampiezza di classe 0.5 mostra tutti e due i picchi. (c) L'ampiezza di classe 2 nasconde i due picchi.
:::

L'istogramma ha altri due difetti. Il suo valore dipende dal punto iniziale $a$ delle classi, e spostare $a$ di $\frac{h}{2}$ può cambiarne la forma. I suoi gradini introducono salti nella stima dove $f$ non ne ha.

## Stime a nucleo della densità

La stima a nucleo mette una piccola gobba liscia su ogni dato e somma le gobbe. La gobba è una densità $K$, il nucleo, riscalata con un'ampiezza $h$.

::: definition def:desc-kde (Stima a nucleo della densità)
Sia $K$ una densità di probabilità su $\mathbb{R}$ e $h > 0$. La **stima a nucleo della densità** dal campione $X_1, \ldots, X_n$ con il nucleo $K$ e l'**ampiezza di banda** $h$ è
$$ \hat{f}_h(x) = \frac{1}{nh} \sum_{i=1}^n K\Bigl( \frac{x - X_i}{h} \Bigr) , \qquad x \in \mathbb{R} . $$
:::

::: lean def:desc-kde
:::

Il nucleo usuale è la densità normale standard $K(u) = \frac{1}{\sqrt{2\pi}} e^{-u^2/2}$. Allora ogni gobba è una densità normale con media $X_i$ e deviazione standard $h$, e la stima è la loro media. Murray Rosenblatt ed Emanuel Parzen introdussero queste stime e dimostrarono le loro prime proprietà [@rosenblatt1956; @parzen1962].

::: proposition prop:desc-kde-density (Una stima a nucleo è una densità)
La funzione $\hat{f}_h$ è una densità di probabilità per ogni campione. Se gli $X_i$ hanno densità $f$, allora per ogni $x$
$$ \mathbb{E}[\hat{f}_h(x)] = \int_{\mathbb{R}} K(u) \, f(x - hu) \, du . $$
:::

::: proof
Ogni termine è almeno 0, quindi $\hat{f}_h \ge 0$. Per un termine, la sostituzione $u = \frac{x - X_i}{h}$, $dx = h \, du$ dà $\int \frac1h K(\frac{x - X_i}{h}) \, dx = \int K(u) \, du = 1$. La media di $n$ integrali di questo tipo è 1. Per la media, tutti i termini hanno la stessa legge, quindi
$$ \mathbb{E}[\hat{f}_h(x)] = \frac1h \int K\Bigl(\frac{x - y}{h}\Bigr) f(y) \, dy = \int K(u) \, f(x - hu) \, du , $$
con la sostituzione $y = x - hu$.
:::

::: lean prop:desc-kde-density
:::

La media è una media ponderata di $f$ vicino a $x$, su una finestra di ampiezza circa $h$. Quindi la stima a nucleo ha lo stesso compromesso dell'istogramma. Sia $K$ simmetrica con $\int u^2 K(u) \, du = 1$, come il nucleo normale, e sia $f$ con derivata seconda limitata. Uno sviluppo di Taylor di $f(x - hu)$ al secondo ordine dà una distorsione di circa $\frac{h^2}{2} f''(x)$; il termine del primo ordine si annulla, perché $K$ è simmetrica. La varianza è circa $\frac{f(x)}{nh} \int K^2$. L'errore quadratico medio è circa $C_1 h^4 + \frac{C_2}{nh}$, che è minimo quando $h$ è dell'ordine di $n^{-1/5}$.

## Scelta dell'ampiezza di banda

La costante ottimale davanti a $n^{-1/5}$ dipende da $f''$, che non conosciamo. Una regola pratica la calcola per una $f$ normale con deviazione standard $\sigma$. Per il nucleo normale il risultato è $h = (\frac43)^{1/5} \sigma n^{-1/5} \approx 1.06 \, \sigma n^{-1/5}$. Bernard Silverman propose una versione più piccola che protegge anche dai valori anomali [@silverman1986]:
$$ h = 0.9 \, \min\Bigl( s, \frac{Q_3 - Q_1}{1.34} \Bigr) \, n^{-1/5} . $$
La regola è un buon punto di partenza per una legge con un picco. Per una legge con due picchi liscia troppo, e conviene provare anche la metà e il doppio del valore.

::: algorithm alg:desc-kde (Stima a nucleo della densità)
In ingresso: i dati $x_1, \ldots, x_n$, un'ampiezza di banda $h > 0$ e una griglia di punti $z_1, \ldots, z_m$. In uscita: i valori di $\hat{f}_h$ nei punti della griglia.

1. Se $h$ non è dato, calcola $s$ e i quartili, e prendi $h$ come valore di Silverman.
2. Per ogni punto della griglia $z$, poni $S = 0$.
3. Per ogni dato $x_i$, poni $u = \frac{z - x_i}{h}$ e aggiungi $\frac{1}{\sqrt{2\pi}} e^{-u^2/2}$ a $S$.
4. Restituisci $\hat{f}_h(z) = \frac{S}{nh}$.
:::

```go file=examples/P2/describe/describe.go region=kde
sum := 0.0
for _, xi := range xs {
    u := (x - xi) / h
    sum += math.Exp(-u*u/2) / math.Sqrt(2*math.Pi)
}
return sum / (float64(len(xs)) * h)
```

::: example ex:desc-kde-sleep (Una stima a nucleo dei dati sul sonno)
Per i dati sul sonno, $s = 1.23$ e i quartili lineari sono 1.05 e 1.7, quindi $\frac{Q_3 - Q_1}{1.34} = 0.485$. Il minimo è 0.485, e $h = 0.9 \cdot 0.485 \cdot 10^{-1/5} = 0.28$. La @fig:desc-kde mostra i dieci gobbe, ognuno di altezza $\frac{1}{10 \cdot 0.28 \sqrt{2\pi}} = 0.14$, e la loro somma. La stima ha un picco alto vicino a 1.3, dove si addensano sei valori, e una piccola gobba separata a 4.6.
:::

::: figure fig:desc-kde {fig=p2-desc-kde width=1}
(a) La stima a nucleo dei dati sul sonno con il nucleo normale e $h = 0.28$: dieci gobbe, sottili, e la loro somma, la stima. (b) Stime a nucleo del campione della @fig:desc-histogram-bins con ampiezze di banda 0.09 (linea sottile), 0.34 (linea spessa) e 1.4 (linea a tratti e punti). Quella centrale è il valore di Silverman; la densità vera è tratteggiata.
:::

::: pitfall pit:desc-kde-support (Massa fuori dai valori possibili)
I tempi di attesa sono positivi, ma un nucleo normale vicino a 0 mette una certa massa sotto 0. La stima è quindi troppo bassa vicino a 0 e positiva dove $f$ è 0. Per dati con un limite inferiore, stima la densità di una trasformazione, come $\ln X$ per $X$ positivo, e poi trasforma indietro.
:::

::: check chk:desc-density
1. Un istogramma di 500 valori ha una classe di ampiezza 0.2 con 40 valori. Trova l'altezza della stima su quella classe.
2. Trova l'ampiezza di banda di Silverman per $n = 1000$ valori normali con $s = 2$ e $Q_3 - Q_1 = 2.7$.
3. Perché la stima a nucleo della @fig:desc-kde (a) ha area totale 1, anche se ha dieci gobbe?
:::
