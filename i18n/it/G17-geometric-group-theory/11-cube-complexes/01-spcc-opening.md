---
title: Quadrati e lettere che commutano
source: content/G17-geometric-group-theory/11-cube-complexes/01-spcc-opening.md
source_hash: "a7284060"
translator: agent
reviewed_by: ""
---

Prendi quattro circonferenze $a, b, c, d$ con un punto in comune. Incolla su di loro tre quadrati lungo le parole $[a, b]$, $[b, c]$ e $[c, d]$. Il nuovo spazio $S$ ha gruppo fondamentale
$$ A = \langle a, b, c, d \mid [a, b], \ [b, c], \ [c, d] \rangle $$
per la @prop:cw-presentation. Le quattro lettere e le tre coppie formano il grafo della @fig:spcc-opening (a), un cammino con quattro vertici. Quindi il grafo determina sia $S$ sia $A$.

::: example ex:spcc-two-words (Due parole)
1. La parola $c\,a\,b\,a^{-1}c^{-1}b^{-1}$ è uguale a $1$ in $A$. Poiché $a$ commuta con $b$, possiamo scambiare $b$ con $a^{-1}$. Ottieni $c\,a\,a^{-1}b\,c^{-1}b^{-1}$ e, dopo una cancellazione, $c\,b\,c^{-1}b^{-1}$. Questa parola è l'inversa della relazione $[b, c]$.
2. La parola $a\,d\,a^{-1}d^{-1}$ non è uguale a $1$ in $A$. Sia $F_2$ il gruppo libero su $x, y$. L'applicazione $a \mapsto x$, $d \mapsto y$, $b \mapsto 1$, $c \mapsto 1$ manda le tre relazioni in $1$, quindi si estende a un omomorfismo $A \to F_2$ (@thm:pres-dyck). L'immagine della parola è $[x, y] \neq 1$.
:::

Nel primo caso abbiamo usato due mosse: scambiare due lettere vicine che commutano e cancellare. Nel secondo caso ci è servita un'idea nuova, solo per quella parola. Vorremmo sapere che le due mosse decidono ogni caso.

Lo spazio $S$ contiene più della presentazione. La retta che passa per il centro di un quadrato e parte dal punto medio del lato $b$ arriva al punto medio del lato opposto, che è ancora $b$. Quindi queste rette si chiudono. In $S$ ce ne sono quattro, una per ogni lettera, e due di loro si incontrano esattamente quando le lettere corrispondenti commutano. Il modo in cui le rette si incontrano ridà il grafo. Questa osservazione si può rovesciare, e trasforma molti complessi di quadrati in sottocomplessi di rivestimenti finiti di spazi come $S$.

Ci poniamo tre domande:

1. Come si decide se una parola è uguale a $1$ e quali sottogruppi si possono leggere dal grafo?
2. Quali altri gruppi sono sottogruppi di un gruppo così?
3. I quozienti finiti del gruppo possono separare i suoi elementi e separare un elemento da un sottogruppo?

Le risposte sono nelle Sezioni 11.4, 11.5 e 11.6. Prima ci servono cubi di tutte le dimensioni, poiché tre lettere che commutano tra loro riempiono un cubo.

::: check chk:spcc-opening
1. La parola $b\,d\,b^{-1}d^{-1}$ è uguale a $1$ in $A$?
2. Trova due lettere che generano un sottogruppo $\mathbb{Z}^2$ e due che generano un gruppo libero di rango $2$. Per la prima coppia, dimostra che non ci sono altre relazioni: trova un omomorfismo $A \to \mathbb{Z}^2$.
:::
