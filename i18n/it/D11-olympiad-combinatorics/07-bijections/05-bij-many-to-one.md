---
title: Applicazioni che non sono biiezioni
source: content/D11-olympiad-combinatorics/07-bijections/05-bij-many-to-one.md
source_hash: "bf2c7835"
translator: agent
reviewed_by: ""
---

Un'applicazione $f \colon A \to B$ iniettiva, un'iniezione, dimostra che $\lvert A \rvert \le \lvert B \rvert$. Se qualche elemento di $B$ non è un valore di $f$, allora $\lvert A \rvert < \lvert B \rvert$. Un'applicazione $k$ a 1 dimostra che $\lvert A \rvert = k \lvert B \rvert$, come nella Sezione 1. Molti problemi olimpici chiedono di confrontare due conteggi, oppure di contare un insieme che è una frazione fissata di uno più grande, e questi due tipi di applicazioni servono proprio a questo. L'applicazione raramente deve essere una biiezione. Deve soltanto perdere informazione in un modo che possiamo controllare.

## Un'iniezione

Il problema dell'IMO 1989 confronta due insiemi di permutazioni. Chiamiamo due numeri di $\{1, 2, \dots, 2n\}$ partner quando differiscono di $n$. Ogni numero ha esattamente un partner: $i$ e $i + n$ sono partner per $i = 1, \dots, n$. Una permutazione $(x_1, \dots, x_{2n})$ ha la proprietà P quando due vicini $x_i$, $x_{i+1}$ sono partner.

::: proposition prop:bij-imo1989 (IMO 1989, Problema 6)
Per ogni $n \ge 1$, le permutazioni di $\{1, 2, \dots, 2n\}$ con la proprietà P sono più di quelle senza [@imo1989].
:::

::: proof
Sia $A$ l'insieme delle permutazioni senza P e sia $B$ l'insieme delle permutazioni in cui esattamente una coppia di vicini è formata da partner. Allora $B$ è una parte dell'insieme delle permutazioni con P. Basta quindi mostrare che $\lvert A \rvert \le \lvert B \rvert$ e trovare una permutazione con P che non appartiene a $B$.

Sia $x = (x_1, \dots, x_{2n})$ un elemento di $A$ e sia $x_j$ il partner di $x_1$. Allora $j \ge 3$, poiché $x_2$ non è il partner di $x_1$. Sia $f(x)$ la permutazione che si ottiene togliendo $x_1$ dall'inizio e mettendolo subito prima di $x_j$:
$$ f(x) = (x_2, \dots, x_{j-1}, x_1, x_j, \dots, x_{2n}) . $$
I nuovi vicini in $f(x)$ sono le coppie $x_{j-1}, x_1$ e $x_1, x_j$, mentre la coppia $x_1, x_2$ scompare. L'unico partner di $x_1$ è $x_j$, quindi $x_{j-1}$ e $x_1$ non sono partner. Tutte le altre coppie di vicini erano già vicine in $x$ e non sono partner. Quindi $f(x)$ ha esattamente una coppia di partner vicini, nelle posizioni $j - 2$ e $j - 1$. Cioè, $f(x) \in B$.

L'applicazione $f$ è iniettiva, poiché possiamo tornare indietro. In $f(x)$ trova l'unica coppia di vicini che sono partner, prendi il primo numero della coppia e spostalo all'inizio. Si ottiene di nuovo $x$.

Quindi $\lvert A \rvert \le \lvert B \rvert$. Per $n = 1$ l'insieme $A$ è vuoto ed entrambe le permutazioni di $\{1, 2\}$ hanno P. Per $n \ge 2$ la permutazione $(1, n + 1, 2, n + 2, \dots, n, 2n)$ ha $n \ge 2$ coppie di partner vicini, quindi ha P ma non appartiene a $B$. In entrambi i casi ci sono meno permutazioni prive di P che con P.
:::

Per $n = 2$ ci sono $24$ permutazioni di $\{1, 2, 3, 4\}$, con i partner $1, 3$ e $2, 4$. Esattamente 8 di queste non hanno partner vicini, come $(1, 2, 3, 4)$, e 16 hanno la proprietà P. Di queste 16, esattamente 8 hanno entrambe le coppie di partner vicini, quindi $B$ ha 8 elementi e $f$ è una biiezione da $A$ su $B$ in questo caso. Le permutazioni con due coppie fanno la differenza. L'@exr:bij-imo1989-bonferroni dà una seconda dimostrazione, con i primi due termini di inclusione ed esclusione.

## Orbite di una traslazione

