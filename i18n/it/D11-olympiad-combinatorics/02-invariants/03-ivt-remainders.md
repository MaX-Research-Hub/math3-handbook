---
title: Resti e pesi
source: content/D11-olympiad-combinatorics/02-invariants/03-ivt-remainders.md
source_hash: "4aeb80cb"
translator: agent
reviewed_by: ""
---

La parità è il resto modulo 2. Quando una mossa cambia una quantità di un multiplo di 3, oppure di 5, oppure di qualche altro $n$, il resto modulo $n$ è un invariante. Lavoriamo quindi con le [[congruence|congruenze]], come nel Capitolo 9 di F1. Spesso la quantità giusta non è una somma semplice, ma una somma pesata, con pesi scelti in modo che ogni mossa aggiunga un multiplo di $n$.

## I camaleonti

Questo rompicapo è antico e si trova in molte raccolte. Un'isola ha 13 camaleonti grigi, 15 marroni e 17 cremisi. Quando due camaleonti di colori diversi si incontrano, entrambi prendono il terzo colore. Non avviene nessun altro cambiamento di colore. Tutti e 45 i camaleonti possono finire con un solo colore?

Scrivi lo stato come $(g, b, c)$, i numeri di camaleonti grigi, marroni e cremisi. L'incontro di un camaleonte grigio e uno marrone dà $(g - 1, b - 1, c + 2)$, e gli altri incontri sono analoghi. Ogni incontro aggiunge $-1$ a due conti e $+2$ al terzo, quindi cambia ogni differenza tra due conti di 0 oppure di $\pm 3$. Le differenze $g - b$, $b - c$ e $c - g$ modulo 3 sono invarianti.

All'inizio $g - b = -2$, $b - c = -2$ e $c - g = 4$, e nessuno di questi è divisibile per 3. Se tutti i camaleonti avessero un solo colore, due conti sarebbero 0 e la loro differenza sarebbe divisibile per 3. Quindi la risposta è no.

L'invariante dice di più. Tutti i camaleonti possono diventare cremisi solo se all'inizio $g \equiv b \pmod 3$, poiché alla fine $g = b = 0$. Un esercizio mostra che questa condizione è anche sufficiente, a parte un'eccezione banale.

## Il gioco del pentagono

Il prossimo problema è il Problema 2 delle Olimpiadi di Matematica degli Stati Uniti del 2011 [@usamo2011].

::: example ex:ivt-pentagon (USAMO 2011, Problema 2)
In ogni vertice di un pentagono regolare è scritto un intero, e la somma dei cinque interi è 2011. Un turno sceglie un intero $m$, che può essere negativo, e due vertici vicini. Sottrae $m$ dagli interi in questi due vertici e aggiunge $2m$ nel vertice opposto, quello adiacente a nessuno dei due. Il gioco è vinto in un vertice se, dopo alcuni turni, quel vertice contiene 2011 e gli altri quattro contengono 0. Dimostra che per qualsiasi scelta degli interi iniziali il gioco può essere vinto in esattamente un vertice.
:::

Numeriamo i vertici $0, 1, 2, 3, 4$ attorno al pentagono, e leggiamo i numeri modulo 5, così che il vertice 4 sia accanto al vertice 0. Sia $x_i$ l'intero nel vertice $i$. Il vertice opposto al lato $\{i + 2, i + 3\}$ è $i$, quindi un turno aggiunge $2m$ a $x_i$ e $-m$ a $x_{i+2}$ e $x_{i+3}$, per qualche $i$ e $m$. La @fig:ivt-pentagon mostra un turno.

::: figure fig:ivt-pentagon {fig=d11-ivt-pentagon}
Un turno del gioco del pentagono. Primo riquadro: i vertici portano i pesi da 0 a 4, il turno agisce nel vertice 0 e nel lato segnato opposto. Secondo riquadro: dopo il turno con $m = 100$. La somma resta 2011 e la somma pesata resta 3 modulo 5.
:::

