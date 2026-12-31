---
title: Esercizi
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/exercises.md
source_hash: "ad1d8251"
translator: agent
reviewed_by: ""
---

::: exercise exr:ogr-regular-count {level=1}
(a) Per quali $n$ esiste un grafo su $n$ vertici in cui ogni grado è 3? (b) Sette persone si scambiano la stretta di mano con alcune delle altre. Ognuna può stringere la mano a esattamente 5 altre persone? E a esattamente 4?
:::

::: exercise exr:ogr-insert-run {level=1}
Nel torneo della @fig:ogr-opening, il giocatore $u$ batte $v$ quando $v - u \bmod 6$ è 1 oppure 2, oppure quando è 3 e $u \le 2$. Esegui l'@alg:ogr-insertion con i giocatori nell'ordine $0, 1, 4, 2, 5, 3$. Quali partite esamina la ricerca nel passo 4 e quale cammino si ottiene?
:::

::: exercise exr:ogr-transitive {level=1}
Un torneo è transitivo. (a) Dimostra che qualche giocatore batte tutti gli altri. (b) Dimostra che i giocatori possono essere elencati in modo che ogni giocatore batta tutti quelli successivi, e che i punteggi sono $0, 1, \dots, n - 1$. (c) Dimostra il viceversa: se i punteggi sono $0, 1, \dots, n - 1$, il torneo è transitivo.
:::

::: exercise exr:ogr-label-small {level=1}
Etichetta gli archi di $K_4$ e del ciclo $C_5$ con le passeggiate nella dimostrazione della @prop:ogr-imo1991. Verifica la condizione in ogni vertice.
:::

::: exercise exr:ogr-goodman-values {level=1}
Calcola la stima dell'@eq:ogr-goodman per $n = 10$, $11$ e $12$, e arrotondala all'intero superiore. Quale frazione di tutti i triangoli rappresenta per $n = 12$?
:::

::: exercise exr:ogr-cards-three {level=1}
In un gioco più semplice, il pubblico sceglie tre carte da un mazzo di $N$ carte e l'assistente ne mostra due in ordine. (a) Trova i gradi delle mani e degli elenchi nel grafo della @prop:ogr-card-trick. (b) Dimostra che esiste una strategia per $N = 8$, e che allora ogni elenco di due carte è usato da esattamente una mano. (c) Dimostra che non esiste nessuna strategia per $N = 9$.
:::

::: exercise exr:ogr-complement-connected {level=2}
Dimostra che per ogni grafo $G$, il grafo $G$ oppure il suo [[complement-graph|grafo complementare]] è connesso. (Se $G$ non è connesso, prendi $u$ e $v$ e verifica se appartengono alla stessa componente connessa di $G$.)
:::

::: exercise exr:ogr-three-cycle {level=2}
Dimostra che un torneo che ha un ciclo, $v_1 \to v_2 \to \dots \to v_k \to v_1$ con $k \ge 3$ giocatori distinti, ha anche un ciclo di tre giocatori. Deduci che un torneo senza un ciclo di tre giocatori è transitivo.
:::

::: exercise exr:ogr-king-source {level=2}
In un torneo, nessun giocatore batte tutti gli altri. (a) Sia $x$ un re e sia $W$ l'insieme dei giocatori che battono $x$. Dimostra che un re del torneo sui giocatori di $W$ è un re dell'intero torneo. (b) Deduci che ci sono almeno tre re.
:::

::: exercise exr:ogr-rademacher {level=2}
Sia $n$ pari e sia dato un grafo su $n$ vertici con $n^2/4 + 1$ archi. (a) Dimostra con la @prop:ogr-many-triangles che ha più di $n/3$ triangoli. (b) Per $n = 4$, trova un grafo con 5 archi ed esattamente tanti triangoli quanti ne promette la stima.
:::

::: exercise exr:ogr-landau-necessary {level=2}
Un torneo con $n$ giocatori ha i punteggi $s_1 \le s_2 \le \dots \le s_n$. Dimostra che $s_1 + \dots + s_k \ge \binom{k}{2}$ per ogni $k$, con uguaglianza per $k = n$. (Considera le partite tra i $k$ giocatori con i punteggi più bassi.)
:::

::: exercise exr:ogr-gallai-odd {level=2}
Sia $G$ un grafo. Aggiungi un nuovo vertice $w$ e uniscilo a ogni vertice di $G$. Applica il @thm:ogr-gallai-even al nuovo grafo e deduci che i vertici di $G$ si dividono in due insiemi $A$ e $B$ tali che tutti i gradi interni ad $A$ sono dispari e tutti i gradi interni a $B$ sono pari.
:::

