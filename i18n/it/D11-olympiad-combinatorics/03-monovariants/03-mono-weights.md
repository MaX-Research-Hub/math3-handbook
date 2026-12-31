---
title: Pesi e potenziali
source: content/D11-olympiad-combinatorics/03-monovariants/03-mono-weights.md
source_hash: "0cad5c5c"
translator: agent
reviewed_by: ""
---

Un monovariante può anche dimostrare che uno stato non è raggiungibile. Se $f$ non cresce mai e $f$ è minore all'inizio che nell'obiettivo, nessuna sequenza di mosse ci arriva. Questo è il test della @prop:ivt-unreachable con una disuguaglianza al posto di un'uguaglianza. Il suo uso più famoso è un rompicapo trovato da J. H. Conway nel 1961.

## I soldati di Conway

Traccia una linea orizzontale su una scacchiera infinita. Dei soldati stanno su alcune caselle sotto la linea, al massimo uno per casella, e in totale sono finiti. Un soldato si muove come nel solitario a pioli: salta sopra un soldato su una casella adiacente, a sinistra, a destra, in alto o in basso, e atterra sulla casella vuota oltre. Il soldato sopra cui si salta esce dalla scacchiera. L'obiettivo è portare un soldato il più in alto possibile sopra la linea.

Chiama prima riga sopra la linea la riga 1, la successiva riga 2, e così via. Due soldati raggiungono la riga 1: uno sta sotto l'altro e quello inferiore salta in alto sopra di esso. Quattro soldati raggiungono la riga 2, otto raggiungono la riga 3 e venti raggiungono la riga 4 [@berlekamp2004, Capitolo 23]. Questi numeri sono i minimi possibili. Nessun esercito, per grande che sia, raggiunge la riga 5.

::: proposition prop:mono-conway (I soldati di Conway)
Nessun insieme finito di soldati sotto la linea può portare un soldato alla riga 5.
:::

Il piano è assegnare un peso a ogni casella, in modo che il peso totale delle caselle con un soldato non cresca mai, e poi dimostrare che l'esercito inizia con troppo poco peso.

## Il peso di una casella

Fissa un bersaglio $T$ nella riga 5. Per una casella $Q$, sia $d(Q)$ il numero di passi da $Q$ a $T$, muovendosi di una casella a sinistra, a destra, in alto o in basso a ogni passo. Quindi $d(Q)$ è la distanza orizzontale più la distanza verticale. Scegli un numero $x$ con $0 < x < 1$ e dai alla casella $Q$ il peso $x^{d(Q)}$. Il bersaglio ha peso $x^0 = 1$, e le caselle lontane da $T$ hanno pesi piccoli. La @fig:mono-conway mostra le distanze vicino a $T$.

::: figure fig:mono-conway {fig=d11-mono-conway}
I soldati di Conway. I soldati riempiono le caselle ombreggiate sotto la linea spessa, e il bersaglio $T$ è nella riga 5. Ogni casella mostra la sua distanza $d$ da $T$, e il suo peso è $x^d$ con $x = (\sqrt5 - 1)/2$. Le caselle subito sotto la linea hanno $d \ge 5$.
:::

Sia $W$ il peso totale delle caselle che contengono un soldato. Un salto sposta un soldato di due caselle in linea retta e toglie il soldato in mezzo. Lungo una linea, la distanza da $T$ cambia di 1 a ogni casella, quindi un salto ha una di queste tre forme, a seconda delle distanze delle tre caselle coinvolte.

- Verso $T$: chi salta è a distanza $d$, il soldato sopra cui si salta è a $d - 1$, e si atterra a $d - 2$. Il peso $x^d + x^{d-1}$ esce e arriva $x^{d-2}$.
- Lontano da $T$: le distanze sono $d$, $d + 1$ e $d + 2$. Il peso $x^d + x^{d+1}$ esce e arriva $x^{d+2}$.
- Attraverso la colonna o la riga di $T$: le distanze sono $d$, $d - 1$ e $d$. Il peso $x^d + x^{d-1}$ esce e arriva $x^d$, quindi $W$ cala di $x^{d-1}$.

