---
title: Parità
source: content/D11-olympiad-combinatorics/02-invariants/02-ivt-parity.md
source_hash: "38a24877"
translator: agent
reviewed_by: ""
---

L'invariante più semplice è una parità: un conteggio o una somma preso modulo 2. Una mossa che cambia un conteggio di una quantità pari ne mantiene la parità, e molte mosse lo fanno anche quando non sembra.

## Tazze su un tavolo

Sette tazze sono capovolte su un tavolo. Una mossa gira esattamente due tazze. Dopo alcune mosse possono essere tutte e sette in piedi?

Sia $u$ il numero di tazze in piedi. Una mossa gira due tazze. Se erano entrambe in piedi, $u$ diminuisce di 2; se erano entrambe capovolte, $u$ aumenta di 2; se una era in piedi e l'altra capovolta, $u$ non cambia. Quindi $u$ modulo 2 è un invariante. All'inizio $u = 0$ e nell'obiettivo $u = 7$, che è dispari. Per la @prop:ivt-unreachable l'obiettivo non è raggiungibile.

Cambia la mossa: ora gira esattamente tre tazze. Allora $u$ cambia di $-3$, $-1$, $1$ o $3$, e la sua parità cambia a ogni mossa, quindi la parità non è più un invariante. Infatti ora l'obiettivo è raggiungibile. Numera le tazze da 1 a 7 e gira le tazze $\{1, 2, 3\}$, poi $\{1, 4, 5\}$, poi $\{1, 6, 7\}$. La tazza 1 è girata tre volte e ogni altra tazza una volta, quindi ogni tazza è girata un numero dispari di volte e finisce in piedi.

Questo è lo schema del capitolo. Un invariante adatto dimostra che un obiettivo non è raggiungibile; quando nessun invariante lo vieta, cerchiamo le mosse.

## Il lemma delle strette di mano come invariante

Il lemma delle strette di mano di D1, il @thm:handshake, dice che la somma dei gradi di un grafo è il doppio del numero di archi. Una sua conseguenza, il @thm:odd-degree-even, dice che ogni grafo ha un numero pari di vertici di [[vertex-degree|grado]] dispari. Ecco una dimostrazione con un invariante.

Costruisci il grafo dai suoi vertici senza archi e aggiungi gli archi uno alla volta. Sia $q$ il numero di vertici di grado dispari. All'inizio $q = 0$. Aggiungere un arco $uv$ aumenta di 1 i gradi di $u$ e $v$ e non cambia gli altri gradi. Ciascuno tra $u$ e $v$ passa da dispari a pari o da pari a dispari, quindi $q$ cambia di $-2$, $0$ o $+2$. La parità di $q$ è un invariante del processo «aggiungi un arco», quindi $q$ è pari per ogni grafo.

La dimostrazione sostituisce un conteggio con un processo che costruisce l'oggetto un passo alla volta. La stessa idea funziona per molti enunciati sugli oggetti finiti: costruisci l'oggetto e osserva una quantità durante la costruzione.

## Lampade in fila

Dieci lampade sono in fila, numerate da 1 a 10, e tutte spente. Una mossa sceglie tre lampade vicine, $k$, $k + 1$ e $k + 2$, e commuta ciascuna di esse: una lampada accesa si spegne e una lampada spenta si accende. Possiamo arrivare allo stato in cui la lampada 1 è accesa e tutte le altre sono spente?

Il numero di lampade accese cambia di una quantità dispari a ogni mossa, quindi la sua parità non è un invariante. Osserva più da vicino le tre lampade di una mossa. I loro numeri $k$, $k + 1$, $k + 2$ danno i tre resti 0, 1 e 2 nella divisione per 3, uno per ciascuno. Quindi classifica le lampade in tre [[residue-class|classi di resto]] modulo 3, come fanno le tonalità nella @fig:ivt-lamps. Siano $c_0$, $c_1$ e $c_2$ i numeri di lampade accese nelle tre classi.

::: figure fig:ivt-lamps {fig=d11-ivt-lamps}
Dieci lampade, colorate secondo il resto del loro numero nella divisione per 3. Un cerchio pieno è una lampada accesa. La mossa commuta le lampade 4, 5 e 6, una lampada per ogni tonalità, quindi ciascuno dei tre conteggi delle lampade accese cambia di 1.
:::

Una mossa commuta una lampada per ogni classe, quindi ciascuno tra $c_0$, $c_1$, $c_2$ cambia di $\pm 1$. Tutte e tre le parità cambiano insieme, e le parità di $c_0 + c_1$ e $c_1 + c_2$ non cambiano.

::: proposition prop:ivt-lamps (Lampade commutate a tre)
In una fila di $n \ge 3$ lampade, numerate da 1 a $n$, supponi che una mossa commuti tre lampade vicine. Allora $c_0 + c_1$ e $c_1 + c_2$ modulo 2 sono invarianti. In particolare, se all'inizio tutte le lampade sono spente, nessuna sequenza di mosse finisce con esattamente una lampada accesa.
:::

::: proof
La prima affermazione è stata dimostrata sopra. All'inizio tutti e tre i conteggi sono 0. Con esattamente una lampada accesa, un conteggio è 1 e gli altri sono 0, e allora $c_0 + c_1$ o $c_1 + c_2$ è dispari, a seconda della coppia che contiene la classe della lampada accesa. Per la @prop:ivt-unreachable quello stato non è raggiungibile.
:::

::: lean prop:ivt-lamps
:::

L'invariante è una coppia di parità, non un numero. Questo è comune: quando una parità non basta, alcune parità di parti dello stato possono funzionare insieme. La Sezione 6 mostra che questa coppia racconta tutta la storia: ogni stato della fila con entrambe le somme pari è raggiungibile.

::: check chk:ivt-parity
1. Un cavallo parte da una casella di una scacchiera e fa 25 mosse. Può tornare sulla casella iniziale?
2. Con otto tazze capovolte e una mossa che gira tre tazze, dimostra che il numero di mosse per far stare tutte le tazze in piedi deve essere pari. Poi trova quattro mosse che lo fanno.
3. In una fila di 5 lampade, tutte spente, con le mosse della @prop:ivt-lamps, puoi arrivare allo stato con le lampade 1 e 5 accese e le altre spente?
:::
