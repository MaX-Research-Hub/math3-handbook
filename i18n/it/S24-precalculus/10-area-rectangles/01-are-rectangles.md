---
title: "Rettangoli sotto una curva"
source: content/S24-precalculus/10-area-rectangles/01-are-rectangles.md
source_hash: "a548b9f3"
translator: agent
reviewed_by: ""
---

Conosciamo le aree di rettangoli, triangoli e trapezi, e di ogni figura che si può dividere in pezzi così. Una regione con un lato curvo non si può dividere in pezzi di quel tipo. Ma si può tagliare in strisce sottili, e una striscia sottile sotto una curva è quasi un rettangolo. Questa sezione trasforma l'osservazione in due numeri che racchiudono l'area.

## Strisce e somme

Sia $f$ una funzione con $f(x) \ge 0$ su un intervallo $[a, b]$. La regione sotto $f$ è l'insieme dei punti $(x, y)$ con $a \le x \le b$ e $0 \le y \le f(x)$. È limitata in alto dal grafico, in basso dall'asse $x$ e ai lati dalle due rette verticali $x = a$ e $x = b$. Diamo per scontato che abbia un'area $A$, con le due regole di S3. Una regione contenuta in un'altra ha un'area non maggiore. E quando una regione è divisa in pezzi, la somma delle loro aree è l'area totale.

Dividiamo l'intervallo $[a, b]$ in $n$ pezzi di uguale ampiezza
$$ \Delta x = \frac{b - a}{n}. $$
Il simbolo $\Delta x$, che si legge «delta x», è un simbolo unico, non un prodotto: rappresenta una piccola variazione di $x$. I punti della suddivisione sono
$$ x_0 = a, \quad x_1 = a + \Delta x, \quad x_2 = a + 2\Delta x, \quad \dots, \quad x_n = a + n\Delta x = b, $$
cioè $x_k = a + k\,\Delta x$. Su ogni pezzo $[x_{k-1}, x_k]$ sta una striscia della regione. Sostituiamo la striscia con un rettangolo di ampiezza $\Delta x$. La sua altezza è l'altezza del grafico a un estremo del pezzo.

::: definition def:are-sums (Somma sinistra e somma destra)
La **somma sinistra** di $f$ su $[a, b]$ con $n$ strisce è la somma delle aree dei rettangoli le cui altezze sono i valori di $f$ agli estremi sinistri dei pezzi:
$$ L_n = f(x_0)\,\Delta x + f(x_1)\,\Delta x + \dots + f(x_{n-1})\,\Delta x = \Delta x \sum_{k=0}^{n-1} f(x_k). $$
La **somma destra** usa gli estremi destri:
$$ R_n = f(x_1)\,\Delta x + f(x_2)\,\Delta x + \dots + f(x_n)\,\Delta x = \Delta x \sum_{k=1}^{n} f(x_k). $$
:::

Le due somme hanno in comune i termini $f(x_1)\,\Delta x, \dots, f(x_{n-1})\,\Delta x$. Differiscono per un termine a ciascuna estremità: la somma sinistra ha $f(a)\,\Delta x$, e al suo posto la somma destra ha $f(b)\,\Delta x$. Quindi
$$ R_n - L_n = \big(f(b) - f(a)\big)\,\Delta x, $$
un fatto che useremo fra poco.

::: example ex:are-square-four (Quattro strisce sotto la parabola)
Sia $f(x) = x^2$ su $[0, 1]$ e $n = 4$, quindi $\Delta x = \frac14$ e i punti sono $0, \frac14, \frac12, \frac34, 1$. Le altezze sono $0, \frac{1}{16}, \frac{4}{16}, \frac{9}{16}, 1$. Quindi
$$ L_4 = \frac14\left(0 + \frac{1}{16} + \frac{4}{16} + \frac{9}{16}\right) = \frac{14}{64} = 0.21875, \qquad R_4 = \frac14\left(\frac{1}{16} + \frac{4}{16} + \frac{9}{16} + \frac{16}{16}\right) = \frac{30}{64} = 0.46875. $$
:::

La @fig:are-left-right mostra le due somme dell'esempio. I rettangoli sinistri stanno sotto la curva, quindi sono contenuti nella regione. I rettangoli destri sporgono sopra la curva, quindi insieme coprono la regione.

::: figure fig:are-left-right {fig=s24-are-left-right width=0.8}
La somma sinistra e la somma destra di $x^2$ su $[0, 1]$ con quattro strisce. Ogni rettangolo sinistro prende l'altezza dall'estremo sinistro della sua striscia e sta sotto la curva. Ogni rettangolo destro prende l'altezza dall'estremo destro e sporge sopra la curva.
:::

## L'area è compresa tra le somme

Quello che succede nell'esempio vale per ogni funzione crescente. Se $f$ cresce su un pezzo $[x_{k-1}, x_k]$, allora il suo valore minimo sul pezzo è all'estremo sinistro e il massimo all'estremo destro.

