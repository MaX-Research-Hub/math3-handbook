---
title: Tra due punti e oltre
source: content/S14-linear-functions/04-two-points/04-tpt-between.md
source_hash: "3ee9ef41"
translator: agent
reviewed_by: ""
---

Mai misura una pianta di fagiolo per un progetto di scienze. Il giorno 4 è alta 12 cm, e il giorno 8 è alta 20 cm. Il giorno 5 Mai era malata e non ha misurato. Quale altezza dovrebbe scrivere per il giorno 5? Non può conoscere l'altezza vera. Ma può fare una buona ipotesi: suppone che la pianta sia cresciuta a tasso costante tra le due misurazioni. Allora i punti dei giorni 4, 5 e 8 stanno su una retta, e la retta per i due punti noti dà il valore mancante. In questa sezione studiamo questo tipo di ipotesi.

## Leggere tra due valori

::: definition def:tpt-interpolation (Interpolazione lineare) {lean="none: the school name for the value at x of the line through two known points, used as an estimate; it is the affine combination of the two values with the weights of x between x1 and x2"}
Siano $(x_1, y_1)$ e $(x_2, y_2)$ due punti noti con $x_1 < x_2$, e sia $x$ un numero tra $x_1$ e $x_2$. L'**interpolazione lineare** stima il valore in $x$ con il valore in $x$ della retta per i due punti noti.
:::

La parte «inter» della parola significa «tra», come in «internazionale». L'interpolazione lineare dà una stima, non un fatto. È esatta quando la situazione è lineare, ed è approssimata quando la situazione è quasi lineare tra i due punti.

::: example ex:tpt-plant (Il giorno mancante)
Stima l'altezza della pianta di Mai il giorno 5. La @fig:tpt-between mostra le due misurazioni e la retta.

Passo 1. I punti noti sono $(4, 12)$ e $(8, 20)$.

Passo 2. La pendenza è $\frac{20 - 12}{8 - 4} = \frac{8}{4} = 2$. La pianta è cresciuta di 2 cm al giorno.

Passo 3. Dal giorno 4 al giorno 5 passa 1 giorno, quindi l'altezza cresce di $2 \times 1 = 2$ cm.

Passo 4. La stima per il giorno 5 è $12 + 2 = 14$ cm.
:::

::: figure fig:tpt-between {fig=s14-tpt-between width=0.6}
Le due misurazioni di Mai, 12 cm il giorno 4 e 20 cm il giorno 8, e la loro retta. La stima per il giorno 5 è l'altezza della retta al giorno 5, cioè 14 cm. Il tratto di retta tra le due misurazioni è continuo, il resto è tratteggiato.
:::

Nel Passo 3 siamo partiti dal punto noto $(4, 12)$ con la pendenza. Questa è la forma punto-pendenza della Sezione 1 a parole: $y - 12 = 2(x - 4)$, quindi in $x = 5$ si ottiene $y = 12 + 2 \times 1 = 14$.

## La frazione del percorso

C'è un secondo modo di vedere la stima. Il giorno 5 è 1 giorno sui 4 giorni dal giorno 4 al giorno 8. Quindi è $\tfrac{1}{4}$ del percorso. L'altezza è cresciuta di 8 cm in tutto, e $\tfrac{1}{4}$ di 8 è 2 cm. Quindi la stima è di nuovo $12 + 2 = 14$ cm. La prossima proposizione dice che questo funziona sempre.

::: proposition prop:tpt-share (La frazione del percorso)
Siano $(x_1, y_1)$ e $(x_2, y_2)$ due punti con $x_1 \neq x_2$, e sia $x$ un numero qualsiasi. Poniamo
$$t = \frac{x - x_1}{x_2 - x_1}.$$
Allora il valore in $x$ della retta per i due punti è $y_1 + t \times (y_2 - y_1)$.
:::

::: proof
Per il @thm:tpt-two-points la retta ha pendenza $m = \frac{y_2 - y_1}{x_2 - x_1}$ e passa per $(x_1, y_1)$. Per il @thm:tpt-point-slope il suo valore in $x$ è
$$y = y_1 + m(x - x_1) = y_1 + \frac{y_2 - y_1}{x_2 - x_1} \times (x - x_1) = y_1 + \frac{x - x_1}{x_2 - x_1} \times (y_2 - y_1) = y_1 + t \times (y_2 - y_1).$$
:::

Il numero $t$ dice quanto è avanzato $x$ lungo il percorso da $x_1$ a $x_2$. Vale 0 in $x_1$, vale 1 in $x_2$, ed è tra 0 e 1 per $x$ tra i due. Da qui seguono subito due fatti.