Un'applicazione da un insieme a se stesso può dividere l'insieme in classi. Sia $g$ una biiezione di un insieme finito $X$ su se stesso. L'orbita di $x$ è l'insieme $\{x, g(x), g(g(x)), \dots\}$. Due orbite sono uguali o disgiunte, quindi le orbite dividono $X$, e l'applicazione $g$ percorre ogni orbita in un ciclo. Quando le orbite hanno una cardinalità nota e ogni orbita contiene un numero noto degli oggetti che vogliamo contare, il conteggio è una divisione.

Il problema dell'IMO 1995 chiede un conteggio di sottoinsiemi con una condizione sulla loro somma. Una traslazione di una parte di ogni insieme fa il lavoro.

::: proposition prop:bij-imo1995 (IMO 1995, Problema 6)
Sia $p$ un primo dispari. Il numero di sottoinsiemi di $p$ elementi di $\{1, 2, \dots, 2p\}$ la cui somma è divisibile per $p$ è
$$ \frac{1}{p} \left( \binom{2p}{p} - 2 \right) + 2 $$
[@imo1995].
:::

::: proof
Dividi $\{1, \dots, 2p\}$ in $L = \{1, \dots, p\}$ e $R = \{p + 1, \dots, 2p\}$. Per un insieme $A$ di $p$ elementi, sia $g(A)$ l'insieme che si ottiene aggiungendo 1 a ogni elemento di $A \cap L$, con $p + 1$ letto come 1, e lasciando com'è $A \cap R$. Allora $g$ è una biiezione degli insiemi di $p$ elementi, e applicandola $p$ volte si ottiene di nuovo ogni insieme.

Gli insiemi $A = L$ e $A = R$ sono fissi per $g$. Le loro somme sono $1 + \dots + p = p(p + 1)/2$ e $p^2 + p(p + 1)/2$. Entrambe sono divisibili per $p$, poiché $p + 1$ è pari.

Ora sia $A$ un altro insieme di $p$ elementi, in modo che $B = A \cap L$ abbia $t$ elementi con $0 < t < p$. Ogni applicazione di $g$ cambia la somma di $A$ di $t$ modulo $p$: ciascuno dei $t$ elementi di $B$ aumenta di 1, tranne $p$ che diventa 1, con una variazione di $1 - p \equiv 1$. Quindi le somme di $A, g(A), \dots, g^{p-1}(A)$ sono $\sigma, \sigma + t, \dots, \sigma + (p - 1) t$ modulo $p$, dove $\sigma$ è la somma di $A$. Poiché $p$ è primo e $0 < t < p$, questi $p$ numeri hanno resti diversi modulo $p$. Quindi i $p$ insiemi sono tutti diversi, l'orbita di $A$ ha esattamente $p$ elementi, e esattamente uno di essi ha una somma divisibile per $p$.

Quindi i $\binom{2p}{p} - 2$ insiemi diversi da $L$ e $R$ si raggruppano in orbite di $p$ insiemi, con un insieme buono in ogni orbita, e i due insiemi fissi sono buoni. Questo dà la formula.
:::

La @fig:bij-rotation mostra il caso $p = 3$. I $\binom{6}{3} = 20$ insiemi formano 6 orbite di 3 insiemi e due insiemi fissi, e $8$ insiemi hanno una somma divisibile per 3.

::: figure fig:bij-rotation {fig=d11-bij-rotation}
I sottoinsiemi di 3 elementi di $\{1, \dots, 6\}$ sotto la traslazione $g$ che aggiunge 1 agli elementi in $\{1, 2, 3\}$, con 4 letto come 1. Ciascuna delle prime sei righe è un'orbita, $A$, $g(A)$, $g(g(A))$, con la somma di ogni insieme modulo 3. Ogni orbita ha esattamente un insieme ombreggiato, con la somma divisibile per 3. L'ultima riga contiene i due insiemi fissi, entrambi ombreggiati.
:::

La dimostrazione usa una sola volta che $p$ è primo: per rendere $\sigma, \sigma + t, \dots, \sigma + (p - 1) t$ diversi modulo $p$. Per $p = 4$ e un insieme con $t = 2$, la traslazione cambia la somma di 2, e le somme passano attraverso solo due resti. L'@exr:bij-subset-sums-p e l'@exr:bij-k-subsets-shift usano la stessa traslazione in altri contesti.

::: check chk:bij-many-to-one
1. Per $n = 2$, trova $f(x)$ per $x = (1, 2, 3, 4)$ nella dimostrazione della @prop:bij-imo1989, e verifica che ha esattamente una coppia di partner vicini.
2. Nella dimostrazione della @prop:bij-imo1995 per $p = 5$, trova l'orbita di $A = \{1, 2, 6, 7, 8\}$ e le sue somme modulo 5.
3. Calcola la risposta dell'IMO 1995 per $p = 5$.
:::
