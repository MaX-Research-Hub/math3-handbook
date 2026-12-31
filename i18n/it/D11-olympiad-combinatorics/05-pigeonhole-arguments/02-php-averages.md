---
title: Medie
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/02-php-averages.md
source_hash: "f3871cc5"
translator: agent
reviewed_by: ""
---

Il principio dei cassetti ha una forma senza cassetti: tra numeri reali, un numero è almeno la media e un numero è al più la media (@prop:pig-average). D1 lo ha usato per i numeri da 1 a 10 disposti lungo una circonferenza, dove tre vicini hanno somma almeno 17 (@ex:pig-circle). Il metodo ha due passi. Prima scrivi la quantità che vuoi grande come uno tra più numeri. Poi calcoli il totale di quei numeri, spesso contando in due modi.

## Un cammino su una scacchiera

::: example ex:php-board (Vicini su una scacchiera)
I numeri $1, 2, \dots, 64$ sono scritti sulle caselle di una scacchiera, un numero su ogni casella. Allora due caselle con un lato in comune contengono numeri che differiscono di almeno 5.
:::

I numeri che mediamo sono le differenze lungo un cammino. Sia la casella di 1 nella riga $r$ e colonna $c$, e la casella di 64 nella riga $r'$ e colonna $c'$. Cammina dalla casella di 1 lungo la riga $r$ fino alla colonna $c'$, poi lungo la colonna $c'$ fino alla casella di 64. Ogni passo va a una casella vicina, e ci sono al massimo $7 + 7 = 14$ passi. Siano i numeri sul cammino $x_0 = 1, x_1, \dots, x_k = 64$, con $k \le 14$. La somma delle differenze è
$$ (x_1 - x_0) + (x_2 - x_1) + \dots + (x_k - x_{k-1}) = x_k - x_0 = 63 . $$
Quindi una differenza è almeno la media $63/k \ge 63/14 = 4.5$. Una differenza tra interi che è almeno 4.5 è almeno 5, e le sue due caselle sono vicine. La @fig:php-board mostra una scacchiera.

::: figure fig:php-board {fig=d11-php-board}
I numeri da 1 a 64 in ordine casuale su una scacchiera. Il cammino tratteggiato va da 1 lungo la sua riga e poi giù per la colonna di 64, in 6 passi. La somma delle sue differenze è 63, quindi una di esse è almeno $63/6$. La freccia indica la più grande, da 12 a 57.
:::

Il cammino è breve perché usa la riga e la colonna delle due caselle. Un cammino più lungo darebbe una stima più debole. Su una scacchiera $n \times n$ lo stesso ragionamento dà una differenza di almeno $(n^2 - 1)/(2n - 2) = (n + 1)/2$. Scrivere i numeri riga per riga dà una differenza massima esattamente $n$, tra un numero e quello sotto di esso. Quindi per $n = 8$ la verità sta tra 5 e 8. L'@exr:php-board-n dimostra che è 8, scegliendo meglio il momento in cui guardare.

## Somme lungo una circonferenza

Le medie danno un punto buono. A volte serve un punto che sia buono in molti sensi insieme. Il lemma seguente trova su una circonferenza un punto di partenza da cui ogni somma parziale è positiva.

::: lemma lem:php-cycle (Il lemma del ciclo)
Siano $a_0, a_1, \dots, a_{n-1}$ interi disposti lungo una circonferenza, con somma 1. Allora esiste esattamente un punto di partenza $s$ tale che le $n$ somme parziali
$$ a_s, \quad a_s + a_{s+1}, \quad \dots, \quad a_s + a_{s+1} + \dots + a_{s+n-1} $$
siano tutte positive. Qui gli indici sono presi modulo $n$.
:::

::: proof
Sia $P_0 = 0$ e $P_k = a_0 + \dots + a_{k-1}$ per $k \ge 1$, dove $a_{k+n} = a_k$. Allora $P_{k+n} = P_k + 1$ per ogni $k$. Le somme parziali dal punto di partenza $s$ sono $P_{s+m} - P_s$ per $m = 1, \dots, n$. Quindi $s$ è un punto di partenza buono quando $P_{s+m} > P_s$ per $m = 1, \dots, n$.

