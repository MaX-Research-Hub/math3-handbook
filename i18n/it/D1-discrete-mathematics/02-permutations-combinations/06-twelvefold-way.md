---
title: Il metodo dei dodici modi
source: content/D1-discrete-mathematics/02-permutations-combinations/06-twelvefold-way.md
source_hash: "00c0cf88"
translator: agent
reviewed_by: ""
---

La maggior parte dei conteggi di questo capitolo colloca $k$ palline in $n$ scatole. Una parola di lunghezza $k$ su $n$ lettere colloca la pallina $i$ nella scatola $w_i$. Un sottoinsieme di $k$ elementi di $[n]$ colloca $k$ palline identiche in $n$ scatole, al massimo una pallina per scatola. Una scatola di ciambelle colloca 6 palline identiche (le ciambelle) in 4 scatole (i tipi). Questa sezione raccoglie questi conteggi in un'unica tabella, detta metodo dei dodici modi, in inglese «twelvefold way», e dovuta a G.-C. Rota [@stanley2012, Sezione 1.9].

## Tre domande

Sia $K$ un insieme di $k$ palline e $N$ un insieme di $n$ scatole. Un collocamento è una funzione $f \colon K \to N$, che colloca la pallina $x$ nella scatola $f(x)$. Tre domande fissano il problema.

1. Le palline sono diverse o identiche?
2. Le scatole sono diverse o identiche?
3. Ogni collocamento è ammesso, oppure al massimo una pallina per scatola (una $f$ iniettiva), oppure almeno una pallina per scatola (una $f$ suriettiva)?

Palline identiche significa che due collocamenti sono uguali quando uno si ottiene dall'altro con una permutazione delle palline. Allora conta solo il numero di palline in ogni scatola. Scatole identiche significa che due collocamenti sono uguali quando uno si ottiene dall'altro con una permutazione delle scatole. Allora conta solo il modo in cui le palline sono raggruppate. Le domande danno $2 \cdot 2 \cdot 3 = 12$ problemi.

## La tabella

La @fig:twelvefold-way dà i dodici conteggi. In essa, $S(k, j)$ è il numero di modi per dividere un insieme di $k$ elementi in $j$ blocchi non vuoti, un numero di Stirling di seconda specie. Il numero $p_j(k)$ conta i modi per scrivere $k$ come somma di esattamente $j$ interi positivi senza tenere conto dell'ordine, le partizioni di $k$ in $j$ parti. La parentesi $[k \le n]$ vale 1 quando $k \le n$ e 0 altrimenti.

::: figure fig:twelvefold-way {fig=d1-twelvefold-way width=1.0}
Il metodo dei dodici modi: il numero di modi per collocare $k$ palline in $n$ scatole. Le righe indicano se le palline e le scatole sono diverse (D) o identiche (I). Le colonne indicano se ogni collocamento è ammesso, al massimo una pallina per scatola, o almeno una pallina per scatola. Le celle ombreggiate sono dimostrate nei Capitoli 1 e 2; ogni altra cella indica il capitolo che la dimostra.
:::

Sette celle derivano da questo capitolo e dal Capitolo 1. Per le prime due righe, tutte le celle tranne le suriezioni della prima riga sono dimostrate:

- palline diverse, scatole diverse, ogni collocamento: le funzioni da $K$ a $N$, $n^k$ per il @thm:count-functions;
- palline diverse, scatole diverse, al massimo una per scatola: le iniezioni, $n^{\underline{k}}$ per il @thm:count-injections;
- palline identiche, scatole diverse, ogni collocamento: $k$-multinsiemi su $N$, per il @thm:stars-and-bars;
- palline identiche, scatole diverse, al massimo una per scatola: $k$-sottoinsiemi di $N$, per il @thm:count-combinations;
- palline identiche, scatole diverse, almeno una per scatola: soluzioni positive di $x_1 + \cdots + x_n = k$, per il @cor:sel-positive.

Le due celle $[k \le n]$ sono le altre due delle sette. Se le scatole sono identiche e ciascuna contiene al massimo una pallina, tutti i collocamenti appaiono uguali: $k$ scatole con una pallina ciascuna e le restanti vuote. Quindi c'è un solo collocamento se $k \le n$ e nessuno altrimenti.

Le altre celle richiedono strumenti dei capitoli successivi. Una suriezione da $K$ a $N$ suddivide $K$ negli $n$ blocchi non vuoti $f^{-1}(y)$, uno per ogni scatola $y$. Dimenticando i nomi delle scatole si ottiene una partizione di $K$ in $n$ blocchi, e ogni partizione di questo tipo deriva da $n!$ suriezioni, una per ogni modo di dare un nome ai blocchi. Per la regola del prodotto, le suriezioni sono in numero $n! \, S(k, n)$. Il Capitolo 5 conta le suriezioni con inclusione-esclusione e trova così una formula per $S(k, n)$. Il Capitolo 8 studia $S(k, n)$ e $p_n(k)$, e il Capitolo 7 trova $p_n(k)$ con le funzioni generatrici. Le celle nella colonna «ogni collocamento» delle ultime due righe sommano le celle relative a $1, 2, \dots, n$ scatole non vuote, per la regola della somma.

::: example ex:sel-small-table (Tre palline, due scatole)
Sia $k = 3$ e $n = 2$. Palline diverse in scatole diverse: $2^3 = 8$ collocamenti, di cui $8 - 2 = 6$ non lasciano nessuna scatola vuota. Palline identiche: $\binom{4}{3} = 4$ collocamenti (3 e 0, 2 e 1, 1 e 2, 0 e 3), di cui $\binom{2}{1} = 2$ sono suriettivi. Palline diverse in scatole identiche, almeno una per scatola: una scatola contiene una pallina e l'altra due, quindi $S(3, 2) = 3$, e infatti $2! \cdot 3 = 6$. Palline e scatole identiche, almeno una per scatola: solo $3 = 2 + 1$, quindi $p_2(3) = 1$.
:::

::: pitfall pit:sel-which-cell (Trova prima la cella)
Un problema formulato a parole di rado dice esplicitamente «palline» e «scatole». Decidi che cosa fa la parte delle palline e che cosa quella delle scatole, poi rispondi alle tre domande, e solo dopo calcola. «Dai 5 dolci identici a 3 bambini» ha palline identiche e scatole diverse. «Dividi 6 persone in 2 squadre senza nomi» ha palline diverse e scatole identiche, almeno una per scatola.
:::

::: check chk:sel-twelvefold
1. Quale cella conta i modi per inserire 4 lettere diverse in 3 cassette postali diverse, senza che nessuna cassetta resti vuota?
2. Quale cella conta i modi per dividere 8 monete identiche tra 3 persone? Calcola il valore.
3. Usa la tabella per contare i modi per collocare 4 palline identiche in 4 scatole identiche, al massimo una per scatola.
:::
