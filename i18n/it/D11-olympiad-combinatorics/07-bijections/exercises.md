---
title: Esercizi
source: content/D11-olympiad-combinatorics/07-bijections/exercises.md
source_hash: "b5a33c4f"
translator: agent
reviewed_by: ""
---

::: exercise exr:bij-compositions-k {level=1}
(a) Quante composizioni di 7 in 3 parti esistono? Quale composizione di 7 ha le barre dopo il secondo e il sesto punto, nella figura dell'@ex:bij-compositions? (b) Dimostra che le composizioni di $n$ in $k$ parti, ciascuna almeno 2, sono $\binom{n - k - 1}{k - 1}$. Togli 1 da ogni parte.
:::

::: exercise exr:bij-ones-twos {level=1}
Sia $f_n$ il numero delle composizioni di $n$ in parti dispari, e $g_n$ il numero delle composizioni di $n$ in parti 1 e 2, con $g_0 = 1$. (a) Sostituisci ogni parte dispari $2j + 1$ con una parte 1 seguita da $j$ parti 2. Dimostra che si ottiene una biiezione dalle composizioni di $n$ in parti dispari alle composizioni di $n$ in 1 e 2 che iniziano con 1, e quindi che $f_n = g_{n-1}$ per $n \ge 1$. (b) Dimostra che $g_n = g_{n-1} + g_{n-2}$ per $n \ge 2$, quindi i $g_n$ sono i numeri di Fibonacci $1, 1, 2, 3, 5, 8, \dots$. Verifica $f_5 = 5$ con un elenco.
:::

::: exercise exr:bij-catalan-read {level=1}
Usa le applicazioni della @sec:bij-catalan per la parola di Dyck $UDUUDD$. Trova il suo albero binario, il suo modo di mettere le parentesi in $abcd$ e la sua triangolazione del pentagono con vertici $0, 1, 2, 3, 4$. Trova la sua colonna nella @fig:bij-catalan-family.
:::

::: exercise exr:bij-cycle-small {level=1}
Trova i punti di partenza buoni di $1, 1, -1, 0, 1, -1, 1$ disposti lungo una circonferenza. Disegna la passeggiata delle somme parziali, come nella @fig:bij-cycle-lemma, e verifica che il numero dei punti di partenza buoni sia uguale alla somma.
:::

::: exercise exr:bij-glaisher-small {level=1}
Usa l'applicazione $g$ del @thm:bij-glaisher con $k = 2$. (a) Trova $g(7 + 3 + 3 + 1 + 1 + 1 + 1)$. (b) Trova la partizione $\lambda$ in parti dispari tale che $g(\lambda) = 8 + 4 + 3 + 2$.
:::

::: exercise exr:bij-franklin-eight {level=1}
Elenca le partizioni di 8 in parti distinte. Abbinalele con la mossa di Franklin, e verifica che $e(8) = o(8)$, come afferma il @thm:bij-pentagonal.
:::

::: exercise exr:bij-rotation-three {level=1}
Prendi $p = 3$ nella dimostrazione della @prop:bij-imo1995. (a) Trova le orbite di $\{1, 2, 5\}$ e di $\{3, 4, 6\}$, con le somme modulo 3. (b) Elenca gli 8 sottoinsiemi di $\{1, \dots, 6\}$ con 3 elementi e somma divisibile per 3.
:::

::: exercise exr:bij-imo1989-small {level=1}
Prendi $n = 2$ nella @prop:bij-imo1989, con i partner $1, 3$ e $2, 4$. Elenca le 8 permutazioni di $\{1, 2, 3, 4\}$ senza P, e trova l'immagine di ciascuna con l'applicazione $f$ della dimostrazione. Verifica che le 8 immagini siano diverse e che ciascuna abbia esattamente una coppia di partner adiacente.
:::

::: exercise exr:bij-ballot {level=2}
In un'elezione, il candidato A ottiene $a$ voti e il candidato B ottiene $b$ voti, con $a > b$. I voti vengono contati uno alla volta, in ordine casuale. (a) Usa la @prop:bij-good-words per dimostrare che A è sempre in testa durante lo spoglio con probabilità $(a - b)/(a + b)$. (b) Elenca gli ordini per $a = 3$ e $b = 2$, e verifica il valore $1/5$. (c) Confronta la dimostrazione con quella del @thm:ballot per riflessione.
:::

