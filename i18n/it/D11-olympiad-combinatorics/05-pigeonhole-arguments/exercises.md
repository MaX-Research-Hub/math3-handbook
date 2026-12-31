---
title: Esercizi
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/exercises.md
source_hash: "07043f31"
translator: agent
reviewed_by: ""
---

::: exercise exr:php-name-boxes {level=1}
Per ciascun enunciato, individua gli oggetti e i cassetti, e fornisci la dimostrazione. (a) Tra $n + 1$ interi qualsiasi, due differiscono di un multiplo di $n$. (b) Tra cinque punti qualsiasi a coordinate intere, due hanno un punto medio che è un punto a coordinate intere. (c) Tra 51 numeri qualsiasi scelti tra $1, 2, \dots, 100$, due non hanno divisore comune maggiore di 1.
:::

::: exercise exr:php-egz-sharp {level=1}
(a) Verifica che nessuna terna tra i numeri $0, 0, 1, 1$ ha somma divisibile per 3. (b) Aggiungi un quinto intero $x$ a questi. Per ogni resto di $x$ modulo 3, trova tre dei cinque numeri con somma divisibile per 3.
:::

::: exercise exr:php-triangle-area {level=1}
Cinquantuno punti stanno in un quadrato di lato 1, a tre a tre non allineati. Dimostra che tre di essi sono i vertici di un triangolo di area al più $\frac{1}{50}$. (Un triangolo contenuto in un quadrato ha area al massimo la metà del quadrato. Dimostra anche questo, con una retta orizzontale per il vertice di altezza intermedia.)
:::

::: exercise exr:php-nine-numbers {level=1}
(a) Conta gli oggetti e i cassetti nella dimostrazione della @prop:php-equal-sums per nove numeri di due cifre, e spiega perché la dimostrazione non funziona. (b) Per $k$ numeri scelti tra $1, 2, \dots, 100$, come nell'@ex:pig-equal-sums, trova il più piccolo $k$ per cui lo stesso conteggio funziona.
:::

::: exercise exr:php-schur-three {level=1}
Una società ha membri di tre paesi, numerati $1, 2, \dots, 16$. (a) Segui la dimostrazione della @prop:php-society per mostrare che il numero di qualche membro è la somma dei numeri di due membri del suo paese, oppure il doppio del numero di uno di essi. (b) Usa la colorazione del Capitolo 14 di D1, con le classi $\{1, 4, 10, 13\}$, $\{2, 3, 11, 12\}$ e $\{5, 6, 7, 8, 9\}$, per mostrare che 13 membri non bastano.
:::

::: exercise exr:php-cycle-small {level=1}
(a) Per gli interi $1, 1, -1, 1, -1$ disposti lungo una circonferenza, calcola le somme parziali a partire da ciascuno dei cinque punti iniziali, e trova il punto iniziale nel @lem:php-cycle. (b) Per interi con somma 0 disposti lungo una circonferenza, mostra che qualche punto iniziale ha tutte le somme parziali almeno 0, e che $1, -1, 1, -1$ ha due punti iniziali con questa proprietà.
:::

::: exercise exr:php-cycle-count {level=2}
Usa il @lem:php-cycle per contare le sequenze di $n + 1$ termini $+1$ e $n$ termini $-1$ le cui somme parziali sono tutte positive. Mostra che ce ne sono $\frac{1}{2n+1} \binom{2n+1}{n}$, ed elencale per $n = 2$. (Mostra prima che le $2n + 1$ rotazioni di una tale sequenza sono tutte diverse.)
:::

::: exercise exr:php-distinct-sums {level=2}
Siano dati $n$ interi positivi i cui $2^n$ sottoinsiemi hanno $2^n$ somme diverse, contando l'insieme vuoto con somma 0. Mostra che il più grande dei numeri è almeno $(2^n - 1)/n$. Deduci di nuovo la @prop:php-equal-sums, e verifica la stima sugli otto numeri della Sezione 1.
:::

::: exercise exr:php-egz-six {level=2}
Dimostra il caso $n = 6$ del @thm:php-egz a partire dai casi $n = 2$ e $n = 3$: tra 11 interi qualsiasi, sei hanno somma divisibile per 6.
:::

::: exercise exr:php-chess {level=2}
Una giocatrice di scacchi si prepara per un torneo durante 11 settimane. Gioca almeno una partita ogni giorno, e al massimo 12 partite in ogni settimana. Mostra che in una successione di giorni consecutivi gioca esattamente 21 partite. (Sia $a_i$ il numero di partite giocate nei primi $i$ giorni, e considera i numeri $a_i$ e $a_i + 21$.)
:::

::: exercise exr:php-chain-space {level=2}
Alcuni punti nello spazio hanno ascisse diverse, ordinate diverse e quote diverse. Mostra che tra $n^4 + 1$ punti qualsiasi di questo tipo ce ne sono $n + 1$ che, ordinati per ascissa, hanno ordinate crescenti o decrescenti e quote crescenti o decrescenti.
:::

