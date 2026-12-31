---
title: Esercizi
source: content/D11-olympiad-combinatorics/11-construction-proofs/exercises.md
source_hash: "3971ebac"
translator: agent
reviewed_by: ""
---

::: exercise exr:cons-kings-seven {level=1}
Trova il numero massimo di re che possono stare su una scacchiera $7 \times 7$ senza attaccarsi. Dai una disposizione, e dividi la scacchiera in pezzi che contengano al massimo un re ciascuno.
:::

::: exercise exr:cons-rooks-small {level=1}
(a) Trova una disposizione pacifica di 6 torri su una scacchiera $6 \times 6$ senza alcun quadrato $3 \times 3$ vuoto. (b) Dimostra che nessuna disposizione pacifica di 5 torri lascia un quadrato $3 \times 3$ vuoto. Verifica che entrambe le parti siano coerenti con la @prop:cons-rooks.
:::

::: exercise exr:cons-gray-four {level=1}
Scrivi il codice $G_4$ della @def:cons-gray. Per ogni passo dalla posizione $t$ alla posizione $t + 1$, individua quale bit cambia, contando le posizioni dei bit da destra, a partire da 0. Confronta la risposta con il numero di zeri alla fine della forma binaria di $t + 1$.
:::

::: exercise exr:cons-de-bruijn-small {level=1}
Verifica che $0011$ è una successione di de Bruijn di ordine 2 e che $0000100110101111$ è una successione di de Bruijn di ordine 4. Per la seconda, elenca le 16 finestre in ordine.
:::

::: exercise exr:cons-egyptian-run {level=1}
Applica la regola golosa della @prop:cons-egyptian a $\frac{3}{7}$, $\frac{5}{6}$ e $\frac{2}{9}$. Verifica ogni risultato sommando le frazioni unitarie.
:::

::: exercise exr:cons-coins-seven {level=1}
Le monete hanno valori 1, 7 e 10. Trova l'importo più piccolo per il quale la regola golosa non usa il minor numero di monete, e dimostra che la regola è ottimale per tutti gli importi minori.
:::