::: exercise exr:ogr-even-half {level=2}
(a) Dimostra che ogni grafo su $n$ vertici ha un sottografo indotto su almeno $n/2$ vertici in cui ogni grado è pari. (b) Trova nel cammino con 5 vertici un sottografo indotto così, su 3 vertici. Quali sottografi indotti del triangolo hanno tutti i gradi pari?
:::

::: exercise exr:ogr-timetable-run {level=2}
L'insegnante $t_1$ insegna le classi $c_1, c_2, c_3$ una volta ciascuna. L'insegnante $t_2$ insegna $c_1, c_2, c_4$ una volta ciascuna. L'insegnante $t_3$ insegna $c_3$ una volta e $c_4$ due volte. Disegna il multigrafo bipartito, trova il suo grado massimo e scrivi un orario con quel numero di fasce.
:::

::: exercise exr:ogr-cheney-run {level=2}
Usa la regola dell'@ex:ogr-cheney. (a) La mano è 2♠, 9♦, K♠, 5♥, 10♣. Quali quattro carte mostra l'assistente e in quale ordine? (b) Il mago vede 6♦, 8♣, 3♥, Q♠ in questo ordine. Quale carta è nascosta?
:::

::: exercise exr:ogr-piles {level=2}
Le 52 carte di un mazzo vengono distribuite in 13 mucchietti di 4 carte. (a) Dimostra che si può scegliere una carta da ogni mucchietto in modo che le 13 carte scelte abbiano 13 valori diversi. (b) Dimostra che l'intero mazzo può essere suddiviso in 4 scelte di questo tipo.
:::

::: exercise exr:ogr-random {level=2 compute=true}
Estendi il programma examples/D11/tournament per contare i cammini attraverso tutti i giocatori. Per tutti i $2^{10}$ tornei su 5 giocatori numerati, trova i conteggi che si presentano e il conteggio massimo, e verifica che ogni conteggio sia dispari. Quanti tornei hanno un solo cammino di questo tipo?
:::

::: exercise exr:ogr-camion {level=3}
Un torneo ha $n \ge 3$ giocatori e ogni giocatore può raggiungere ogni altro giocatore con un cammino. Dimostra che qualche ciclo passa per tutti i giocatori. Questo è un teorema di P. Camion [@camion1959].
:::

::: exercise exr:ogr-k4-free {level=3}
Dimostra che un grafo su $n$ vertici senza $K_4$ ha al massimo $n^2/3$ archi. (Togli i tre vertici di un triangolo e usa l'induzione su $n$ a passi di tre.) Per $n$ divisibile per 3, trova un grafo che raggiunge la stima.
:::

::: exercise exr:ogr-cards-general {level=3}
Nel gioco con mani di $k \ge 2$ carte, l'assistente ne mostra $k - 1$ in ordine. Dimostra che esiste una strategia se e solo se $N \le k! + k - 1$.
:::

::: exercise exr:ogr-goodman-sharp {level=3}
Sia $n = 2k$. Colora gli archi di $K_n$ come segue: dividi i vertici in due insiemi di $k$ elementi, colora di rosso gli archi interni a ciascun insieme e di blu gli archi tra gli insiemi. Conta i triangoli monocromatici e mostra che il conteggio è uguale alla stima dell'@eq:ogr-goodman.
:::

::: exercise exr:ogr-friendship {level=4 source=erdos1966}
In un gruppo finito di persone, due persone qualsiasi hanno esattamente un amico in comune. Dimostra che una persona è amica di tutti. Questo è il teorema dell'amicizia di P. Erdős, A. Rényi e V. T. Sós.
:::

::: exercise exr:ogr-two-rooms {level=4 source=imo2007}
In una gara di matematica, alcuni concorrenti sono amici e l'amicizia è reciproca. Una clique è un gruppo di concorrenti in cui due qualsiasi sono amici; un gruppo di meno di due concorrenti è anch'esso una clique. La dimensione massima di una clique è pari. Dimostra che si possono dividere i concorrenti in due stanze in modo che la dimensione massima di una clique in una stanza sia uguale alla dimensione massima di una clique nell'altra stanza. È il Problema 3 delle XLVIII Olimpiadi Internazionali di Matematica, tenutesi ad Hanoi nel 2007.
:::

## Approfondimenti

- Ogni problema di questo capitolo inizia con una scelta di vertici e archi. Discuti con un amico di altre scelte per l'@ex:ogr-committees e l'@ex:ogr-knights, e perché rendono i problemi più difficili.
- Insegna il gioco delle cinque carte a un amico con un mazzo vero. Esegui il gioco con la regola dell'@ex:ogr-cheney, lascia che il tuo amico indovini il metodo, poi spiega perché un mazzo di 124 carte va ancora bene e uno di 125 no.
- Un piccolo progetto: estendi il programma `examples/D11/tournament` per elencare tutti i re di un torneo. Esegui il programma su molti tornei casuali e cerca tornei in cui ogni giocatore è un re.