Sia $L$ il minimo tra $P_0, \dots, P_{n-1}$, e sia $s$ l'ultimo indice in $0, \dots, n-1$ con $P_s = L$. Per $s + m \le n - 1$ si ha $P_{s+m} \ge L$, e $P_{s+m} \ne L$ perché $s$ è l'ultimo indice con valore $L$. Per $s + m \ge n$ si ha $P_{s+m} = P_{s+m-n} + 1 \ge L + 1$. Quindi $P_{s+m} > P_s$ in entrambi i casi, e $s$ è un punto di partenza buono.

Sia $t$ in $0, \dots, n-1$ un punto di partenza buono. Per $t < j \le n - 1$ si ha $P_j > P_t$. Per $0 \le j < t$ si ha $P_j + 1 = P_{j+n} > P_t$, e poiché questi sono interi, $P_j \ge P_t$. Quindi $P_t$ è il valore minimo $L$, e nessun indice successivo ha valore $L$. Cioè $t = s$.
:::

::: lean lem:php-cycle
:::

La @fig:php-circle illustra la dimostrazione. Il cammino delle somme parziali raggiunge due volte il suo valore minimo. Dal secondo dei due, ogni punto successivo del cammino sta sopra la retta del minimo, e dopo un giro completo il cammino finisce un passo più in alto di dove è cominciato.

::: figure fig:php-circle {fig=d11-php-circle}
Primo riquadro: gli interi $2, -3, 1, 3, -4, 2, -1, 1$ lungo una circonferenza, letti in senso orario dall'alto, con somma 1. Secondo riquadro: le loro somme parziali $P_0, \dots, P_8$. Il valore minimo $-1$ è assunto nelle posizioni 2 e 5. Il punto di partenza dopo l'ultima somma parziale minima, la posizione 5, è l'unico da cui tutte le otto somme parziali sono positive.
:::

Il lemma è una scelta dell'estremo, come nel Capitolo 4, e il principio dei cassetti si nasconde nel suo conteggio. Gli $n$ punti di partenza danno $n$ cammini, e solo uno di essi resta positivo. Il lemma serve a contare cammini e alberi, e l'@exr:php-cycle-count lo usa per contare le sequenze di $+1$ e $-1$ le cui somme parziali restano positive. La stessa dimostrazione, con somme di numeri reali, risolve il prossimo rompicapo.

::: example ex:php-gas (Le stazioni di servizio)
Alcune stazioni di servizio stanno lungo una strada circolare. Insieme contengono esattamente il carburante che serve a un'automobile per un giro completo. Allora un'automobile con il serbatoio vuoto può partire da una delle stazioni, prendere tutto il carburante a ogni stazione che incontra, e completare un giro intero. Sia $a_i$ il carburante alla stazione $i$ meno il carburante necessario per raggiungere la stazione $i + 1$. La somma degli $a_i$ è 0, e l'automobile che parte da $s$ non resta mai senza carburante quando tutte le somme parziali da $s$ sono almeno 0. Il punto di partenza dopo l'ultima somma parziale minima funziona, per la dimostrazione del @lem:php-cycle con $\ge$ al posto di $>$.
:::

## Una tabella di ragazze e ragazzi

Il problema seguente era il terzo problema delle Olimpiadi del 2001. La sua dimostrazione fa due medie, sulle righe e sulle colonne di una tabella.

::: proposition prop:php-common-problem (IMO 2001, Problema 3)
Ventuno ragazze e ventuno ragazzi hanno partecipato a una gara. Ogni concorrente ha risolto al massimo sei problemi. Per ogni ragazza e ogni ragazzo, almeno un problema è stato risolto da entrambi. Allora esiste un problema risolto da almeno tre ragazze e da almeno tre ragazzi [@imo2001].
:::

