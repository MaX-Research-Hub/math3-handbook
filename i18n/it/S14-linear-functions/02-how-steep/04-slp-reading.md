---
title: Leggere e usare le pendenze
source: content/S14-linear-functions/02-how-steep/04-slp-reading.md
source_hash: "5eeecacf"
translator: agent
reviewed_by: ""
---

Una ciclista pedala su una strada retta tra le colline. Sulla mappa stradale, un cartello in ogni tratto indica la sua pendenza: $\tfrac{1}{10}$ nella prima salita, 0 in un tratto piano, $-\tfrac{1}{20}$ in una discesa leggera. La ciclista non ha bisogno di un disegno. Dai numeri sa quali tratti salgono, quali scendono e quali sono i più ripidi. In questa sezione impariamo a leggere una pendenza nello stesso modo e a usarla per disegnare rette e per descrivere tassi di variazione.

## Quattro tipi di rette

La @fig:slp-four-kinds mostra i quattro tipi di rette. Una retta può salire verso destra, scendere verso destra, essere orizzontale o essere verticale.

::: figure fig:slp-four-kinds {fig=s14-slp-four-kinds width=0.95}
Quattro rette. Da sinistra a destra: la pendenza 2 sale verso destra; la pendenza $-\tfrac{1}{2}$ scende verso destra; la pendenza 0 è orizzontale; una retta verticale non ha pendenza.
:::

::: proposition prop:slp-sign (Il segno della pendenza)
Sia $L$ una retta di pendenza $m$. Se $m > 0$, allora $L$ sale da sinistra a destra. Se $m < 0$, allora $L$ scende da sinistra a destra. Se $m = 0$, allora $L$ è orizzontale.
:::

::: proof
Prendi due punti $P$ e $Q$ di $L$ con $Q$ a destra di $P$. Allora la variazione orizzontale da $P$ a $Q$ è positiva. La variazione verticale è la pendenza per la variazione orizzontale, per la definizione di pendenza. Un numero positivo per una variazione orizzontale positiva dà un numero positivo, quindi per $m > 0$ la variazione verticale è positiva e $Q$ è più in alto di $P$. Per $m < 0$ la variazione verticale è negativa e $Q$ è più in basso di $P$. Per $m = 0$ la variazione verticale è 0 e $Q$ si trova alla stessa altezza di $P$. Per il @thm:slp-same questo vale per ogni coppia di punti di $L$.
:::

Questo dimostra la regola del Capitolo 1, dove l'abbiamo solo osservata nei grafici: il grafico di $y = mx + b$ sale quando $m > 0$ e scende quando $m < 0$.

La retta verticale è il caso particolare. Tutti i suoi punti hanno la stessa prima coordinata, per esempio $x = 3$. Non è il grafico di una funzione lineare, perché al valore in ingresso 3 corrispondono molti valori in uscita. Ogni variazione orizzontale tra i suoi punti è 0, quindi non ha pendenza. La retta orizzontale $y = 3$ è il grafico della funzione lineare con $m = 0$ e $b = 3$, e la sua pendenza è 0.

## Più ripido e meno ripido

La @fig:slp-steeper mostra rette per l'origine con pendenze diverse.

::: figure fig:slp-steeper {fig=s14-slp-steeper width=0.6}
Le rette $y = \tfrac{1}{3}x$, $y = x$ e $y = 3x$, a tratto pieno, e la retta $y = -x$, tratteggiata. Più grande è la pendenza, più ripida è la salita. Le rette $y = x$ e $y = -x$ hanno la stessa pendenza in valore assoluto, ma direzioni opposte.
:::

::: proposition prop:slp-steeper (Una pendenza maggiore sale più rapidamente)
Sia $0 < m_1 < m_2$. A destra dell'origine, la retta $y = m_2 x$ sta sopra la retta $y = m_1 x$.
:::

::: proof
Prendi un valore in ingresso qualsiasi $x > 0$. I valori in uscita sono $m_1 x$ e $m_2 x$. La loro differenza è $m_2 x - m_1 x = (m_2 - m_1) \times x$. Entrambi i fattori sono positivi, quindi la differenza è positiva e $m_2 x > m_1 x$. Quindi, in ogni punto a destra dell'origine, la seconda retta è più in alto.
:::

Per le pendenze negative confrontiamo i valori assoluti. La retta di pendenza $-3$ scende di 3 unità per ogni unità verso destra, mentre la retta di pendenza $-1$ scende di 1 unità. Quindi la pendenza $-3$ è più ripida, anche se $-3$ è il numero minore. Il [[absolute-value-as-distance|valore assoluto]] di S10 misura la ripidità: $|-3| = 3$ è maggiore di $|-1| = 1$. Il segno indica la direzione, il valore assoluto indica la ripidità.