::: exercise exr:bij-ternary {level=2}
Un albero ternario è una foglia, oppure un nodo interno con un sottoalbero sinistro, uno centrale e uno destro, ciascuno un albero ternario. (a) Dimostra che un albero ternario con $n$ nodi interni ha $2n + 1$ foglie. (b) Leggi l'albero in ordine anticipato: la radice, poi il sottoalbero sinistro, quello centrale e quello destro. Scrivi $1$ per una foglia e $-2$ per un nodo interno, poi inverti la parola. Dimostra che si tratta di una biiezione dagli alberi ternari con $n$ nodi interni alle parole con $2n + 1$ lettere $1$ e $n$ lettere $-2$ le cui somme parziali sono tutte positive. (c) Usa il @thm:bij-cycle-lemma per dimostrare che esistono $\frac{1}{2n + 1} \binom{3n}{n}$ alberi di questo tipo. Verifica i casi $n = 1$ e $n = 2$ disegnando gli alberi.
:::

::: exercise exr:bij-handshakes {level=2}
Attorno a un tavolo rotondo sono sedute $2n$ persone, numerate $1, \dots, 2n$ in ordine. Si stringono la mano a coppie, tutte nello stesso istante, e nessun braccio ne incrocia un altro. Scorri il tavolo dalla persona 1, e scrivi $U$ per una persona il cui partner arriva dopo e $D$ per una persona il cui partner arriva prima. Dimostra che si ottiene una biiezione con le parole di Dyck di lunghezza $2n$, quindi il numero dei modi è $C_n$. Disegna i 5 modi per $n = 3$.
:::

::: exercise exr:bij-staircase {level=2}
(a) Sia $k \ge 1$. Dimostra che le partizioni di $n$ in $k$ parti distinte sono tante quante le partizioni di $n - \binom{k}{2}$ in esattamente $k$ parti. Togli $k - 1, k - 2, \dots, 1, 0$ caselle dalle righe del diagramma. (b) Verifica per $n = 10$ e $k = 3$ con due elenchi.
:::

::: exercise exr:bij-surjection-zero {level=2}
Siano $m, n \ge 1$. Sia $X$ l'insieme delle coppie $(S, h)$, dove $S \subseteq [n]$ e $h$ è un'applicazione da $[m]$ a $[n] \setminus S$, con segno $(-1)^{\lvert S \rvert}$. (a) Dimostra che la somma dei segni è $\sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)^m$. (b) Sia $\varphi$ l'applicazione che mette in $S$ il più piccolo elemento di $[n]$ che non è un valore di $h$, oppure lo toglie da $S$. Dimostra che $\varphi$ è un'involuzione che inverte il segno, e trova i suoi punti fissi. (c) Deduci che la somma è 0 per $m < n$ e $n!$ per $m = n$.
:::

::: exercise exr:bij-subset-sums-p {level=2}
Sia $p$ un primo dispari. Dimostra che il numero dei sottoinsiemi di $\{1, 2, \dots, p\}$, di qualsiasi cardinalità, la cui somma è divisibile per $p$ è $(2^p - 2)/p + 2$. Usa la traslazione che aggiunge 1 a ogni elemento, con $p + 1$ letto come 1. Verifica i valori 4 e 8 per $p = 3$ e $p = 5$ con elenchi.
:::

::: exercise exr:bij-binary-partitions {level=2}
Sia $b(n)$ il numero delle partizioni di $n$ in potenze di 2, con $b(0) = 1$. (a) Dimostra che $b(2m + 1) = b(2m)$ per $m \ge 0$. Usa una parte 1. (b) Dimostra che $b(2m) = b(2m - 1) + b(m)$ per $m \ge 1$. Distingui se c'è o no una parte 1, e dimezza le parti quando non c'è. (c) Calcola $b(n)$ per $n \le 10$, ed elenca le 6 partizioni di 6.
:::

::: exercise exr:bij-compute {level=2 compute=true}
Scrivi un programma che verifichi i conteggi di questo capitolo per forza bruta. (a) Per le lampade della @prop:bij-lamps, calcola $N$ e $M$ per $n = 2, 3$ e $k = n, n + 2, n + 4$, e verifica $N = 2^{k - n} M$. (b) Per la @prop:bij-imo1995, conta i sottoinsiemi buoni per $p = 3, 5, 7$. (c) Conta le parole di Dyck di lunghezza $2n$ per $n \le 10$, e confronta con $\binom{2n}{n}/(n + 1)$.
:::

::: exercise exr:bij-chung-feller {level=3}
Una parola con $n$ lettere $U$ e $n$ lettere $D$ è un cammino dall'altezza 0 all'altezza 0. Un passo è sotto l'asse quando scende sotto l'altezza 0 in uno dei suoi estremi. Dimostra che per ogni $j = 0, 1, \dots, n$, esattamente $C_n$ delle $\binom{2n}{n}$ parole hanno $2j$ passi sotto l'asse.
:::

