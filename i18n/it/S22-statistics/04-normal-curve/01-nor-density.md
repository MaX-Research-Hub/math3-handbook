---
title: "Curve di densità"
source: content/S22-statistics/04-normal-curve/01-nor-density.md
source_hash: "14b43791"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 abbiamo disegnato un istogramma su una scala di densità. L'altezza di una barra è la proporzione dei dati nel suo intervallo, divisa per l'ampiezza dell'intervallo. Quindi l'area di ogni barra è la proporzione dei dati nell'intervallo, e le aree di tutte le barre hanno somma 1. Con più dati e barre più strette, il profilo di un istogramma di questo tipo assomiglia spesso a una curva liscia. In questa sezione usiamo la curva al posto delle barre.

## L'area è una proporzione

::: definition def:nor-density (Curva di densità)
Una **curva di densità** è il grafico di una funzione $f$ con $f(x) \ge 0$ per ogni $x$, tale che l'area totale compresa tra il grafico e l'asse $x$ sia 1. Dati due numeri $a < b$, l'area sotto la curva sull'intervallo da $a$ a $b$ è la proporzione della curva in questo intervallo.
:::

Una curva di densità descrive una lista di dati, oppure i valori di una quantità casuale, quando l'area su ogni intervallo è vicina alla proporzione dei valori nell'intervallo. La curva è un modello. Non descrive nessun valore singolo e appiana i piccoli rilievi di un istogramma.