La somma dei cinque interi non cambia, ma la somma è fissata a 2011 dal problema e non distingue i vertici. Dai al vertice $i$ il peso $i$ e considera
$$ W = 0 \cdot x_0 + 1 \cdot x_1 + 2 \cdot x_2 + 3 \cdot x_3 + 4 \cdot x_4 . $$
Un turno nel vertice $i$ cambia $W$ di $2m$ volte il peso del vertice $i$, meno $m$ volte i pesi dei vertici $i + 2$ e $i + 3$. Il peso di ogni vertice è congruo modulo 5 al suo numero, quindi la variazione è congrua modulo 5 a
$$ 2m \cdot i - m (i + 2) - m (i + 3) = -5m \equiv 0 . $$
Quindi $W \bmod 5$ è un invariante.

::: proposition prop:ivt-pentagon-unique (Al più un vertice vincente)
Nel gioco del pentagono, il gioco può essere vinto solo nel vertice $k$ con $k \equiv W \pmod 5$, dove $W$ è la somma pesata degli interi iniziali.
:::

::: proof
Se il gioco è vinto nel vertice $k$, lo stato finale ha $x_k = 2011$ e le altre voci uguali a 0, quindi la sua somma pesata è $2011k \equiv k \pmod 5$. Poiché $W \bmod 5$ è un invariante, $k \equiv W \pmod 5$, e solo un vertice $k$ in $\{0, 1, 2, 3, 4\}$ soddisfa questa condizione.
:::

Questo dimostra metà del problema: al più un vertice. L'altra metà chiede mosse che facciano vincere il gioco in quel vertice. L'@exr:ivt-pentagon-win le costruisce. Il numero 2011 ha avuto un ruolo: non è divisibile per 5, quindi la somma pesata finale $2011k$ determina il vertice $k$.

## Il rompicapo MIU

D. Hofstadter apre il suo libro Gödel, Escher, Bach [@hofstadter1979] con un rompicapo sulle stringhe di lettere M, I e U. Cominciamo dalla stringa MI e possiamo usare quattro regole. Qui $x$ e $y$ stanno per stringhe qualsiasi, eventualmente vuote.

1. Se una stringa finisce con I, possiamo aggiungere U alla fine: $x\mathrm{I} \to x\mathrm{IU}$.
2. Possiamo raddoppiare tutto dopo la M: $\mathrm{M}x \to \mathrm{M}xx$.
3. Possiamo sostituire III con U: $x\mathrm{III}y \to x\mathrm{U}y$.
4. Possiamo cancellare UU: $x\mathrm{UU}y \to xy$.

Possiamo raggiungere la stringa MU? La @fig:ivt-miu mostra le prime stringhe che le regole producono.

::: figure fig:ivt-miu {fig=d11-ivt-miu}
Le stringhe ottenute da MI con una, due e tre regole. Sotto ogni stringa c'è il suo numero di lettere I modulo 3. È 1 oppure 2 per ogni stringa, mai 0.
:::

::: proposition prop:ivt-miu (MU non è raggiungibile)
Per ogni stringa ottenuta da MI con le quattro regole, il numero di lettere I non è divisibile per 3. In particolare, MU non si può ottenere.
:::

::: proof
Sia $n$ il numero di lettere I. Le regole 1 e 4 non cambiano $n$. La regola 3 diminuisce $n$ di 3. La regola 2 raddoppia $n$. Quindi $n \bmod 3$ non è un invariante, ma la proprietà «$n$ non è divisibile per 3» è conservata da ogni regola: se $3 \nmid n$, allora $3 \nmid n - 3$, e $3 \nmid 2n$ poiché 3 è primo e $3 \nmid 2$. MI ha $n = 1$, quindi ogni stringa ottenuta da essa ha $3 \nmid n$. MU ha $n = 0$.
:::

::: lean prop:ivt-miu
:::

L'invariante qui è il valore di verità di un enunciato, «$3 \nmid n$», piuttosto che un numero. Va bene qualsiasi funzione dello stato, purché nessuna mossa la cambi, almeno sugli stati che possono verificarsi.

::: check chk:ivt-remainders
1. Cambia i camaleonti in 14 grigi, 15 marroni e 17 cremisi. Per quale singolo colore l'invariante consente a tutti i camaleonti di finire con quel colore?
2. Nel gioco del pentagono, gli interi nei vertici $0, 1, 2, 3, 4$ sono $1000, 1011, 0, 0, 0$. In quale vertice il gioco può essere vinto?
3. Quale delle stringhe MUII, MIIIIII e MUUU esclude la @prop:ivt-miu?
:::
