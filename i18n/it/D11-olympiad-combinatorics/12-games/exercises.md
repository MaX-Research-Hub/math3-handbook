---
title: Esercizi
source: content/D11-olympiad-combinatorics/12-games/exercises.md
source_hash: "6f259386"
translator: agent
reviewed_by: ""
---

::: exercise exr:cgt-take-three {level=1}
Nel gioco di sottrazione con $S = \{1, 2, 3\}$, dimostra che le posizioni P sono i multipli di 4. Chi vince partendo da un mucchio di 21, e da un mucchio di 40? Indica una prima mossa vincente dove esiste.
:::

::: exercise exr:cgt-powers-two {level=1}
Una mossa toglie da un mucchio una potenza di 2: 1, 2, 4, 8 o più sassi. Dimostra che le posizioni P sono i multipli di 3.
:::

::: exercise exr:cgt-sub-25 {level=1}
Nel gioco di sottrazione con $S = \{2, 5\}$, calcola i valori di Grundy dei mucchi da 0 a 13. Usa il test dopo il @lem:cgt-subtraction-period per dimostrare che i valori hanno periodo 7 fin dall'inizio, ed elenca le posizioni P. Trova tutte le mosse vincenti da un mucchio di 100.
:::

::: exercise exr:cgt-nim-small {level=1}
Nim con mucchi di 3, 5 e 6 è una posizione P? Trova tutte le mosse vincenti dai mucchi 2, 5 e 6.
:::

::: exercise exr:cgt-mex-small {level=1}
Una mossa toglie da un mucchio di $n$ sassi almeno uno e al massimo la metà, cioè al massimo $\lfloor n/2 \rfloor$. Calcola i valori di Grundy dei mucchi da 0 a 15 con l'@eq:cgt-grundy. Quali mucchi sono posizioni P? Indovina la regola.
:::

::: exercise exr:cgt-tetrahedron {level=1}
Gioca al gioco della @prop:cgt-polyhedron su un tetraedro, che ha quattro facce e tre spigoli in ogni vertice. Dimostra che il gioco finisce senza un vincitore, qualunque cosa facciano i giocatori.
:::

::: exercise exr:cgt-wythoff-small {level=1}
Elenca le posizioni P $(a_k, b_k)$ del gioco di Wythoff con $b_k \le 20$, con la @prop:cgt-wythoff. Poi trova tutte le mosse vincenti da $(5, 9)$.
:::

::: exercise exr:cgt-chomp-square {level=2}
Trova una strategia vincente per il primo giocatore a Chomp su una scacchiera quadrata di $n$ righe e $n$ colonne, $n \ge 2$. (Fai la prima mossa in $(1, 1)$ e descrivi le risposte che seguono.)
:::

::: exercise exr:cgt-chomp-two-rows {level=2}
Considera Chomp su scacchiere di due righe, dove la riga superiore non è mai più lunga della riga inferiore. Scrivi una posizione come $(t, b)$, con $t$ caselle nella riga superiore e $b$ caselle nella riga inferiore, compresa quella avvelenata. Dimostra che le posizioni P sono le posizioni con $b = t + 1$. Qual è la prima mossa vincente sulla scacchiera piena di 2 righe e $n$ colonne?
:::

::: exercise exr:cgt-kayles-first {level=2}
Dimostra senza usare i valori di Kayles che il primo giocatore vince su ogni fila di $n \ge 1$ birilli. (Usa una prima mossa che lascia due file uguali, e poi una strategia di accoppiamento.)
:::

::: exercise exr:cgt-nim-sum-props {level=2}
Siano $a$, $b$ e $c$ numeri naturali.

1. Dimostra che $a + b = (a \oplus b) + 2 d$, dove $d$ è il numero la cui cifra binaria in ogni posizione è 1 quando sia $a$ sia $b$ hanno la cifra 1 in quella posizione.
2. Deduci che $a \oplus b \le a + b$, e che $a \oplus b$ e $a + b$ sono entrambi pari o entrambi dispari.
3. Dimostra che se $a \oplus b \oplus c = 0$, allora il più grande tra $a$, $b$ e $c$ è al massimo la somma degli altri due.
:::

::: exercise exr:cgt-dominoes {level=2}
Due giocatori mettono a turno tessere del domino su una scacchiera di $m$ righe e $n$ colonne. Ogni tessera copre due caselle libere che condividono un lato, e il giocatore che non può mettere una tessera perde. Dimostra che il secondo giocatore vince quando $m$ e $n$ sono entrambi pari, e che il primo giocatore vince quando $m$ è pari e $n$ è dispari.
:::

::: exercise exr:cgt-pegs-small {level=2}
Prendi $n = 4$ e $k = 2$ nella @prop:cgt-pegs. Per ciascuna delle quattro prime mosse di Alice, indica la risposta di Bob data dalla dimostrazione, e porta il gioco fino alla fine. Poi prendi $n = 5$ e $k = 2$, e trova tutte le prime mosse vincenti di Alice con una ricerca.
:::

::: exercise exr:cgt-sum-values {level=2}
Una posizione è la somma di un mucchio di 11 sassi nel gioco di sottrazione con $S = \{1, 2\}$ e un mucchio di 12 sassi nel gioco di sottrazione con $S = \{1, 3, 4\}$. Trova il valore di Grundy della somma e tutte le mosse vincenti.
:::

