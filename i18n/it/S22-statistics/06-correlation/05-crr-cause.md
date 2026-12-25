---
title: "Correlazione e causalità"
source: content/S22-statistics/06-correlation/05-crr-cause.md
source_hash: "dfe87ca7"
translator: agent
reviewed_by: ""
---

Una forte correlazione suggerisce una storia: «più $x$ produce più $y$». Il Capitolo 1 ha mostrato che un'associazione in uno [[observational-study|studio osservazionale]] non dimostra una causa (@pit:sty-association). Un coefficiente di correlazione è un numero che misura un'associazione di questo tipo, e vale lo stesso avvertimento. In questa sezione elenchiamo i modi in cui può nascere una correlazione e indichiamo quali tipi di studio permettono di distinguerli.

## Quattro modi per ottenere una correlazione

Supponiamo che due variabili $x$ e $y$ presentino una forte correlazione in un insieme di dati. Esistono quattro spiegazioni comuni, e più di una può valere contemporaneamente.

1. $x$ influenza $y$. Il caldo fa venire sete, quindi il negozio vende più bibite.
2. $y$ influenza $x$. La causa agisce in senso opposto. Le città con più agenti di polizia hanno più reati, in parte perché le città con molti reati assumono più agenti.
3. Una terza variabile influenza entrambe. Una [[confounding-variable|variabile confondente]] $w$ influenza $x$ e $y$, e $x$ e $y$ si muovono insieme anche se nessuna delle due influenza l'altra.
4. Il caso. In una lista piccola, una correlazione può nascere dalla fortuna nell'estrazione. Il Capitolo 10 mostra come stabilire se un risultato sia maggiore di quanto il caso produrrebbe.

::: example ex:crr-shoes (Numero di scarpe e lettura)
In una scuola primaria inventata, il numero di scarpe e i punteggi di lettura di 300 alunni di età compresa tra 6 e 11 anni hanno $r = 0.7$. I piedi grandi non aiutano nessuno a leggere. L'età influenza entrambe: gli alunni più grandi hanno piedi più grandi e leggono da più anni. Tra gli alunni della stessa età, la correlazione è vicina a 0.
:::

::: example ex:crr-sunburn (Bibite fredde e scottature)
In una città inventata, il numero di bibite fredde vendute e il numero di persone trattate per scottature nelle giornate estive presentano una forte correlazione positiva. Le bibite fredde non bruciano la pelle. Le giornate calde e di sole portano entrambe le cose: più persone bevono e più persone restano al sole.
:::

In entrambi gli esempi la variabile confondente è facile da individuare una volta che la si nomina. Negli studi reali è spesso nascosta. Le persone che scelgono di fare qualcosa differiscono spesso in altri modi rispetto a chi non lo fa, come i bevitori di caffè dell'@ex:sty-coffee.

## Variabili che crescono col tempo

Molte quantità crescono di anno in anno: la popolazione di una città, i prezzi nei suoi negozi, il numero dei suoi telefoni, il numero dei suoi medici. Due qualsiasi di queste serie, confrontate anno per anno, hanno una forte correlazione positiva, perché il tempo è la variabile confondente. Una correlazione tra due serie nel tempo dice che entrambe sono cambiate. Dice poco su un legame tra loro.

::: pitfall pit:crr-time (Due serie in crescita)
Il grafico, su 20 anni, di due quantità che crescono entrambe dà punti vicini a una retta crescente, e $r$ può superare 0.9. Prima di dare un senso a un $r$ così, chiediti se ciascuna quantità crescerebbe comunque. Un confronto più equo usa le variazioni da anno a anno, oppure i valori per abitante.
:::

## Come trovare una causa

Il modo più sicuro di dimostrare che $x$ influenza $y$ è un [[randomized-controlled-experiment|esperimento controllato randomizzato]] (@def:sty-rce). Il caso decide quale unità riceve quale valore di $x$. Per la @prop:sty-balance, il caso bilancia le variabili confondenti tra i gruppi, note e sconosciute. Quindi una differenza in $y$ tra i gruppi è l'effetto di $x$, salvo il caso.

Spesso un esperimento non è possibile o non è consentito. Non possiamo assegnare l'età degli alunni, e non dobbiamo assegnare il fumo. Allora le prove di una causa vengono da molti studi osservazionali messi insieme. Una causa è più credibile quando l'associazione è forte e appare in molti gruppi e in molti studi. Aiuta anche quando la causa precede l'effetto, quando una maggiore quantità di causa produce un maggiore effetto, e quando un meccanismo lo spiega.

::: remark rem:crr-smoking
Negli anni cinquanta, gli studi su fumatori e cancro ai polmoni hanno trovato forti associazioni in molti paesi e in molti gruppi. Un maggior numero di sigarette al giorno andava insieme a un rischio più elevato, e gli esperimenti sugli animali hanno mostrato un meccanismo. Non è mai stato fatto un esperimento randomizzato su persone, ma le prove complessive hanno convinto gli scienziati che il fumo causa il cancro ai polmoni [@freedman2007].
:::

## Correlazione debole, effetto forte

Anche il ragionamento inverso non regge: un $r$ piccolo non dimostra che non c'è effetto.

::: pitfall pit:crr-zero (Un r piccolo non significa assenza di effetto)
Una correlazione vicina a 0 può nascondere una forte relazione che segue una curva, come nell'@ex:crr-parabola. Può anche nascondere un effetto che si manifesta solo in alcune persone. Un medicinale può aiutare molto un paziente su dieci e lasciare gli altri come prima. Allora la correlazione tra la dose e la salute di tutti i pazienti è piccola, ma l'effetto è reale per chi ne ha beneficio.
:::

::: example ex:crr-range (Un intervallo ristretto di x)
Un'università ammette solo studenti con punteggi d'ingresso elevati. Tra i suoi studenti, il punteggio d'ingresso e i voti del primo anno hanno una correlazione piccola, forse $r = 0.2$. Ciò non dimostra che il criterio d'ingresso non preveda nulla. Gli studenti deboli non sono nei dati, quindi l'intervallo dei punteggi d'ingresso è ristretto, e un intervallo ristretto rende la nuvola di punti più rotonda. Tra tutti i candidati, la correlazione può essere molto più elevata.
:::

::: check chk:crr-cause
In un'indagine inventata su 50 città, il numero di autopompe e il numero di incendi in un anno hanno $r = 0.85$. (a) Dai una spiegazione del secondo tipo, in cui $y$ influenza $x$. (b) Indica una variabile confondente. (c) L'indagine dimostra che le autopompe causano incendi?
:::