::: exercise exr:bij-imo2002 {level=3}
Sia $n \ge 1$ e sia $S$ l'insieme dei punti $(h, k)$ con $h, k \ge 0$ interi e $h + k < n$. Ogni punto di $S$ è rosso o blu, in modo che se $(h, k)$ è rosso e $h' \le h$, $k' \le k$, allora $(h', k')$ è rosso. Un insieme di tipo 1 è un insieme di $n$ punti blu con prime coordinate diverse, e un insieme di tipo 2 è un insieme di $n$ punti blu con seconde coordinate diverse. Dimostra che il numero degli insiemi di tipo 1 è uguale al numero degli insiemi di tipo 2 [@imo2002].
:::

::: exercise exr:bij-even-derangements {level=3}
Sia $d_n$ il numero delle dismutazioni pari di $[n]$ meno quello delle dispari. (a) Segui il segno di una permutazione lungo la dimostrazione della @prop:bij-derangement-recurrence, e mostra che $d_n = -(n - 1)(d_{n-1} + d_{n-2})$ per $n \ge 2$, con $d_0 = 1$ e $d_1 = 0$. (b) Deduci che $d_n = (-1)^{n-1} (n - 1)$ per $n \ge 1$. (c) Verifica per $n = 4$ con le 9 dismutazioni di $[4]$.
:::

::: exercise exr:bij-imo1989-bonferroni {level=3}
Questo esercizio dà una seconda dimostrazione della @prop:bij-imo1989. Sia $A_i$ l'insieme delle permutazioni di $\{1, \dots, 2n\}$ in cui $i$ e $i + n$ sono adiacenti. (a) Dimostra che $\lvert \bigcup_i A_i \rvert \ge \sum_i \lvert A_i \rvert - \sum_{i < j} \lvert A_i \cap A_j \rvert$. Guarda quante volte il secondo membro conta una permutazione che appartiene esattamente a $t$ degli insiemi. (b) Calcola $\lvert A_i \rvert$ e $\lvert A_i \cap A_j \rvert$, e mostra che più della metà delle $(2n)!$ permutazioni ha P.
:::

::: exercise exr:bij-k-subsets-shift {level=3}
Sia $n \ge 2$ e $1 \le k < n$, con $\gcd(k, n) = 1$. (a) Dimostra che per ogni $r$, esattamente $\binom{n}{k}/n$ sottoinsiemi di $k$ elementi di $\{0, 1, \dots, n - 1\}$ hanno somma che dà resto $r$ modulo $n$. Usa la traslazione che aggiunge 1 modulo $n$ a ogni elemento. (b) Dimostra con l'elenco dei sottoinsiemi di 2 elementi di $\{0, 1, 2, 3\}$ che la condizione $\gcd(k, n) = 1$ non si può eliminare.
:::

::: exercise exr:bij-lamps-count {level=3}
Sia $M$ il numero delle sequenze di $k$ cambi di stato delle lampade $1, \dots, n$ in cui ogni lampada cambia stato un numero dispari di volte, come nella @prop:bij-lamps. Mostra che
$$ M = \frac{1}{2^n} \sum_{j=0}^{n} (-1)^j \binom{n}{j} (n - 2j)^k . $$
Verifica i valori $M = 8$ per $n = 2$, $k = 4$ e $M = 60$ per $n = 3$, $k = 5$.
:::

::: exercise exr:bij-hook {level=4 source=frame1954}
Una partizione $\lambda$ di $n$ ha un diagramma di $n$ caselle. Un riempimento standard scrive i numeri $1, \dots, n$ nelle caselle, uno in ciascuna, in modo che crescano lungo ogni riga verso destra e lungo ogni colonna verso il basso. L'uncino di una casella è la casella stessa, le caselle alla sua destra nella sua riga e le caselle sotto di essa nella sua colonna, e $h(c)$ è il suo numero di caselle. Dimostra che il numero dei riempimenti standard è $n! / \prod_c h(c)$. Verifica che la forma $n + n$, con due righe di $n$ caselle, dà $C_n$.
:::

## Approfondimenti

- In questo capitolo una biiezione ha dimostrato un'identità che una ricorrenza o una funzione generatrice avevano già dimostrato. Discuti con un amico che cosa aggiunge la biiezione rispetto all'altra dimostrazione. Usa i numeri di Catalan e il teorema pentagonale come esempi.
- Insegna il @thm:bij-cycle-lemma a un amico con una passeggiata disegnata su carta a quadretti, come nella @fig:bij-cycle-lemma. Lascia che il tuo amico trovi i punti di partenza buoni a occhio prima che tu dia la dimostrazione.
- Un piccolo progetto: estendi il programma `examples/D11/catalan` con un'applicazione dalle parole di Dyck alle strette di mano dell'@exr:bij-handshakes, e verificala su tutte le parole con $n \le 8$. Poi aggiungi la mossa di Franklin, e verifica il @thm:bij-pentagonal per $n \le 50$.