::: exercise exr:php-subsetsum-run {level=2 compute=true}
Modifica il test di examples/D11/subsetsum in modo che estragga dieci numeri diversi tra $1, 2, \dots, 100$, come nell'@ex:pig-equal-sums. Quale stima dà la dimostrazione per il numero di sottoinsiemi che il programma esamina? Esegui 5000 insiemi casuali, e confronta il numero massimo che osservi con la stima.
:::

::: exercise exr:php-ellipse {level=2}
Per quali valori di $c > 0$ il @thm:php-minkowski garantisce che l'ellisse $x^2 + 5y^2 < c$ contiene un punto a coordinate intere diverso dall'origine? Per quali $c$ questo è vero? Confronta le due risposte.
:::

::: exercise exr:php-imo2001-p4 {level=3}
Sia $n$ un intero dispari maggiore di 1, e siano dati gli interi $k_1, k_2, \dots, k_n$. Per ciascuna delle $n!$ permutazioni $a = (a_1, a_2, \dots, a_n)$ di $1, 2, \dots, n$, sia $S(a) = k_1 a_1 + k_2 a_2 + \dots + k_n a_n$. Dimostra che esistono due permutazioni $b \ne c$ tali che $n!$ divide $S(b) - S(c)$. È il Problema 4 delle Olimpiadi Internazionali di Matematica del 2001 [@imo2001].
:::

::: exercise exr:php-egz-product {level=3}
Mostra che se il @thm:php-egz vale per $m$ e per $n$, allora vale per $mn$.
:::

::: exercise exr:php-blichfeldt-k {level=3}
Sia $k \ge 1$ un intero, e sia $R$ una regione limitata di area maggiore di $k$. Mostra che $R$ contiene $k + 1$ punti distinti tali che la differenza di due qualsiasi di essi è un punto a coordinate intere.
:::

::: exercise exr:php-tangent {level=3}
Mostra che tra sette numeri reali qualsiasi ce ne sono due, $x$ e $y$, con
$$ 0 \le \frac{x - y}{1 + xy} \le \frac{1}{\sqrt3} . $$
(Scrivi ogni numero come $\tan t$ con $-\frac\pi2 < t < \frac\pi2$.)
:::

::: exercise exr:php-board-n {level=3}
I numeri $1, 2, \dots, n^2$ sono scritti su una scacchiera $n \times n$, con $n \ge 2$. Mostra che due caselle con un lato in comune contengono numeri che differiscono di almeno $n$, e che $n$ non può essere sostituito con $n + 1$. (Scrivi i numeri sulla scacchiera uno alla volta, in ordine crescente, e fermati al primo momento in cui una riga o una colonna è piena.)
:::

::: exercise exr:php-dirichlet-minkowski {level=3}
Sia $\alpha$ un numero reale e $N \ge 1$ un intero. Applica il @thm:php-minkowski alla regione di tutti gli $(x, y)$ con $\lvert x \rvert < N + \frac12$ e $\lvert \alpha x - y \rvert < \frac1N$, e trova interi $p$ e $q$ con $1 \le q \le N$ e $\lvert q\alpha - p \rvert < \frac1N$.
:::

::: exercise exr:php-schur-factorial {level=3}
Sia $m_1 = 3$ e $m_r = r(m_{r-1} - 1) + 2$ per $r \ge 2$, la stima per $R_r(3)$ della Sezione 5. Mostra che $m_r = \lfloor e \cdot r! \rfloor + 1$. (Poni $u_r = m_r - 1$, e mostra che $u_r = r! \sum_{k=0}^{r} \frac{1}{k!}$.)
:::

::: exercise exr:php-egz-prime {level=4 source=egz1961}
Dimostra il @thm:php-egz per un numero primo $n = p$. Insieme all'@exr:php-egz-product, questo dimostra il teorema per ogni $n$.
:::

## Approfondimenti

- Il passo più difficile in una dimostrazione basata sul principio dei cassetti è la scelta dei cassetti. Prendi tre dimostrazioni di questo capitolo, e discuti con un amico come si potrebbero trovare i cassetti a partire dall'enunciato del problema. In quali dimostrazioni i cassetti erano nascosti?
- La @prop:php-equal-sums e l'@exr:php-distinct-sums dimostrano lo stesso fatto in due direzioni. Discuti quale dimostrazione dice di più, e quale dà un programma.
- Insegna a un amico la dimostrazione della @prop:php-society. Disegna i primi passi su un caso piccolo, tre colori e 17 vertici, e lascia che il tuo amico trovi l'insieme successivo $S_i$ a ogni passo.
- Un piccolo progetto: scrivi un programma che colora $1, \dots, N$ con tre colori per tentativi, senza $x$, $y$ e $x + y$ dello stesso colore, e trova il più grande $N$ per cui ci riesce. Confrontalo con $S(3) = 13$ e con la stima 16 della dimostrazione.
