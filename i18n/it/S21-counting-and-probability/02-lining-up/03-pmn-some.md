---
title: "Alcuni oggetti in ordine"
source: content/S21-counting-and-probability/02-lining-up/03-pmn-some.md
source_hash: "55961bbe"
translator: agent
reviewed_by: ""
---

Otto corridori partecipano a una finale. I primi tre ricevono una medaglia d'oro, una d'argento e una di bronzo. In quanti modi le medaglie possono essere assegnate ai corridori, se non ci sono pari merito?

La medaglia d'oro può andare a uno qualsiasi degli 8 corridori. Per ogni vincitore dell'oro, la medaglia d'argento può andare a uno degli altri 7 corridori. Poi la medaglia di bronzo può andare a uno dei 6 corridori rimasti. Per il @cor:mpr-steps ci sono $8 \cdot 7 \cdot 6 = 336$ modi. Qui mettiamo in ordine solo 3 degli 8 corridori.

::: definition def:pmn-permutation (Disposizione di k oggetti su n)
Sia $S$ un insieme di $n$ oggetti e sia $0 \le k \le n$. Una **disposizione** di $k$ oggetti di $S$ è un elenco di $k$ oggetti distinti di $S$, in un ordine determinato.
:::

I risultati della finale sono le disposizioni di 3 oggetti dell'insieme degli 8 corridori. Una permutazione di $S$, come nella @sec:pmn-orders, è una disposizione di tutti gli $n$ oggetti di $S$.

## Il numero delle disposizioni

::: theorem thm:pmn-some (Numero di disposizioni)
Sia $0 \le k \le n$. Il numero di disposizioni di $k$ oggetti di un insieme di $n$ oggetti è
$$ n \cdot (n - 1) \cdots (n - k + 1) = \frac{n!}{(n - k)!}. $$
Il prodotto a sinistra ha $k$ fattori. Per $k = 0$ è il prodotto vuoto, che vale 1.
:::

::: proof
Riempiamo le $k$ posizioni dell'elenco da sinistra a destra. Per ogni modo di riempire le prime $j - 1$ posizioni, nella posizione $j$ può stare uno qualsiasi dei $n - (j - 1)$ oggetti non ancora usati. Per il @cor:mpr-steps il numero degli elenchi è il prodotto dei numeri $n, n - 1, \dots, n - k + 1$. Per $k = 0$ c'è un solo elenco, quello vuoto.

Per la seconda forma, scriviamo $n!$ come prodotto dei fattori da $n$ a $n - k + 1$ e dei fattori da $n - k$ a 1:
$$ n! = \bigl(n \cdot (n - 1) \cdots (n - k + 1)\bigr) \cdot (n - k)!. $$
Dividiamo entrambi i membri per $(n - k)!$.
:::

Per $k = n$ il teorema dà $\frac{n!}{0!} = n!$, il numero delle permutazioni. Per $k = 1$ dà $n$, perché un elenco di un solo oggetto è un oggetto.

Le due forme servono per scopi diversi. Il prodotto è più comodo per un calcolo: le disposizioni di 3 oggetti su 100 sono $100 \cdot 99 \cdot 98 = 970\,200$ e nessuno ha bisogno di calcolare $100!$. Il quoziente di fattoriali è più adatto all'algebra, come nel Capitolo 3.

::: example ex:pmn-officers (Le cariche di un club)
Un club di 20 soci elegge un presidente, un segretario e un tesoriere. Devono essere tre persone diverse. In quanti modi il club può assegnare le tre cariche?

Un risultato è un elenco di 3 soci distinti: prima il presidente, poi il segretario, poi il tesoriere. L'ordine conta, perché Ana come presidente e Bo come segretario non dà lo stesso risultato di Bo come presidente e Ana come segretario. Per il @thm:pmn-some ci sono $20 \cdot 19 \cdot 18 = 6840$ risultati.
:::

::: example ex:pmn-digits (Numeri con cifre diverse)
Quanti numeri di 4 cifre si possono formare con le cifre da 1 a 9, se nessuna cifra si ripete?

Un numero è una disposizione di 4 cifre tra le 9 disponibili. Quindi ci sono $9 \cdot 8 \cdot 7 \cdot 6 = 3024$ numeri. Confronta con l'@ex:mpr-codes, dove la cifra 0 era ammessa.
:::

## Quando l'ordine non conta

::: pitfall pit:pmn-order-matters (Un gruppo non è un elenco)
«Tre degli 8 corridori si qualificano per la prossima gara. In quanti modi si possono scegliere i tre?» La risposta non è 336. Un gruppo di tre corridori, come $\{A, B, C\}$, compare nell'elenco delle disposizioni 6 volte, come $ABC$, $ACB$, $BAC$, $BCA$, $CAB$ e $CBA$. Quindi il numero dei gruppi è $\frac{336}{6} = 56$. Usa le disposizioni solo quando l'ordine degli oggetti scelti conta. Il Capitolo 3 conta i gruppi.
:::

::: check chk:pmn-some
1. In quanti modi possono andare i primi due posti di una gara con 5 corridori, senza pari merito?
2. Calcola il numero delle disposizioni di 2 oggetti su 10 e di 10 oggetti su 10.
3. Quante stringhe di 3 lettere distinte si possono formare con le 26 lettere dell'alfabeto?
4. Quali di questi conteggi usano le disposizioni: (a) i codici di 4 cifre distinte per una serratura, (b) le squadre di 3 giocatori in una classe?
:::