::: exercise exr:cgt-hex-small {level=2}
Numera le righe di una scacchiera di Hex da 0 in alto e le caselle di ogni riga da 0 a sinistra. Ogni riga è spostata di mezza casella verso destra rispetto alla riga superiore, come nella @fig:cgt-hex, così la casella $(r, c)$ tocca $(r, c \pm 1)$, $(r - 1, c)$, $(r - 1, c + 1)$, $(r + 1, c - 1)$ e $(r + 1, c)$. Il primo giocatore unisce il lato superiore e quello inferiore.

1. Sulla scacchiera di 2 righe, trova una prima mossa vincente e le risposte che seguono.
2. Sulla scacchiera di 3 righe, dimostra che il primo giocatore vince con un primo sasso al centro $(1, 1)$.
:::

::: exercise exr:cgt-rook-queen {level=2}
Una torre si trova nella casella $(a, b)$ di una scacchiera grande, con colonne e righe numerate da 0 in basso a sinistra. Una mossa la sposta di un numero positivo qualsiasi di caselle verso sinistra o verso il basso. Il giocatore che non può muovere perde.

1. Dimostra che questo gioco è Nim con due mucchi, e trova le sue posizioni P.
2. Ora una regina si trova in $(a, b)$, e può anche muoversi di un numero qualsiasi di caselle in diagonale verso il basso e verso sinistra. Dimostra che questo gioco è il gioco di Wythoff, e trova una mossa vincente da $(9, 14)$.
:::

::: exercise exr:cgt-grundy-code {level=2 compute=true}
Usa il programma examples/D11/grundy, con la funzione `Subtraction`, per calcolare i valori di Grundy del gioco di sottrazione con $S = \{2, 5, 6\}$ per i mucchi da 0 a 40. Trova il periodo e dimostralo con il test dopo il @lem:cgt-subtraction-period.
:::

::: exercise exr:cgt-nim-player {level=2 compute=true}
Scrivi un programma che gioca a Nim contro una persona. Legge i mucchi e, al proprio turno, usa la funzione `NimMove` di examples/D11/grundy. Quando nessuna mossa vince, prende un sasso dal mucchio più grande e aspetta un errore. Provalo partendo dai mucchi 3, 4 e 5, sia come primo sia come secondo giocatore.
:::

::: exercise exr:cgt-misere {level=3}
Nel Nim *misère* le regole sono quelle di Nim, ma il giocatore che prende l'ultimo sasso perde. Supponi che una posizione abbia almeno un sasso. Dimostra che è una posizione P esattamente in due casi: o qualche mucchio ha almeno 2 sassi e la nim-somma è 0, oppure ogni mucchio ha al massimo 1 sasso e il numero di mucchi da 1 sasso è dispari.
:::

::: exercise exr:cgt-staircase {level=3}
Dimostra l'affermazione alla fine della Sezione 4 sulle monete in fila: con gli spazi $g_1, g_2, \dots$ definiti lì, una posizione è una posizione P esattamente quando $g_1 \oplus g_3 \oplus g_5 \oplus \dots = 0$.
:::

::: exercise exr:cgt-two-moves {level=3}
Sia $1 \le a < b$ e considera il gioco di sottrazione con $S = \{a, b\}$. Sia $r$ il resto della divisione di $n$ per $a + b$. Dimostra che il mucchio $n$ è una posizione P esattamente quando $r < b$ e il resto della divisione di $r$ per $2a$ è minore di $a$. Verifica la regola con l'@exr:cgt-sub-25.
:::

::: exercise exr:cgt-wythoff-mex {level=3}
Calcola i valori di Grundy delle posizioni $(a, b)$ del gioco di Wythoff con $a, b \le 5$. Poi dimostra che in ogni riga della tabella completa, le posizioni $(a, 0), (a, 1), (a, 2), \dots$ per un $a$ fissato, ogni numero naturale compare esattamente una volta.
:::

::: exercise exr:cgt-kayles-period {level=4 source=guy1956}
Sia $n_0 \ge 0$ e $p \ge 1$, e supponi che $K(n + p) = K(n)$ per ogni $n$ con $n_0 \le n < 2 n_0 + p + 2$. Dimostra che $K(n + p) = K(n)$ per ogni $n \ge n_0$. Poi usa il programma examples/D11/grundy per verificare la condizione con $n_0 = 71$ e $p = 12$, e concludi che i valori di Kayles hanno periodo 12 da 71 in poi [@guy1956].
:::

::: exercise exr:cgt-hex-theorem {level=4 source=gale1979}
Dimostra il @thm:cgt-hex: su una scacchiera di Hex piena, esattamente uno dei due giocatori ha una catena che unisce i lati [@gale1979].
:::

## Approfondimenti

- Le dimostrazioni del @thm:cgt-chomp e della @prop:cgt-hex-first mostrano che esiste una strategia vincente, ma non la danno. Discuti con un amico se una dimostrazione così è utile a un giocatore, e che cosa dice sul gioco.
- Insegna Nim a un amico con tre mucchi di monete. Gioca qualche partita in cui vinci da ogni posizione N, poi chiedi al tuo amico di dedurre la tua regola dalle forme binarie dei mucchi.
- Un piccolo progetto: usa il programma examples/D11/grundy per calcolare i valori di un gioco tuo in cui una mossa può dividere un mucchio, come in Kayles. Per esempio, gioca a Kayles con la regola che ogni mossa deve abbattere due birilli vicini. Cerca un periodo, più lungo di quello di Kayles, e verificalo come nell'@exr:cgt-kayles-period.
