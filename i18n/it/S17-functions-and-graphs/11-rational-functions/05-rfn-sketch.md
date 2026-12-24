---
title: "Tracciare il grafico di una funzione razionale"
source: content/S17-functions-and-graphs/11-rational-functions/05-rfn-sketch.md
source_hash: "51e27a34"
translator: agent
reviewed_by: ""
---

Ora abbiamo tutti gli elementi: il dominio e i buchi, gli asintoti verticali con i loro lati, l'asintoto all'infinito e gli zeri. Un ultimo fatto li collega: una funzione razionale, come un polinomio, mantiene il suo segno tra due numeri speciali consecutivi.

## Lo schema dei segni di una funzione razionale

::: theorem thm:rfn-sign (Il segno di una funzione razionale)
Sia $f = \frac pq$ ai minimi termini, dove $p$ e $q$ sono prodotti di un numero, di fattori di primo grado e di fattori $x^2 + bx + d$ con $b^2 - 4d < 0$, e $p \ne 0$. Scriviamo gli zeri reali di $p$ e di $q$ insieme, in ordine crescente. Allora $f$ ha segno costante su ogni intervallo tra due numeri consecutivi dell'elenco, a sinistra del primo e a destra dell'ultimo. In ogni numero dell'elenco il segno cambia quando la sua molteplicità, come zero di $p$ o di $q$, è dispari, e resta invariato quando questa molteplicità è pari.
:::

::: proof
Per $x$ nel dominio, $q(x) \ne 0$, quindi $q(x)^2 > 0$ e
$$ f(x) = \frac{p(x)}{q(x)} = \frac{p(x)\,q(x)}{q(x)^2}. $$
Quindi $f(x)$ ha il segno del polinomio $p(x)\,q(x)$. Poiché $p$ e $q$ non hanno zeri comuni, gli zeri reali di $pq$ sono i numeri dell'elenco, e ciascuno ha la molteplicità che ha in $p$ o in $q$. Il polinomio $pq$ è un prodotto della forma del @thm:pgr-sign-between, quindi ha segno costante su ciascuno degli intervalli. Per il @thm:pgr-cross-touch, il suo segno cambia in uno zero di molteplicità dispari e resta invariato in uno zero di molteplicità pari.
:::

Quindi lo schema dei segni di una funzione razionale si costruisce come nel Capitolo 10, con gli zeri del numeratore e gli zeri del denominatore come punti di separazione. A destra dell'ultimo punto di separazione il segno è quello del quoziente dei coefficienti direttori. Negli zeri del numeratore il valore è 0; negli zeri del denominatore non c'è valore.

## Un metodo per il grafico

Per tracciare il grafico di una funzione razionale $f = \frac pq$:

1. Scomponi $p$ e $q$. Scrivi il dominio. Semplifica i fattori comuni e segna i buchi (@thm:rfn-hole-or-asymptote).
2. Trova l'intercetta verticale $f(0)$, se 0 appartiene al dominio, e le intercette orizzontali, cioè gli zeri del nuovo numeratore.
3. Traccia gli asintoti verticali, cioè gli zeri del nuovo denominatore. Trova il verso su ciascun lato (@thm:rfn-vertical).
4. Trova l'asintoto orizzontale o obliquo (@thm:rfn-horizontal, @thm:rfn-slant), il lato da cui si trova il grafico e i punti in cui lo incontra.
5. Costruisci uno schema dei segni (@thm:rfn-sign).
6. Cerca la simmetria e calcola alcuni valori. Poi traccia ogni ramo in base a queste informazioni, senza attraversare un asintoto verticale.

::: example ex:rfn-sketch-one (Due asintoti verticali e un attraversamento)
Traccia il grafico di $f(x) = \frac{x - 1}{x^2 - 4}$.

1. $f(x) = \frac{x - 1}{(x - 2)(x + 2)}$. Il dominio è formato da tutti gli $x$ tranne $\pm 2$. Non ci sono fattori comuni, quindi nessun buco.
2. $f(0) = \frac{-1}{-4} = \frac14$. L'unica intercetta orizzontale è 1.
3. In 2: $\frac{p(2)}{s(2)} = \frac14 > 0$ con $k = 1$, quindi il grafico sale a destra di $x = 2$ e scende a sinistra. In $-2$: $\frac{p(-2)}{s(-2)} = \frac{-3}{-4} > 0$, quindi anche qui sale a destra e scende a sinistra.
4. I gradi sono 1 e 2, quindi $y = 0$ è l'asintoto orizzontale. Il grafico lo incontra in $x = 1$.
5. I punti di separazione sono $-2$, 1 e 2, tutti semplici. A destra il segno è $+$. Andando verso sinistra: $-$ su $(1, 2)$, $+$ su $(-2, 1)$, $-$ su $(-\infty, -2)$.
6. Su $(-\infty, -2)$ il grafico parte vicino all'asse $x$, sotto l'asse, e scende lungo $x = -2$. Su $(-2, 2)$ scende dall'alto lungo $x = -2$, passa per $\left(0, \frac14\right)$ e $(1, 0)$ e scende lungo $x = 2$. Su $(2, \infty)$ arriva dall'alto e decresce verso l'asse $x$ (@fig:rfn-sketch).
:::

::: figure fig:rfn-sketch {fig=s17-rfn-sketch width=1}
(a) Il grafico di $y = \frac{x - 1}{x^2 - 4}$ con gli asintoti verticali $x = \pm 2$ tratteggiati. Il ramo centrale va dall'alto verso il basso e attraversa l'asse $x$ in 1. (b) Il grafico di $y = \frac{x^2}{x^2 - 1}$ con gli asintoti $x = \pm 1$ e $y = 1$ tratteggiati. Il ramo centrale tocca l'asse $x$ nel suo punto più alto, l'origine.
:::