::: exercise exr:cons-gray-formula {level=2}
Dimostra che la parola nella posizione $t$ di $G_d$, contando da 0, è la forma binaria di $t \oplus \lfloor t/2 \rfloor$. Qui $\oplus$ combina due numeri bit per bit, con $0 \oplus 0 = 1 \oplus 1 = 0$ e $0 \oplus 1 = 1 \oplus 0 = 1$. (Usa l'induzione su $d$, e la riflessione nella seconda metà di $G_{d+1}$.)
:::

::: exercise exr:cons-de-bruijn-letters {level=2}
Sia $q \ge 2$ e $k \ge 1$. Dimostra che esiste una successione ciclica di lunghezza $q^k$ con lettere dell'insieme $\{0, 1, \dots, q - 1\}$ in cui ogni parola di lunghezza $k$ compare esattamente una volta come finestra. Scrivine una per $q = 3$ e $k = 2$.
:::

::: exercise exr:cons-de-bruijn-three {level=2}
Dimostra che esattamente due successioni di de Bruijn di ordine 3 iniziano con $000$. (Trova prima la quarta e l'ultima lettera.)
:::

::: exercise exr:cons-egyptian-split {level=2}
(a) Verifica che $\frac{1}{n} = \frac{1}{n + 1} + \frac{1}{n(n + 1)}$ per $n \ge 1$. (b) Dimostra che per ogni $k \ge 3$, il numero 1 è somma di $k$ frazioni unitarie con denominatori distinti. (c) Perché questo è falso per $k = 2$?
:::

::: exercise exr:cons-boxes-finite {level=2}
Nel gioco della @prop:cons-boxes, parti da uno stato qualsiasi. Dimostra che ogni successione di mosse è finita. (Usa la @def:mono-lex e il @thm:mono-lex-wellfounded.)
:::

::: exercise exr:cons-knights {level=2}
Trova il numero massimo di cavalli che possono stare su una scacchiera $8 \times 8$ senza attaccarsi. (Per la stima, dividi la scacchiera in otto pezzi di $2 \times 4$ caselle e accoppia le caselle di ogni pezzo.)
:::

::: exercise exr:cons-stones-small {level=2}
Gioca al gioco della @prop:cons-stones sulle posizioni $(x, y)$ con $1 \le x, y \le 4m$, per un intero $m \ge 1$. Trova il numero massimo di sassi rossi che Amy può essere sicura di mettere.
:::

::: exercise exr:cons-japanese-four {level=2}
(a) Disegna l'esempio della @prop:cons-japanese per $n = 4$. Elenca i suoi 8 cammini ninja e conta i cerchi rossi su ciascuno. (b) Per un triangolo giapponese con 4 righe, usa il @lem:cons-ninja-sum per trovare stime dal basso per $S_2$, $S_3$ e $S_4$, e deduci che qualche cammino ha 3 cerchi rossi.
:::

::: exercise exr:cons-coins-best {level=2}
Le monete hanno valori 1, 2, 5 e 10. Dimostra che la regola golosa usa il minor numero di monete per ogni importo. (Prendi un pagamento con il minor numero di monete. Dimostra che ha al massimo una moneta da 1, al massimo due da 2, mai due monete da 2 insieme a una da 1, e al massimo una da 5.)
:::

::: exercise exr:cons-egyptian-code {level=2 compute=true}
Usa la funzione `Egyptian` di examples/D11/debruijn. Per ogni frazione $p/q$ nei minimi termini con $1 \le p < q \le 50$, trova il numero di termini dell'espansione golosa. Qual è il numero massimo di termini, quali frazioni lo raggiungono e quale di esse ha il più grande ultimo denominatore?
:::

::: exercise exr:cons-fleas {level=3}
È il Problema 3 delle Olimpiadi tenutesi a Taejon [@imo2000]:

$k$ è un numero reale positivo. $N$ è un intero maggiore di 1. $N$ punti stanno su una retta, non tutti coincidenti. Una mossa si fa così: scegli due punti qualsiasi $A$ e $B$ non coincidenti. Supponi che $A$ si trovi alla destra di $B$. Sostituisci $B$ con un altro punto $B'$ alla destra di $A$ tale che $AB' = kBA$. Per quali valori di $k$ possiamo spostare i punti arbitrariamente lontano verso destra con mosse ripetute?
:::

::: exercise exr:cons-caro-wei {level=3}
Sia $G$ un grafo e sia $d(v)$ il grado del vertice $v$. Dimostra che $G$ ha un insieme indipendente con almeno $\sum_v \frac{1}{d(v) + 1}$ vertici. Dimostra che da questa stima segue quella dell'@ex:cons-independent, e trova un grafo in cui è maggiore.
:::

::: exercise exr:cons-line-graph {level=3}
Un ciclo in $D_{k+1}$ che segue gli archi e visita ogni vertice una volta è un ciclo hamiltoniano di $D_{k+1}$. Dimostra che le successioni di de Bruijn di ordine $k$ che iniziano con $k$ zeri corrispondono biunivocamente ai cicli hamiltoniani di $D_{k+1}$, dove un ciclo non ha un primo vertice. Quanti cicli hamiltoniani ha $D_4$?
:::

::: exercise exr:cons-prefer-one {level=3}
Sia $k \ge 2$. Scrivi $k$ zeri. Poi aggiungi lettere una alla volta: aggiungi 1 se le ultime $k$ lettere formano allora una parola che non è ancora comparsa, altrimenti aggiungi 0 se così si forma una parola nuova, e altrimenti fermati. Dimostra che ogni parola di lunghezza $k$ compare esattamente una volta, e che quindi la riga ha lunghezza $2^k + k - 1$. M. H. Martin diede questa regola nel 1934 [@martin1934].
:::

::: exercise exr:cons-de-bruijn-count {level=4 source=debruijn1946}
Dimostra che il numero di successioni di de Bruijn di ordine $k$ che iniziano con $k$ zeri è $2^{2^{k-1} - k}$. Verifica la formula per $k = 2, 3, 4$ con il programma examples/D11/debruijn.
:::

::: exercise exr:cons-cape-town {level=4 source=imo2014}
È il Problema 5 delle Olimpiadi tenutesi a Città del Capo [@imo2014]:

<!-- mhb:allow W003 the problem statement is quoted from the IMO -->
Per ogni intero positivo $n$, la Banca di Città del Capo emette monete di valore $\frac{1}{n}$. Data una famiglia finita di queste monete (di valori non necessariamente diversi) con valore totale al massimo $99 + \frac{1}{2}$, dimostra che è possibile dividere questa famiglia in 100 gruppi o meno, tali che ogni gruppo abbia valore totale al massimo 1.
:::

## Approfondimenti

- Diverse dimostrazioni in questo capitolo sono algoritmi. Discuti con un amico di quali potresti eseguire su un computer, quali richiederebbero troppo tempo, e perché un algoritmo lento dimostra comunque che l'oggetto esiste.
- Insegna a un amico la successione di de Bruijn di ordine 3 con otto carte sul tavolo, ciascuna con 0 o 1. Chiedi al tuo amico di leggere le otto finestre intorno al cerchio e poi di costruire una successione di ordine 4 dal grafo $D_4$.
- Un piccolo progetto: scrivi un programma che giochi al gioco dei sassi della @prop:cons-stones, con la strategia di Ben contro un'Amy che sceglie a caso, e verifica che lei non metta mai più di 100 sassi.
