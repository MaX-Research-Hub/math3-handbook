---
title: Densità condizionate
source: content/P1-probability/08-conditional-expectation/02-ce-densities.md
source_hash: "ded63849"
translator: agent
reviewed_by: ""
---

Due autobus arrivano a una fermata. Il primo arriva all'istante $X$, e il secondo arriva all'istante $Y > X$. Supponi che $X$ e l'intervallo $Y - X$ siano tempi esponenziali indipendenti di parametro 1 (@def:exponential-law). Allora il prodotto delle loro densità, $e^{-x} e^{-(y - x)}$, dà alla coppia $(X, Y)$ la densità congiunta
$$ f_{X,Y}(x, y) = e^{-y} \quad \text{per } 0 < x < y , $$
e 0 altrove. Vedi arrivare il primo autobus all'istante $X = 1$. Qual è ora la legge di $Y$?

La @def:conditional-pmf non si applica. L'evento $\{X = 1\}$ ha probabilità 0, quindi $\mathbb{P}(Y \le y \mid X = 1)$ è un rapporto $\frac00$. Ma un orologio non misura mai un istante esatto. Supponi di sapere solo che $X$ appartiene a un intervallo breve $[x, x + h]$. Quell'evento ha probabilità positiva e per $y > x + h$ la definizione del Capitolo 2 dà
$$ \mathbb{P}(Y \le y \mid x \le X \le x + h) = \frac{\int_x^{x+h} \int_s^y e^{-t} \, dt \, ds}{\int_x^{x+h} \int_s^\infty e^{-t} \, dt \, ds} = \frac{e^{-x}(1 - e^{-h}) - h e^{-y}}{e^{-x}(1 - e^{-h})} = 1 - \frac{h}{1 - e^{-h}} \, e^{-(y - x)} . $$
Quando $h \to 0$, il fattore $\frac{h}{1 - e^{-h}}$ tende a 1 e la probabilità tende a $1 - e^{-(y - x)}$. Questo limite è la funzione di ripartizione di $x$ più un tempo esponenziale di parametro 1, come prometteva il modello. La sua densità è $e^{-(y - x)}$ per $y > x$.

Confronta con la densità congiunta sulla retta $X = x$. La sezione $y \mapsto f_{X,Y}(x, y) = e^{-y}$ ha la forma giusta, ma la sua area è $\int_x^\infty e^{-y} \, dy = e^{-x}$, non 1. Questa area è la densità marginale $f_X(x)$ (@def:marginal). Dividi la sezione per la sua area e ottieni $e^{-y}/e^{-x} = e^{-(y - x)}$, il limite trovato prima. La @fig:ce-slice mostra il taglio e la riscalatura.

::: figure fig:ce-slice {fig=p1-conditional-slice width=1}
Una densità condizionata come sezione riscalata. (a) La densità congiunta $e^{-y}$ sulla regione $0 < x < y$, più scura dove è maggiore, e il taglio in $x = 1$. (b) La sezione $e^{-y}$ per $y > 1$ (in grigio) ha area $f_X(1) = e^{-1}$. Divisa per questa area, diventa la densità condizionata $e^{-(y-1)}$ (colore), con area 1.
:::

## La definizione

::: definition def:conditional-density (Densità condizionata)
Sia $(X, Y)$ con densità congiunta $f_{X,Y}$ (@def:joint-density) e sia $x$ un punto con $0 < f_X(x) < \infty$. La **densità condizionata** di $Y$ dato $X = x$ è la funzione
$$ f_{Y \mid X}(y \mid x) = \frac{f_{X,Y}(x, y)}{f_X(x)} . $$
Per un insieme $B$ della retta scriviamo $\mathbb{P}(Y \in B \mid X = x) = \int_B f_{Y \mid X}(y \mid x) \, dy$.
:::

::: lean def:conditional-density
:::

L'ultima riga è una definizione, non un teorema: il primo membro non ha significato nel Capitolo 2. Il calcolo con gli intervalli brevi è la motivazione della definizione, e lo stesso calcolo funziona ogni volta che $f_{X,Y}$ è continua vicino alla retta $X = x$ (@exr:ce-slice-limit). La Sezione 6 mostra perché le parole «dato $X = x$» richiedano questa attenzione.

::: proposition prop:ce-conditional-density (Una densità condizionata è una densità)
Sia $0 < f_X(x) < \infty$, dove $f_X(x) = \int f_{X,Y}(x, y) \, dy$. Allora $f_{Y \mid X}(\cdot \mid x) \ge 0$ e $\int_{-\infty}^{\infty} f_{Y \mid X}(y \mid x) \, dy = 1$.
:::

::: proof
Il quoziente tra un numero non negativo e uno positivo è non negativo, e $\int f_{Y \mid X}(y \mid x) \, dy = \frac{1}{f_X(x)} \int f_{X,Y}(x, y) \, dy = \frac{f_X(x)}{f_X(x)} = 1$.
:::

