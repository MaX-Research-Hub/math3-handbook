---
title: Selezioni
source: content/D1-discrete-mathematics/02-permutations-combinations/02-selections.md
source_hash: "83428e7d"
translator: agent
reviewed_by: ""
---

Un comitato di 3 persone scelto tra 8 non ha né oro né bronzo: conta solo l'insieme dei membri. L'introduzione ha contato questi insiemi prima contando i podi e poi dividendo per le 6 disposizioni di ogni insieme. Questa sezione trasforma quella divisione in una dimostrazione per doppio conteggio.

## Combinazioni

::: definition def:combination (Combinazione)
Sia $A$ un insieme finito e $k \ge 0$ un intero. Una **combinazione** di $k$ elementi di $A$, detta anche $k$-sottoinsieme di $A$, è un sottoinsieme di $A$ con esattamente $k$ elementi. Scrivi $\binom{A}{k}$ per l'insieme di tutti i $k$-sottoinsiemi di $A$.
:::

::: lean def:combination
:::

I 2-sottoinsiemi di $[4]$ sono $\{1,2\}$, $\{1,3\}$, $\{1,4\}$, $\{2,3\}$, $\{2,4\}$ e $\{3,4\}$, sei in tutto. Una disposizione di 2 elementi come 31 dà il 2-sottoinsieme $\{1, 3\}$, e lo stesso vale per 13. Ogni 2-sottoinsieme deriva da 2 disposizioni, e ci sono $4^{\underline{2}} = 12$ disposizioni, quindi $12 / 2 = 6$ sottoinsiemi.