::: example ex:nor-bus (Aspettando l'autobus)
Un autobus passa ogni 10 minuti e tu arrivi a un orario casuale. Il tuo tempo di attesa è un numero da 0 a 10 minuti, e nessuna parte di questo intervallo è più probabile di un'altra parte della stessa lunghezza. La curva di densità è il segmento di altezza $0.1$ sull'intervallo $[0, 10]$ (@fig:nor-density (a)). La regione sotto la curva è un rettangolo di area $10 \times 0.1 = 1$. La proporzione di attese comprese tra 2 e 5 minuti è l'area $3 \times 0.1 = 0.3$. Quindi aspetti da 2 a 5 minuti circa il 30% delle volte.
:::

::: figure fig:nor-density {fig=s22-nor-density width=0.95}
(a) La curva di densità di un tempo di attesa da 0 a 10 minuti. L'area su $[2, 5]$ è 0.3. (b) La curva di densità $y = \frac{x}{2}$ su $[0, 2]$. L'area a sinistra di $\sqrt{2}$ è $\frac12$, quindi $\sqrt{2}$ è la sua mediana.
:::

::: example ex:nor-triangle (Una curva inclinata)
Sia $f(x) = \frac{x}{2}$ per $0 \le x \le 2$, e $f(x) = 0$ per ogni altro $x$. La regione sotto il grafico è un triangolo con base 2 e altezza 1, quindi la sua area è $\frac12 \times 2 \times 1 = 1$. Questa è una curva di densità (@fig:nor-density (b)). Per $0 \le t \le 2$, l'area a sinistra di $t$ è un triangolo con base $t$ e altezza $\frac{t}{2}$, quindi vale $\frac{t^2}{4}$. La proporzione da 0 a 1 è $\frac14$, e la proporzione da 1 a 2 è $1 - \frac14 = \frac34$. I valori grandi sono più frequenti di quelli piccoli, perché la curva è più alta a destra.
:::

::: pitfall pit:nor-height (L'altezza non è una proporzione)
L'altezza di una curva di densità non è una proporzione e può essere maggiore di 1. Nell'@ex:nor-triangle l'altezza in $x = 2$ è 1, e la curva $y = x$ su $[0, \sqrt{2}]$ è una curva di densità con altezza $\sqrt{2} > 1$ all'estremo destro. Solo le aree sono proporzioni. Una curva alta su un intervallo breve può comunque avere un'area piccola.
:::

## Valori singoli

Quanta parte di una curva di densità sta su un singolo numero $c$? Nessuna.

::: proposition prop:nor-point (Un valore singolo ha proporzione 0)
Sia $f$ una curva di densità con $f(x) \le M$ per ogni $x$. Allora l'area sotto la curva su un singolo numero $c$ è 0. Quindi per $a < b$ le proporzioni su $a \le x \le b$, su $a < x < b$ e su $a \le x < b$ sono tutte uguali.
:::

::: proof
La regione sotto la curva sul numero $c$ è un segmento verticale da $(c, 0)$ a $(c, f(c))$. Sia $h > 0$. Il segmento è contenuto nel rettangolo con vertici $(c, 0)$ e $(c + h, M)$, che ha area $Mh$. Quindi l'area del segmento è un numero $A \ge 0$ con $A \le Mh$ per ogni $h > 0$. Se $A > 0$ e $M > 0$, la scelta $h = \frac{A}{2M}$ dà $A \le \frac{A}{2}$, il che è falso. Se $M = 0$, allora $A \le 0$. Quindi $A = 0$. Gli intervalli dell'enunciato differiscono da $[a, b]$ per uno o due numeri singoli, quindi le loro aree sono uguali.
:::

Per i dati, questo significa che a una curva di densità non importa se scriviamo «minore di» oppure «minore o uguale». Per i conteggi, come il numero di teste, importa, e torneremo su questo nella @sec:nor-data.

## La mediana di una curva di densità

Per una lista di dati, la mediana ha metà dei valori da ogni parte. Per una curva di densità usiamo le aree.

::: definition def:nor-median (Mediana di una curva di densità)
Una **mediana di una curva di densità** è un numero $m$ tale che l'area sotto la curva a sinistra di $m$ sia $\frac12$.
:::

Quindi l'area a destra di $m$ è anch'essa $1 - \frac12 = \frac12$. Nell'@ex:nor-triangle l'area a sinistra di $m$ è $\frac{m^2}{4}$. Vale $\frac12$ quando $m^2 = 2$, quindi la mediana è $\sqrt{2} \approx 1.41$. Si trova a destra di 1, il punto medio dell'intervallo, perché la curva è più alta a destra.

::: proposition prop:nor-symmetric-median (Il centro di una curva simmetrica)
Sia $f$ una curva di densità simmetrica rispetto alla retta $x = c$, cioè $f(c - t) = f(c + t)$ per ogni $t$. Allora $c$ è una mediana della curva.
:::

::: proof
La riflessione rispetto alla retta $x = c$ manda il punto $(c - t, y)$ nel punto $(c + t, y)$. Poiché $f(c - t) = f(c + t)$, la riflessione manda la regione sotto la curva a sinistra di $c$ sulla regione sotto la curva a destra di $c$. Una riflessione non cambia le aree, quindi le due regioni hanno la stessa area $A$. La retta $x = c$ ha area 0 per la @prop:nor-point, quindi $A + A = 1$ e $A = \frac12$.
:::

::: remark rem:nor-mean
Una curva di densità ha anche una media: il punto sull'asse $x$ in cui la regione sotto la curva si bilancerebbe, se fosse ritagliata da una lastra piatta di metallo. La sua definizione esatta richiede l'analisi, che incontrerai in N1. Per una lista di dati il cui istogramma segue la curva da vicino, la media della lista è vicina alla media della curva. Per una curva simmetrica, il punto di equilibrio è il centro, quindi la media e la mediana coincidono. Su una curva con una coda lunga a destra, la media si trova a destra della mediana, come per i dati nel Capitolo 2.
:::

::: check chk:nor-density
1. La funzione $f(x) = 0.25$ su $[0, 4]$, e 0 altrove, dà una curva di densità. Verifica che l'area totale sia 1 e trova la proporzione da 1 a 2.5.
2. Il grafico di $f(x) = 0.5$ su $[0, 3]$, e 0 altrove, è una curva di densità? Spiega perché.
3. Trova la mediana della curva di densità del tempo di attesa nell'@ex:nor-bus.
:::