::: lean prop:ce-conditional-density
:::

Le formule della Sezione 1 valgono con gli integrali al posto delle somme. La regola del prodotto è $f_{X,Y}(x, y) = f_X(x) \, f_{Y \mid X}(y \mid x)$. Integra rispetto a $x$ per ottenere la formula della probabilità totale per le densità,
$$ f_Y(y) = \int_{-\infty}^{\infty} f_{Y \mid X}(y \mid x) \, f_X(x) \, dx , $$
e dividi per ottenere la formula di Bayes, $f_{X \mid Y}(x \mid y) = f_{Y \mid X}(y \mid x) \, f_X(x) / f_Y(y)$ per $f_Y(y) > 0$.

::: example ex:ce-density-examples (Densità condizionate)
1. I due autobus: $f_X(x) = e^{-x}$ per $x > 0$ e $f_{Y \mid X}(y \mid x) = e^{-(y - x)}$ per $y > x$. Nella direzione opposta, $f_Y(y) = \int_0^y e^{-y} \, dx = y e^{-y}$ per $y > 0$, quindi $f_{X \mid Y}(x \mid y) = \frac{e^{-y}}{y e^{-y}} = \frac1y$ per $0 < x < y$. Dato il secondo autobus all'istante $y$, il primo è arrivato in un istante uniforme in $(0, y)$.
2. Un punto uniforme nel disco unitario ha densità $\frac1\pi$ sul disco. Sia $X$ la sua prima coordinata. Allora $f_X(x) = \frac2\pi \sqrt{1 - x^2}$ su $(-1, 1)$, e dato $X = x$ la seconda coordinata è uniforme sulla corda $\big(-\sqrt{1 - x^2}, \sqrt{1 - x^2}\big)$.
3. Se $X$ e $Y$ sono indipendenti con densità, allora $f_{X,Y}(x, y) = f_X(x) f_Y(y)$ (@thm:independence-product-density) e $f_{Y \mid X}(y \mid x) = f_Y(y)$.
:::

Ecco un controesempio. Sia $X$ uniforme su $(0, 1)$ e $Y = X$. Tutta la massa della coppia sta sulla diagonale del quadrato, un insieme di area 0, quindi la coppia non ha densità congiunta e la @def:conditional-density non si applica. Eppure la risposta è evidente: dato $X = x$, la variabile $Y$ è il numero $x$. La Sezione 6 dà una definizione che copre questo caso.

## Coppie miste e formula di Bayes

La variabile su cui condizioniamo può essere continua mentre l'altra è discreta, e le stesse regole valgono con una somma da una parte e un integrale dall'altra. Una moneta ha probabilità di testa $P$ ignota, e modelliamo la nostra ignoranza con una $P$ uniforme su $(0, 1)$. Dato $P = p$, lanciamo la moneta $n$ volte e il numero di teste $K$ è binomiale con $n$ prove e probabilità $p$. Supponi che tutti i lanci diano testa. Per la formula della probabilità totale,
$$ \mathbb{P}(K = n) = \int_0^1 p^n \, dp = \frac{1}{n + 1} , $$
e per la formula di Bayes la densità condizionata di $P$ dato $K = n$ è $p^n \cdot 1 / \frac{1}{n+1} = (n + 1) p^n$ su $(0, 1)$. Il lancio successivo dà testa con probabilità condizionata
$$ \int_0^1 p \, (n + 1) p^n \, dp = \frac{n + 1}{n + 2} . $$
Dopo dieci teste di fila, una moneta di cui non sapevamo niente dà testa con probabilità $\frac{11}{12}$.

## Il valore atteso condizionato a un valore

::: definition def:ce-value-density (Valore atteso condizionato a un valore, con densità)
Sia $(X, Y)$ con densità congiunta e sia $0 < f_X(x) < \infty$. Se $\int |y| \, f_{Y \mid X}(y \mid x) \, dy < \infty$, il valore atteso condizionato di $Y$ dato $X = x$ è
$$ \mathbb{E}[Y \mid X = x] = \int_{-\infty}^{\infty} y \, f_{Y \mid X}(y \mid x) \, dy . $$
:::

::: lean def:ce-value-density
:::

Come nella Sezione 1, il risultato è una funzione $g(x) = \mathbb{E}[Y \mid X = x]$ di $x$, la funzione di regressione di $Y$ su $X$. Per i due autobus, $\mathbb{E}[Y \mid X = x] = \int_x^\infty y e^{-(y - x)} \, dy = x + 1$: il secondo autobus arriva in media un'unità dopo il primo, qualunque sia l'istante in cui arriva il primo. E $\mathbb{E}[X \mid Y = y] = \frac{y}{2}$, il punto medio di $(0, y)$.