::: theorem thm:count-combinations (Conteggio delle combinazioni)
Sia $A$ un insieme finito con $n$ elementi e sia $0 \le k \le n$. Allora
$$ \left\lvert \binom{A}{k} \right\rvert = \frac{n^{\underline{k}}}{k!} = \frac{n!}{k! \, (n - k)!} . $$ {#eq:sel-combinations}
:::

::: proof
Sia $W$ l'insieme delle disposizioni di $k$ elementi di $A$, e sia $R \subseteq W \times \binom{A}{k}$ l'insieme delle coppie $(w, S)$ dove $S$ è l'insieme delle lettere di $w$. Contiamo $R$ in due modi (@thm:double-counting).

Ogni disposizione $w$ ha esattamente un insieme di lettere, e tale insieme ha $k$ elementi poiché le lettere di $w$ sono tutte diverse. Quindi ogni somma di riga è 1, e $\lvert R \rvert = \lvert W \rvert = n^{\underline{k}}$ per il @thm:count-injections.

Fissa un $k$-sottoinsieme $S$. Le disposizioni con insieme di lettere $S$ sono le parole di lunghezza $k$ su $S$ con tutte le lettere diverse, cioè le permutazioni di $S$ scritte come parole. Per il @thm:count-permutations ce ne sono $k!$. Quindi ogni somma di colonna è $k!$, e $\lvert R \rvert = k! \cdot \bigl\lvert \binom{A}{k} \bigr\rvert$.

I due conteggi sono uguali, quindi $\bigl\lvert \binom{A}{k} \bigr\rvert = n^{\underline{k}} / k!$. Infine $n^{\underline{k}} \cdot (n - k)! = n!$, poiché il prodotto $n (n-1) \cdots (n - k + 1)$ prosegue con $(n - k)(n - k - 1) \cdots 1$.
:::

::: lean thm:count-combinations
:::

Il numero nell'@eq:sel-combinations dipende solo da $n$ e $k$, e lo scriviamo $\binom{n}{k}$, che si legge «$n$ su $k$». F1, Capitolo 7, ha definito lo stesso simbolo mediante la regola di Tartaglia e i valori sul bordo. Il Capitolo 3 mostra che i due significati coincidono, quindi possiamo usare il simbolo fin d'ora. Per $k > n$ non esistono $k$-sottoinsiemi, e poni $\binom{n}{k} = 0$, in accordo con $n^{\underline{k}} / k!$ poiché $n^{\underline{k}} = 0$.

La dimostrazione è uno schema che ritorna molte volte. Quando ogni oggetto di un insieme $Y$ è formato da esattamente $m$ oggetti di un insieme $X$, e ogni oggetto di $X$ dà esattamente un oggetto di $Y$, allora $\lvert Y \rvert = \lvert X \rvert / m$. Qui $X$ è l'insieme delle disposizioni, $Y$ l'insieme dei sottoinsiemi e $m = k!$. La Sezione 5 enuncia questa regola in generale.

::: example ex:sel-committees (Comitati e mani)
Un comitato di 4 persone scelto in una classe di 10 può essere formato in $\binom{10}{4} = \frac{10 \cdot 9 \cdot 8 \cdot 7}{4 \cdot 3 \cdot 2 \cdot 1} = 210$ modi. Una mano da poker è un 5-sottoinsieme delle 52 carte, quindi ci sono
$$ \binom{52}{5} = \frac{52 \cdot 51 \cdot 50 \cdot 49 \cdot 48}{120} = 2\,598\,960 $$
mani. Un comitato di 4 persone con un presidente: scegli il comitato in 210 modi, poi il presidente tra i suoi 4 membri, per $210 \cdot 4 = 840$. Oppure scegli il presidente tra 10 persone e gli altri 3 tra le 9 rimaste, per $10 \cdot \binom{9}{3} = 10 \cdot 84 = 840$.
:::

I due conteggi dei comitati con un presidente coincidono, come devono. Una coppia di conteggi del genere dimostra un'identità, qui $4 \binom{10}{4} = 10 \binom{9}{3}$, e il Capitolo 3 dimostra molte identità in questo modo.

::: example ex:sel-complement-subsets (Scegliere chi resta)
Scegliere 7 persone su 10 per un viaggio equivale a scegliere le 3 che restano a casa. L'applicazione $S \mapsto [10] \setminus S$ è una biiezione da $\binom{[10]}{7}$ a $\binom{[10]}{3}$, quindi $\binom{10}{7} = \binom{10}{3} = 120$. In generale $\binom{n}{k} = \binom{n}{n-k}$, il che è chiaro anche dalla formula $n! / (k! (n-k)!)$.
:::

## Cammini reticolari

Un cammino reticolare da $(0, 0)$ a $(m, n)$ è una passeggiata sulla griglia intera che compie $m + n$ passi unitari, ciascuno verso est (E) o verso nord (N). Deve compiere esattamente $m$ passi E e $n$ passi N, in qualche ordine.

::: proposition prop:sel-lattice-paths (Conteggio dei cammini reticolari)
Siano $m, n \ge 0$. Il numero dei cammini reticolari da $(0, 0)$ a $(m, n)$ è $\binom{m + n}{m}$.
:::

::: proof
Registra un cammino come la parola dei suoi passi, una parola di lunghezza $m + n$ su $\{\mathrm{E}, \mathrm{N}\}$ con esattamente $m$ lettere E. Il cammino e la parola si determinano a vicenda, quindi si tratta di una biiezione. La parola è a sua volta determinata dall'insieme delle posizioni che contengono E, un sottoinsieme di $[m + n]$ con $m$ elementi, e ogni $m$-sottoinsieme dà una parola. Quindi il numero dei cammini è il numero degli $m$-sottoinsiemi di $[m + n]$, che è $\binom{m + n}{m}$ per il @thm:count-combinations.
:::

::: lean prop:sel-lattice-paths
:::

La @fig:lattice-paths(a) mostra un cammino e la sua parola.

::: figure fig:lattice-paths {fig=d1-lattice-paths width=0.9}
(a) Il cammino EENENE da $(0, 0)$ a $(4, 2)$ ha E nelle posizioni 1, 2, 4 e 6 della sua parola, quindi corrisponde al 4-sottoinsieme $\{1, 2, 4, 6\}$ di $[6]$. (b) Il numero dei cammini da $(0,0)$ a ogni punto della griglia, scritto nel punto stesso. Ogni numero è la somma dei numeri a sinistra e in basso, e l'angolo riceve $\binom{6}{4} = 15$.
:::

La parte (b) della @fig:lattice-paths mostra un altro modo di contare. Un cammino verso $(i, j)$ arriva oppure da $(i - 1, j)$ oppure da $(i, j - 1)$, e queste due categorie di cammini sono disgiunte. Quindi la regola della somma dà il numero in $(i, j)$ come somma dei numeri a sinistra e in basso. Questa è la regola di Tartaglia vista da un altro lato, e il Capitolo 3 segue questa idea.

::: example ex:sel-paths-through (Cammini attraverso un punto)
Su una griglia cittadina, una passeggiata da $(0, 0)$ a $(5, 3)$ lungo il percorso più breve è un cammino reticolare, quindi ci sono $\binom{8}{3} = 56$ passeggiate. Una passeggiata che passa dal bar in $(2, 1)$ è una passeggiata fino al bar seguita da una passeggiata dal bar a $(5, 3)$. La seconda parte è un cammino con 3 passi E e 2 passi N. La regola del prodotto dà $\binom{3}{1} \binom{5}{2} = 3 \cdot 10 = 30$ passeggiate attraverso il bar, e $56 - 30 = 26$ passeggiate che lo evitano.
:::

::: pitfall pit:sel-order-or-not (L'ordine conta?)
Le parole «scegliere», «selezionare» ed «eleggere» non ti dicono se l'ordine conta. Chiediti se due risultati con gli stessi membri in ordine diverso sono lo stesso risultato. Un comitato di 3 persone: stesso risultato, quindi $\binom{n}{3}$. Un presidente, un segretario e un tesoriere: risultati diversi, quindi $n^{\underline{3}}$. Quando alcuni membri hanno un ruolo e gli altri no, come in un comitato con un presidente, usa la regola del prodotto sulle due parti.
:::

::: check chk:sel-selections
1. Calcola $\binom{8}{3}$ e $\binom{8}{5}$. Perché sono uguali?
2. Una pizzeria offre 9 condimenti. Quante pizze con esattamente 3 condimenti diversi si possono ordinare?
3. Quanti cammini reticolari vanno da $(0, 0)$ a $(3, 3)$?
:::
