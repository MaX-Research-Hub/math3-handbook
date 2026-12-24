---
title: "La regola di Tartaglia"
source: content/S21-counting-and-probability/04-pascals-triangle/02-pas-rule.md
source_hash: "0e1c211e"
translator: agent
reviewed_by: ""
---

Nella @fig:pas-opening ogni numero all'interno di una riga è la somma dei due numeri che gli stanno sopra. Con i coefficienti binomiali, i due numeri sopra la posizione $k$ della riga $n$ si trovano nelle posizioni $k - 1$ e $k$ della riga $n - 1$. L'equazione che lega questi tre numeri è la **regola di Tartaglia**.

::: theorem thm:pas-rule (Regola di Tartaglia)
Siano $n$ e $k$ numeri interi con $1 \le k \le n - 1$. Allora
$$ \binom{n}{k} = \binom{n - 1}{k - 1} + \binom{n - 1}{k}. $$
:::

::: proof
Cominciamo con una dimostrazione per conteggio. Sia $S$ un insieme di $n$ oggetti e fissiamo un oggetto $x$ in $S$. Dividiamo i sottoinsiemi di $k$ elementi di $S$ in due gruppi.

Il primo gruppo contiene i sottoinsiemi che contengono $x$. Un sottoinsieme di questo tipo ha altri $k - 1$ elementi, scelti tra gli $n - 1$ oggetti diversi da $x$. Quindi il primo gruppo ha $\binom{n - 1}{k - 1}$ sottoinsiemi.

Il secondo gruppo contiene i sottoinsiemi che non contengono $x$. Un sottoinsieme di questo tipo ha tutti i suoi $k$ elementi tra gli $n - 1$ oggetti diversi da $x$. Quindi il secondo gruppo ha $\binom{n - 1}{k}$ sottoinsiemi.

Ogni sottoinsieme appartiene esattamente a un gruppo. Per il principio di addizione (@thm:mpr-addition) il numero totale dei sottoinsiemi è la somma dei due numeri. Questo numero è anche $\binom{n}{k}$.

Passiamo alla dimostrazione algebrica. Per il @thm:cmb-formula, e con $k! = k \cdot (k - 1)!$ e $(n - k)! = (n - k) \cdot (n - k - 1)!$,
$$ \binom{n - 1}{k - 1} = \frac{(n - 1)!}{(k - 1)! \, (n - k)!} = \frac{(n - 1)! \cdot k}{k! \, (n - k)!}, \qquad \binom{n - 1}{k} = \frac{(n - 1)!}{k! \, (n - k - 1)!} = \frac{(n - 1)! \cdot (n - k)}{k! \, (n - k)!}. $$
Le due frazioni hanno lo stesso denominatore, quindi
$$ \binom{n - 1}{k - 1} + \binom{n - 1}{k} = \frac{(n - 1)! \cdot (k + n - k)}{k! \, (n - k)!} = \frac{(n - 1)! \cdot n}{k! \, (n - k)!} = \frac{n!}{k! \, (n - k)!} = \binom{n}{k}. $$
:::

La dimostrazione per conteggio spiega perché la regola è vera. La dimostrazione algebrica la verifica con la formula.

::: example ex:pas-committee (Un comitato con o senza Ana)
Un club ha 10 membri e Ana è una di essi. Un comitato di 4 membri contiene Ana oppure no. Con Ana, scegliamo altri 3 membri tra i restanti 9 membri, in $\binom{9}{3} = 84$ modi. Senza Ana, scegliamo tutti e 4 i membri tra gli altri 9 membri, in $\binom{9}{4} = 126$ modi. Quindi ci sono $84 + 126 = 210$ comitati, e $\binom{10}{4} = 210$.
:::

## Il triangolo delle somme

Ora possiamo rispondere alla domanda dell'inizio del capitolo.

::: corollary cor:pas-sums (Il triangolo delle somme)
Costruiamo righe di numeri come nella @fig:pas-opening: la riga 0 è il numero 1, ogni riga inizia e finisce con 1, e ogni altro numero è la somma dei due numeri che gli stanno sopra. Allora il numero nella posizione $k$ della riga $n$ è $\binom{n}{k}$.
:::

::: proof
Usiamo l'induzione su $n$. La riga 0 è $1 = \binom{0}{0}$. Sia $n \ge 1$ e supponiamo che la riga $n - 1$ contenga i numeri $\binom{n - 1}{0}, \dots, \binom{n - 1}{n - 1}$. Gli estremi della riga $n$ sono $1 = \binom{n}{0}$ e $1 = \binom{n}{n}$. Per $1 \le k \le n - 1$, il numero nella posizione $k$ della riga $n$ è $\binom{n - 1}{k - 1} + \binom{n - 1}{k}$, e questo è $\binom{n}{k}$ per il @thm:pas-rule.
:::

Quindi possiamo trovare i coefficienti binomiali solo con addizioni. Per le prime righe spesso si fa prima così che con la formula.

::: example ex:pas-row-ten (La riga 10 dalla riga 9)
La riga 9 è $1, 9, 36, 84, 126, 126, 84, 36, 9, 1$. Somma ogni coppia di vicini:
$$ 1, \ \ 1 + 9 = 10, \ \ 9 + 36 = 45, \ \ 36 + 84 = 120, \ \ 84 + 126 = 210, \ \ 126 + 126 = 252, \ \ \dots $$
Per simmetria, la riga 10 è $1, 10, 45, 120, 210, 252, 210, 120, 45, 10, 1$. Quindi $\binom{10}{4} = 210$, come nell'@ex:pas-committee.
:::

La regola spiega anche l'@ex:pas-row-sums. Ogni numero della riga $n - 1$ viene sommato in due numeri della riga $n$: quello sotto a sinistra e quello sotto a destra. Quindi la somma della riga $n$ è il doppio della somma della riga $n - 1$.

::: pitfall pit:pas-rule-ends (La regola vale per i numeri interni di una riga)
La regola di Tartaglia richiede $1 \le k \le n - 1$. Per $k = 0$ il secondo membro ha $\binom{n - 1}{-1}$, e un insieme non ha sottoinsiemi con $-1$ elementi. Gli estremi di ogni riga sono 1 per definizione, non per la regola. Inoltre, i due numeri che sommiamo stanno nella riga $n - 1$, non nella riga $n$: nella regola, i due coefficienti a secondo membro hanno in alto $n - 1$.
:::

::: check chk:pas-rule
1. $\binom{11}{4} = 330$ e $\binom{11}{5} = 462$. Trova $\binom{12}{5}$.
2. Scrivi la riga 11 del triangolo a partire dalla riga 10.
3. Una classe di 15 studenti contiene Bo. Quante squadre di 6 studenti contengono Bo? Quante no? Verifica che la somma sia $\binom{15}{6} = 5005$.
:::