::: example ex:ce-disc-regression (L'altezza sopra l'asse in un disco)
Prendi il punto $(X, Z)$ uniforme nel disco unitario e sia $Y = |Z|$ la sua distanza dall'asse orizzontale. Dato $X = x$, la variabile $Z$ è uniforme sulla corda, quindi $Y$ è uniforme su $\big[0, \sqrt{1 - x^2}\big]$. Quindi
$$ \mathbb{E}[Y \mid X = x] = \frac{\sqrt{1 - x^2}}{2} \quad \text{per } -1 < x < 1 . $$
La funzione di regressione è una semielisse di altezza $\frac12$, come mostra la @fig:ce-regression.
:::

Come vedresti la funzione di regressione nei dati? Una nuvola di punti $(x_i, y_i)$ non ha due punti con la stessa $x$, quindi non puoi fare la media delle $y_i$ a un dato $x$. Ma puoi fare la media delle $y_i$ sui punti la cui $x_i$ cade in un intervallo breve, cioè in una classe. Con molti punti e intervalli brevi, le medie degli intervalli tracciano la curva. Il pacchetto Go `examples/P1/condmean` fa questo per il disco. Suddivide $[-1, 1]$ in $k$ intervalli e per ogni campione aggiunge $y$ alla somma dell'intervallo di $x$:

```go file=examples/P1/condmean/condmean.go region=binning
sum := make([]float64, k)
cnt := make([]int, k)
for i := 0; i < n; i++ {
    x, y := Sample(rng)
    j := int((x + 1) / 2 * float64(k)) // the bin of x
    if j == k {
        j = k - 1 // x = 1 goes to the last bin
    }
    sum[j] += y
    cnt[j]++
}
```

La media esatta di $Y$ su un intervallo $[a, b)$ è $\mathbb{E}[Y \mid a \le X < b] = \int_a^b (1 - x^2) \, dx \big/ \big(2 \int_a^b \sqrt{1 - x^2} \, dx\big)$, per l'@exr:ce-binning-sim. Con $10^5$ punti, 10 intervalli e un seme fisso, il programma stampa quanto segue per la metà destra del disco; la metà sinistra è simile.

| intervallo | punti | media dell'intervallo | media esatta dell'intervallo | $g$ al centro |
| --- | --- | --- | --- | --- |
| $[0, 0.2)$ | 12536 | 0.4957 | 0.4967 | 0.4975 |
| $[0.2, 0.4)$ | 12189 | 0.4780 | 0.4762 | 0.4770 |
| $[0.4, 0.6)$ | 11060 | 0.4320 | 0.4324 | 0.4330 |
| $[0.6, 0.8)$ | 8959 | 0.3577 | 0.3571 | 0.3571 |
| $[0.8, 1)$ | 5185 | 0.2277 | 0.2283 | 0.2179 |

Le medie degli intervalli coincidono con le medie esatte entro circa $0.002$, l'ordine dell'errore casuale di una media di 10000 punti. Nell'ultimo intervallo, la media esatta dell'intervallo differisce da $g$ al centro di $0.01$, perché $g$ si incurva rapidamente vicino a $x = 1$. Quindi gli intervalli devono essere brevi dove $g$ varia in fretta, e abbastanza lunghi da contenere molti punti.

::: figure fig:ce-regression {fig=p1-regression-curve width=1}
La funzione di regressione attraverso una nuvola di punti. 600 punti $(X, Y)$, dove $(X, \pm Y)$ è uniforme nel disco unitario. La curva $\mathbb{E}[Y \mid X = x] = \frac12 \sqrt{1 - x^2}$ (colore) e le medie di $Y$ su 10 intervalli di $X$ (quadrati). Dato $X = x$, i punti si distribuiscono uniformemente da 0 fino alla circonferenza.
:::

::: pitfall pit:ce-density-not-probability (Una densità condizionata non è una probabilità)
$f_{Y \mid X}(y \mid x)$ è una densità in $y$, non la probabilità di $\{Y = y\}$, che è 0. Può essere maggiore di 1: dato $X = 0.99$ nel disco, la legge uniforme su $\big[0, \sqrt{1 - 0.99^2}\big] \approx [0, 0.14]$ ha densità circa 7. Attenzione anche al supporto. Nell'esempio degli autobus, $f_{Y \mid X}(y \mid x)$ è 0 per $y < x$, e $f_X(x)$ è l'integrale solo su $y > x$, non su tutto $y > 0$.
:::

::: check chk:ce-densities
1. Sia $f_{X,Y}(x, y) = 2$ per $0 < y < x < 1$. Trova $f_X$, $f_{Y \mid X}(\cdot \mid x)$ e $\mathbb{E}[Y \mid X = x]$.
2. Sia $X$ uniforme su $(0, 1)$ e dato $X = x$ sia $Y$ uniforme su $(0, x)$. Scrivi $f_{X,Y}$ e trova $f_Y$.
3. Per la moneta con probabilità di testa uniforme, trova $\mathbb{P}(K = k)$ per $n = 1$ e $k = 0, 1$.
:::