::: proposition prop:are-between (Le somme racchiudono l'area)
Sia $f \ge 0$ crescente su $[a, b]$, e sia $A$ l'area sotto $f$ da $a$ a $b$. Allora per ogni $n$,
$$ L_n \le A \le R_n. $$
Se $f \ge 0$ è decrescente, le disuguaglianze si invertono: $R_n \le A \le L_n$.
:::

::: proof
Sia $f$ crescente. Sul pezzo $[x_{k-1}, x_k]$, ogni altezza $f(x)$ è compresa tra $f(x_{k-1})$ e $f(x_k)$. Quindi il rettangolo di altezza $f(x_{k-1})$ sul pezzo è contenuto nella striscia della regione, e il rettangolo di altezza $f(x_k)$ contiene la striscia. Per la prima regola dell'area, l'area della striscia è compresa tra $f(x_{k-1})\,\Delta x$ e $f(x_k)\,\Delta x$. Per la seconda regola, $A$ è la somma delle aree delle $n$ strisce. Sommando le $n$ disuguaglianze si ottiene $L_n \le A \le R_n$. Per una $f$ decrescente l'estremo sinistro dà il valore massimo, e lo stesso ragionamento porta a $R_n \le A \le L_n$.
:::

Per $x^2$ su $[0, 1]$ l'esempio dà $0.21875 \le A \le 0.46875$. Non è ancora molto preciso, ma con più strisce si migliora. La tabella elenca le due somme per un numero maggiore di strisce. I valori vengono da formule che dimostriamo nella @sec:are-sums.

| $n$ | $L_n$ | $R_n$ | $R_n - L_n$ |
|---:|---:|---:|---:|
| 4 | 0.21875 | 0.46875 | 0.25 |
| 10 | 0.285 | 0.385 | 0.1 |
| 100 | 0.32835 | 0.33835 | 0.01 |
| 1000 | 0.332\,833\,5 | 0.333\,833\,5 | 0.001 |

Le somme si avvicinano da entrambe le parti a un numero vicino a $0.333$. Lo scarto nell'ultima colonna è $\frac1n$, e la prossima proposizione spiega perché.

## Lo scarto tra le somme

::: proposition prop:are-gap (Lo scarto tra la somma sinistra e la somma destra)
Sia $f$ crescente su $[a, b]$. Allora
$$ R_n - L_n = \frac{\big(f(b) - f(a)\big)(b - a)}{n}. $$
Quindi ciascuna delle somme $L_n$ e $R_n$ differisce dall'area $A$ al massimo di questa quantità.
:::

::: proof
Abbiamo visto sopra che $R_n - L_n = \big(f(b) - f(a)\big)\Delta x$, poiché tutti gli altri termini si cancellano. Con $\Delta x = \frac{b - a}{n}$, si ottiene la formula. Per la @prop:are-between, $A$ è compresa tra $L_n$ e $R_n$. Quindi la distanza da $A$ a ciascuna delle somme è al massimo la distanza tra le due somme.
:::

La @fig:are-slivers mostra la cancellazione. La differenza $R_n - L_n$ è formata da striscioline, una sopra ogni rettangolo sinistro. Traslale tutte verso destra, nell'ultima striscia. Si impilano senza spazi in un'unica colonna di ampiezza $\Delta x$, dall'altezza $f(a)$ all'altezza $f(b)$.

::: figure fig:are-slivers {fig=s24-are-slivers width=0.75}
A sinistra, le striscioline con cui la somma destra di $x^2$ su $[0, 1]$ con sei strisce eccede la somma sinistra. A destra, le stesse striscioline traslate nell'ultima striscia. Riempiono un'unica colonna di ampiezza $\frac16$ e altezza $f(1) - f(0) = 1$.
:::

Lo scarto diminuisce come $\frac1n$: con dieci volte più strisce lo scarto è dieci volte più piccolo. Per $x^2$ su $[0, 1]$, lo scarto è $\frac1n$, come ha mostrato la tabella. Per ottenere l'area con un errore entro $0.001$ da queste somme, serve $n \ge 1000$. Un foglio di calcolo somma mille numeri in un attimo, ma a mano ci vuole molto. La @sec:are-midpoint-trapezoid trova somme che fanno molto meglio.

::: pitfall pit:are-left-lower (La somma sinistra non è sempre quella minore)
Per una funzione crescente, la somma sinistra è troppo piccola e la somma destra troppo grande. Per una funzione decrescente è il contrario: i rettangoli sinistri sporgono sopra la curva. E per una funzione che sale e scende, come $\sin x$ su $[0, \pi]$, in generale nessuna delle due somme dà una stima sicura. In tal caso dividi l'intervallo nei punti di massimo e di minimo, e tratta ogni parte per conto suo: lì la funzione è crescente oppure decrescente.
:::

::: check chk:are-rectangles
1. Calcola $L_4$ e $R_4$ per $f(x) = x$ su $[0, 2]$. Confrontale con l'area del triangolo sotto la retta.
2. Calcola $L_2$ e $R_2$ per $f(x) = 1 + x^3$ su $[0, 2]$. Quale delle due è maggiore dell'area?
3. Quante strisce servono perché lo scarto tra $L_n$ e $R_n$ per $f(x) = x^3$ su $[0, 2]$ sia al massimo $0.01$?
4. Per $f(x) = \frac{1}{x}$ su $[1, 3]$ con $n = 2$, quale somma è maggiore? Calcola entrambe.
:::