Costruisci una tabella con una riga per ogni ragazza e una colonna per ogni ragazzo, come nella @fig:php-grid. Nella casella della ragazza $g$ e del ragazzo $b$, scrivi un problema risolto da entrambi. Chiama un problema frequente tra i ragazzi se almeno tre ragazzi lo hanno risolto, e raro tra i ragazzi se al massimo due ragazzi lo hanno risolto. Ogni problema è uno dei due.

::: proof
Supponi che nessun problema sia stato risolto da tre ragazze e tre ragazzi. Allora ogni problema frequente tra i ragazzi è stato risolto da al massimo due ragazze.

Guarda la riga di una ragazza $g$. Ha risolto al massimo sei problemi. Un problema raro tra i ragazzi compare in al massimo due caselle della sua riga, poiché ogni casella della riga con questo problema appartiene a un ragazzo che lo ha risolto. Se tutti i suoi problemi fossero raro tra i ragazzi, riempirebbero al massimo $6 \cdot 2 = 12$ caselle della sua riga, ma la riga ha 21 caselle. Quindi ha risolto almeno un problema frequente tra i ragazzi, al massimo cinque problemi rari tra i ragazzi, e i problemi rari tra i ragazzi riempiono al massimo 10 caselle della sua riga. Le altre 11 caselle, almeno, contengono problemi frequenti tra i ragazzi. Sulle 21 righe, almeno $21 \cdot 11 = 231$ caselle contengono problemi frequenti tra i ragazzi.

Ora fai lo stesso per la colonna di un ragazzo $b$. Chiama un problema frequente tra le ragazze se almeno tre ragazze lo hanno risolto. Con lo stesso conteggio, almeno 11 caselle della colonna contengono problemi frequenti tra le ragazze. Un problema frequente tra le ragazze è stato risolto da al massimo due ragazzi, quindi è raro tra i ragazzi. Sulle 21 colonne, almeno 231 caselle contengono problemi rari tra i ragazzi.

Una casella contiene un problema, che non è contemporaneamente frequente tra i ragazzi e raro tra i ragazzi. Quindi la tabella ha almeno $231 + 231 = 462$ caselle. Ma ne ha $21 \cdot 21 = 441$. Questa contraddizione dimostra l'enunciato.
:::

::: figure fig:php-grid {fig=d11-php-grid}
La tabella di 21 ragazze e 21 ragazzi nella dimostrazione della @prop:php-common-problem. Una casella ombreggiata contiene un problema risolto da almeno tre ragazzi. Ogni riga richiede almeno 11 caselle ombreggiate, e quindi in media una colonna ha al massimo 10 caselle bianche. Ogni colonna richiede almeno 11 caselle con problemi risolti da tre ragazze, e queste devono essere bianche.
:::

La figura fa vedere il conteggio. Quello delle righe mostra che più della metà della tabella è ombreggiata, e il conteggio delle colonne mostra che più della metà è bianca. Il numero 21 è grande appena quanto basta: con al massimo $5 \cdot 2 = 10$ caselle per i problemi rari di una riga, restano almeno $21 - 10 = 11$ caselle, e $11 > 21/2$.

La dimostrazione non ha fatto una media direttamente. Ha trovato, in ogni riga, una stima dal basso con un piccolo passo del principio dei cassetti: sei problemi, ciascuno risolto da al più due ragazzi, coprono solo dodici ragazzi. Poi ha sommato le stime sulle righe. Questa forma, un conteggio locale sommato, ritorna nel doppio conteggio del Capitolo 6.

::: check chk:php-averages
1. Disponi i numeri $1, \dots, 9$ su una scacchiera $3 \times 3$ in modo che la massima differenza tra vicini sia la più piccola possibile. Che che cosa dà il ragionamento del cammino per questa scacchiera?
2. Per gli interi $1, -2, 1, 1$ disposti lungo una circonferenza, trova le somme parziali e il punto di partenza buono del @lem:php-cycle.
3. Nella dimostrazione della @prop:php-common-problem, dove si è usato che ogni concorrente ha risolto al massimo sei problemi, e dove che ci sono 21 ragazzi?
:::