::: example ex:rfn-sketch-two (Una funzione pari)
Traccia il grafico di $f(x) = \frac{x^2}{x^2 - 1}$.

La funzione è pari, quindi il grafico è simmetrico rispetto all'asse $y$. Il dominio è formato da tutti gli $x \ne \pm 1$ e non ci sono buchi. L'unico zero è 0, uno zero doppio, quindi il grafico tocca l'asse $x$ nell'origine. In 1, $\frac{p(1)}{s(1)} = \frac12 > 0$ con $k = 1$: sale a destra, scende a sinistra. Per la simmetria il grafico sale a sinistra di $x = -1$ e scende a destra. I gradi sono uguali, quindi $y = 1$ è l'asintoto orizzontale, e
$$ f(x) - 1 = \frac{1}{x^2 - 1}. $$
Questa espressione è positiva per $|x| > 1$ e negativa per $|x| < 1$. Quindi i rami esterni stanno sopra la retta $y = 1$, mentre il ramo centrale sta sotto. Lo schema dei segni è $+$, $-$, $-$, $+$ con i punti di separazione $-1$, 0 e 1, e il segno non cambia nello zero doppio 0.

Il ramo centrale sale dal basso lungo $x = -1$, tocca l'asse nell'origine e scende di nuovo lungo $x = 1$. Per $|x| < 1$, $f(x) \le 0$, con uguaglianza solo in 0, quindi l'origine è il punto più alto del ramo centrale.
:::

::: example ex:rfn-sketch-slant (Un asintoto obliquo con un massimo e un minimo)
Traccia il grafico di $f(x) = \frac{x^2}{x - 1}$.

Il dominio è formato da tutti gli $x \ne 1$. Lo zero 0 è doppio, quindi il grafico tocca l'asse $x$ nell'origine. In 1, $p(1) = 1 > 0$ e $k = 1$: sale a destra, scende a sinistra. La divisione tra polinomi dà $x^2 = (x - 1)(x + 1) + 1$, quindi
$$ f(x) = x + 1 + \frac{1}{x - 1}. $$
La retta $y = x + 1$ è l'asintoto obliquo. Il grafico sta sopra la retta a destra di 1 e sotto a sinistra. Lo schema dei segni: $-$ su $(-\infty, 0)$ e su $(0, 1)$, $+$ su $(1, \infty)$.

Per un minimo sul ramo di destra cerchiamo uno zero doppio, come nell'@ex:rfn-x-plus:
$$ f(x) - 4 = \frac{x^2 - 4x + 4}{x - 1} = \frac{(x - 2)^2}{x - 1}. $$
Per $x > 1$ questa espressione è maggiore o uguale a 0, con uguaglianza solo in $x = 2$. Quindi $(2, 4)$ è il punto più basso del ramo di destra. Per $x < 1$, $f(x) = \frac{x^2}{x - 1} \le 0$, con uguaglianza solo in 0, quindi l'origine è il punto più alto del ramo di sinistra. L'immagine è $(-\infty, 0] \cup [4, \infty)$ (@fig:rfn-bottom).
:::

::: figure fig:rfn-bottom {fig=s17-rfn-bottom width=0.6}
Il grafico di $y = \frac{x^2}{x - 1}$ con gli asintoti $x = 1$ e $y = x + 1$ tratteggiati. Il ramo di sinistra ha il suo punto più alto nell'origine, dove tocca l'asse $x$. Il ramo di destra ha il suo punto più basso in $(2, 4)$, dove la retta tratteggiata $y = 4$ lo tocca.
:::

## Torniamo al serbatoio

Per il serbatoio, $c(t) = 30 - \frac{600}{t + 20}$ cresce per $t \ge 0$ (@prop:rfn-reciprocal[part 2]). Vale 20 grammi per litro per $t = 40$ minuti e 24 per $t = 80$, quindi $c(t) \ge 24$ esattamente quando $t \ge 80$.

Il ramo per $t < -20$ nella @fig:rfn-opening appartiene alla formula ma non al serbatoio. Il Capitolo 12 trasforma domande come «quando si ha $c(t) \ge 24$?» in un metodo generale per le disequazioni.

::: pitfall pit:rfn-join (Non unire i rami attraverso un asintoto)
Uno schizzo di $\frac{x - 1}{x^2 - 4}$ che collega il ramo di destra al ramo centrale attraverso $x = 2$ è sbagliato: 2 non appartiene al dominio e i valori vicino a 2 sono enormi. È sbagliato anche uno schizzo di $\frac{x^2 - 1}{x^2 - x - 2}$ passante per il punto $\left(-1, \frac23\right)$: questo punto è un buco. Traccia prima gli asintoti come rette tratteggiate e segna i buchi con un cerchietto vuoto.
:::

::: check chk:rfn-sketch
1. Traccia il grafico di $\frac{x + 3}{x - 1}$. Indica il suo centro, le sue intercette e la sua immagine.
2. Costruisci lo schema dei segni di $\frac{x}{x^2 - 1}$ e traccia il suo grafico. Quale simmetria possiede?
3. Trova una funzione razionale il cui grafico abbia gli asintoti verticali $x = \pm 2$, l'asintoto orizzontale $y = 3$ e tocchi l'asse $x$ nell'origine.
:::