Vogliamo che $W$ non cresca mai. Un salto verso $T$ è quello pericoloso, poiché avvicina un soldato al bersaglio. Scegli $x$ in modo che mantenga $W$ fisso: $x^{d-2} = x^d + x^{d-1}$, cioè
$$ x^2 + x = 1 . $$
La radice positiva è $x = (\sqrt5 - 1)/2 \approx 0.618$. È $1/\varphi = \varphi - 1$, dove $\varphi = (1 + \sqrt5)/2$ è il [[golden-ratio|rapporto aureo]] di D1. Con questo $x$, un salto lontano da $T$ cambia $W$ di $x^{d+2} - x^d - x^{d+1} = x^{d+2} - x^{d-1} < 0$, poiché $x^d + x^{d+1} = x^{d-1}(x + x^2) = x^{d-1}$. Quindi nessun salto aumenta $W$, e $W$ è un monovariante.

## Il peso del semipiano

Se un soldato raggiunge $T$, allora in quel momento $W \ge 1$, poiché la casella $T$ ha peso 1. Quindi $W \ge 1$ all'inizio. Mostriamo ora che $W < 1$ all'inizio, per ogni esercito finito.

Somma i pesi di tutte le caselle sotto la linea. Prendi la colonna di $T$ come colonna 0. Nella prima riga sotto la linea, la casella in colonna 0 ha distanza 5, e la casella in colonna $c$ ha distanza $5 + \lvert c \rvert$. La riga ha peso
$$ x^5 \left(1 + 2x + 2x^2 + 2x^3 + \cdots\right) = x^5 \left(1 + \frac{2x}{1 - x}\right) = x^5 \cdot \frac{1 + x}{1 - x} , $$
per la somma di una serie geometrica. Ogni riga più in basso aggiunge 1 a ogni distanza, quindi ha peso $x$ volte quello della riga superiore. Tutto il semipiano sotto la linea ha peso
$$ x^5 \cdot \frac{1 + x}{1 - x} \cdot \left(1 + x + x^2 + \cdots\right) = \frac{x^5 (1 + x)}{(1 - x)^2} . $$
Ora usa $x^2 + x = 1$ due volte: $1 - x = x^2$, e $x(1 + x) = 1$, quindi $1 + x = 1/x$. Il peso del semipiano è
$$ \frac{x^5 \cdot x^{-1}}{x^4} = 1 . $$

::: proof
(Della @prop:mono-conway.) Un esercito finito riempie solo un numero finito di caselle del semipiano, e le caselle vuote hanno peso positivo. Quindi il suo peso $W_0$ è minore di 1, il peso dell'intero semipiano. Un salto non aumenta mai $W$, quindi $W \le W_0 < 1$ a ogni momento. Un soldato su $T$ darebbe $W \ge 1$. Quindi nessun soldato raggiunge mai $T$. Ogni casella della riga 5 può essere il bersaglio, quindi nessun soldato raggiunge la riga 5.
:::

Il ragionamento si ferma alla riga 5 per un motivo. Per un bersaglio nella riga 4, il semipiano ha peso $1/x > 1$, e la dimostrazione non funziona, come deve essere, poiché venti soldati raggiungono effettivamente la riga 4. Anche un esercito infinito che riempie tutto il semipiano ha peso esattamente 1, e tuttavia non può raggiungere la riga 5 con un numero finito di salti. Quando un soldato sta su $T$, i soldati che restano sulla scacchiera portano pur sempre un peso positivo, quindi $W$ sarebbe maggiore di 1.

## Pesi e potenziali

Il peso $W$ è una somma sui soldati di un valore che dipende solo dalla casella. Un monovariante di questo tipo si chiama spesso potenziale, per analogia con l'energia potenziale della fisica. Lo schema è comune nei problemi con pedine su una scacchiera. Assegna un peso a ogni casella, scrivi la variazione del totale per ogni tipo di mossa e scegli i pesi in modo che nessuna mossa aumenti il totale. I pesi migliori sono quelli che fanno sì che la mossa più pericolosa mantenga il totale fisso. Qui quella mossa era il salto verso il bersaglio, e la scelta ha portato al rapporto aureo.

::: check chk:mono-weights
1. Dimostra che due soldati raggiungono la riga 1 e che quattro soldati raggiungono la riga 2. Disegna i soldati e i salti.
2. Calcola il peso del semipiano quando il bersaglio è nella riga 1. La dimostrazione della @prop:mono-conway riesce a escludere la riga 1?
3. Un soldato salta lungo la riga di $T$, dalla distanza 2 sopra la distanza 1 fino alla distanza 0. Verifica la variazione di $W$ con $x^2 + x = 1$.
:::