::: proposition prop:tpt-middle (Il punto medio e l'intervallo)
Sia $x_1 < x_2$, e sia $y$ il valore in $x$ della retta per $(x_1, y_1)$ e $(x_2, y_2)$.

1. Nel punto medio $x = \frac{x_1 + x_2}{2}$, il valore è la media $\frac{y_1 + y_2}{2}$.
2. Per $x$ tra $x_1$ e $x_2$, il valore $y$ è tra $y_1$ e $y_2$.
:::

::: proof
1. Nel punto medio, $x - x_1 = \frac{x_2 - x_1}{2}$, quindi $t = \tfrac{1}{2}$. Per la @prop:tpt-share, $y = y_1 + \tfrac{1}{2}(y_2 - y_1) = \tfrac{1}{2}y_1 + \tfrac{1}{2}y_2 = \frac{y_1 + y_2}{2}$.

2. Per $x_1 \leq x \leq x_2$ si ha $0 \leq x - x_1 \leq x_2 - x_1$, e quindi $0 \leq t \leq 1$. Allora $y - y_1 = t \times (y_2 - y_1)$ è una parte della variazione totale $y_2 - y_1$, con lo stesso segno. Se $y_2 \geq y_1$, allora $0 \leq y - y_1 \leq y_2 - y_1$, quindi $y_1 \leq y \leq y_2$. Se $y_2 < y_1$, gli stessi passaggi con i segni invertiti danno $y_2 \leq y \leq y_1$.
:::

La seconda parte dice che una stima per interpolazione lineare non esce mai dall'intervallo tra i due valori noti. Questo è un buon controllo. Se la tua stima per il giorno 5 fosse 25 cm, più dei 20 cm del giorno 8, sapresti di aver sbagliato.

## Quando la situazione non è lineare

L'interpolazione lineare suppone un tasso costante tra i due punti. Quando il tasso cambia, la stima è solo una stima.

::: example ex:tpt-square (Un controesempio)
Un quadrato di lato 2 cm ha area 4 cm quadrati, e un quadrato di lato 4 cm ha area 16 cm quadrati. L'interpolazione lineare stima l'area per il lato 3 cm come la media $\frac{4 + 16}{2} = 10$ cm quadrati, per la @prop:tpt-middle. L'area vera è $3 \times 3 = 9$ cm quadrati. L'area non è una funzione lineare del lato, quindi la stima sbaglia di 1. La stima è comunque nell'intervallo giusto, tra 4 e 16.
:::

## Oltre i due punti

La retta per due punti si estende all'infinito in entrambe le direzioni. Quindi possiamo usarla anche fuori dai due punti noti. Questo si chiama estrapolazione, dalla parola latina «extra», fuori. È molto più rischiosa dell'interpolazione.

::: example ex:tpt-child (Un bambino che cresce per sempre)
Un bambino è alto 86 cm all'età di 2 anni e 114 cm all'età di 6 anni. La retta per $(2, 86)$ e $(6, 114)$ ha pendenza $\frac{28}{4} = 7$ cm per anno. All'età di 8 anni dà $114 + 7 \times 2 = 128$ cm, che è una buona ipotesi. All'età di 30 anni dà $86 + 7 \times 28 = 282$ cm. La @fig:tpt-beyond mostra questa retta. Nessuna persona è alta 282 cm. I bambini crescono in fretta, poi lentamente, e poi smettono. Il tasso di 7 cm all'anno vale solo per alcuni anni.
:::

::: figure fig:tpt-beyond {fig=s14-tpt-beyond width=0.7}
La retta per le altezze 86 cm all'età di 2 anni e 114 cm all'età di 6 anni. Vicino alle due misurazioni dà buone ipotesi. Molto più in là dà 282 cm all'età di 30 anni, un valore impossibile. La crescita reale di una persona si arresta intorno ai 170 cm, indicati dal livello tratteggiato.
:::

::: pitfall pit:tpt-far (Ben oltre i dati)
Minh adatta una retta a due dati e la usa molto lontano dai dati. La retta in sé è corretta, ma la situazione può cambiare il suo tasso fuori dai due dati. La molla della Sezione 3 si rompe sotto un carico pesante, e un bambino smette di crescere. Prima di fidarti di una stima fuori dai tuoi dati, chiediti se il tasso costante ha ancora senso lì. Dentro i dati, l'interpolazione lineare è di solito sicura. Ben oltre, può essere assurda.
:::

::: check chk:tpt-between
1. Un'auto ha 40 litri di carburante al chilometro 100 di un viaggio e 25 litri al chilometro 250. Stima il carburante al chilometro 160.
2. Trova il valore in $x = 5$ della retta per $(2, 7)$ e $(8, 1)$ con la frazione del percorso.
3. Una città aveva 4000 abitanti nell'anno 2000 e 5000 abitanti nel 2010. Stima il numero di abitanti nel 2005. La tua stima è un fatto?
4. Con la retta dell'Esercizio 3, stima il numero di abitanti nell'anno 2200. Perché questa stima è dubbia?
:::