Una pendenza di 1 significa una salita di 1 per ogni unità verso destra. Su una griglia con unità uguali, una retta così forma angoli uguali con i due assi. Le pendenze comprese tra 0 e 1 sono meno ripide di questa retta, e le pendenze maggiori di 1 sono più ripide. Quando le unità sui due assi sono diverse, il disegno cambia, ma i numeri no. Questo è un buon motivo in più per fidarsi della pendenza e non del disegno.

## Disegnare una retta da un punto e una pendenza

Quando conosciamo un punto di una retta e la sua pendenza, possiamo disegnare la retta senza una formula. La pendenza ci dice come muoverci dal punto a un secondo punto.

::: example ex:slp-draw (Disegnare una retta da un punto e una pendenza)
Disegna la retta per $(-3, 4)$ con pendenza $-\tfrac{2}{3}$, come nella @fig:slp-draw.

Passo 1. Scrivi la pendenza come variazione verticale su variazione orizzontale con numeri interi: $-\tfrac{2}{3} = \tfrac{-2}{3}$. Quindi una variazione orizzontale di 3 va con una variazione verticale di $-2$.

Passo 2. Parti da $(-3, 4)$. Vai di 3 a destra e di 2 in basso. Arrivi a $(0, 2)$.

Passo 3. Ripeti lo spostamento da $(0, 2)$: arrivi a $(3, 0)$, poi a $(6, -2)$.

Passo 4. Disegna la retta per i punti. Per verificare, calcola la pendenza da $(-3, 4)$ a $(6, -2)$: $\frac{(-2) - 4}{6 - (-3)} = \frac{-6}{9} = -\tfrac{2}{3}$.
:::

::: figure fig:slp-draw {fig=s14-slp-draw width=0.6}
La retta per $(-3, 4)$ con pendenza $-\tfrac{2}{3}$. Ogni spostamento porta di 3 a destra e di 2 in basso, e raggiunge il punto successivo della retta.
:::

Potremmo anche scrivere $-\tfrac{2}{3} = \tfrac{2}{-3}$ e spostarci di 3 a sinistra e di 2 in alto. Da $(-3, 4)$ questo spostamento porta a $(-6, 6)$, un altro punto della stessa retta.

## La pendenza come tasso di variazione

Quando gli assi rappresentano quantità, la pendenza è un [[rate|tasso]] con un'unità di misura. La variazione verticale ha l'unità del valore in uscita, e la variazione orizzontale ha l'unità del valore in ingresso. Quindi la pendenza si misura in «unità del valore in uscita per ogni unità del valore in ingresso».

::: example ex:slp-rates (Pendenze con unità)
1. Una ciclista pedala a velocità costante. Dopo 2 ore ha percorso 30 km, e dopo 5 ore 75 km. Nel grafico della distanza rispetto al tempo, la pendenza è $\frac{75 - 30}{5 - 2} = \frac{45}{3} = 15$. L'unità è km per ogni ora. La pendenza è la sua velocità, 15 km/h.
2. La candela del Capitolo 1 ha altezza $y = 20 - 2t$ in cm dopo $t$ ore. La pendenza è $-2$ cm per ogni ora. Il segno negativo dice che l'altezza diminuisce.
3. Il noleggio di biciclette del Capitolo 1 costa $c = 4h + 6$. La pendenza è 4 per ogni ora, il prezzo di un'ora in più.
:::

Quindi, più ripido è il grafico della distanza rispetto al tempo, più veloce è il movimento. Un tratto orizzontale di questo grafico significa che il corpo non si muove. Un grafico della distanza non può essere verticale, perché un corpo non può trovarsi a due distanze nello stesso istante.

::: pitfall pit:slp-zero-none (Pendenza zero e nessuna pendenza)
Leo dice che la retta verticale $x = 2$ ha pendenza 0, perché «non avanza in orizzontale». Ha confuso i due casi particolari. Su una retta orizzontale la variazione verticale è 0, e la pendenza è $\tfrac{0}{\text{variazione orizzontale}} = 0$. Su una retta verticale la variazione orizzontale è 0, e $\tfrac{\text{variazione verticale}}{0}$ non è un numero. Una strada orizzontale si percorre facilmente, con pendenza 0. Un muro verticale non si può percorrere e non ha pendenza.
:::

::: check chk:slp-reading
1. Senza disegnare, di' se ogni retta sale, scende, è orizzontale o è verticale: $y = 7 - 3x$, $y = \tfrac{1}{4}x - 2$, $y = -5$, $x = -5$.
2. Ordina le rette $y = 2x$, $y = -4x$, $y = \tfrac{1}{2}x$ e $y = -x$ dalla meno ripida alla più ripida.
3. Disegna la retta per $(1, -2)$ con pendenza $\tfrac{3}{2}$. Trova altri due suoi punti.
4. Un serbatoio contiene 500 litri. Dopo 10 minuti contiene 380 litri, e l'acqua esce a un ritmo costante. Trova la pendenza del grafico dell'acqua rispetto al tempo, con la sua unità.
:::
