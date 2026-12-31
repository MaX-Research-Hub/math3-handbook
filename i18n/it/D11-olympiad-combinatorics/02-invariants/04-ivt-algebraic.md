---
title: Invarianti algebrici
source: content/D11-olympiad-combinatorics/02-invariants/04-ivt-algebraic.md
source_hash: "63f0bdf1"
translator: agent
reviewed_by: ""
---

Quando lo stato è un insieme di numeri reali e una mossa li combina secondo una formula, l'invariante può essere una quantità esatta anziché un resto. Una somma, una somma di quadrati o un prodotto possono sopravvivere a una mossa che sembra complicata. Il modo per trovarlo è guardare la formula della mossa e chiedersi quale espressione nei numeri vecchi coincide con la stessa espressione nei numeri nuovi.

## Un prodotto travestito

I numeri $1, \frac12, \frac13, \dots, \frac{1}{100}$ sono scritti su una lavagna. Una mossa cancella due numeri $a$ e $b$ e scrive $a + b + ab$. Dopo 99 mosse resta un solo numero. Che numero può essere?

Prova prima un caso piccolo: i numeri $1$ e $\frac12$ danno $1 + \frac12 + \frac12 = 2$. Con $1, \frac12, \frac13$ possiamo prima combinare 1 e $\frac12$ in 2, e poi 2 e $\frac13$ in $2 + \frac13 + \frac23 = 3$. Un altro ordine dà prima $\frac12 + \frac13 + \frac16 = 1$, e poi $1 + 1 + 1 = 3$. Entrambi gli ordini danno 3.

La formula $a + b + ab$ è quasi un prodotto: aggiungendo 1 si ottiene
$$ 1 + a + b + ab = (1 + a)(1 + b) . $$
Così, associando a ogni numero $x$ sulla lavagna il fattore $1 + x$, una mossa sostituisce i due fattori $(1 + a)(1 + b)$ con il singolo fattore $1 + (a + b + ab)$, che è lo stesso prodotto.

::: proposition prop:ivt-product-board (Il prodotto dei numeri traslati)
Supponi che una mossa su una lavagna di numeri cancelli $a$ e $b$ e scriva $a + b + ab$. Allora il prodotto di $1 + x$ sui numeri $x$ della lavagna è un invariante. Sulla lavagna $1, \frac12, \dots, \frac1n$ l'ultimo numero è $n$, qualunque sia l'ordine delle mosse.
:::

::: proof
La prima affermazione è l'identità qui sopra: gli altri fattori del prodotto non cambiano. All'inizio il prodotto è
$$ \Bigl(1 + \frac11\Bigr)\Bigl(1 + \frac12\Bigr) \cdots \Bigl(1 + \frac1n\Bigr) = \frac21 \cdot \frac32 \cdots \frac{n+1}{n} = n + 1 . $$
Alla fine la lavagna contiene un solo numero $x$, e il prodotto è $1 + x$. Quindi $1 + x = n + 1$, cioè $x = n$.
:::

::: lean prop:ivt-product-board
:::

Qui l'invariante fa di più che escludere alcuni obiettivi: alla fine lo stato è un solo numero, e l'invariante determina quel numero. Quando gli stati finali hanno così poca libertà, un invariante dà direttamente la risposta.

## Una somma di quadrati

Tre numeri $3, 4, 12$ sono scritti su una lavagna. Una mossa sceglie due di essi, $a$ e $b$, e li sostituisce con
$$ \tfrac35 a - \tfrac45 b \qquad \text{e} \qquad \tfrac45 a + \tfrac35 b . $$
Sulla lavagna può mai comparire $4, 6, 12$?

La mossa è una rotazione del punto $(a, b)$ nel piano, attorno all'origine. Una rotazione conserva la distanza dall'origine, quindi conserva $a^2 + b^2$. In simboli,
$$ \bigl(\tfrac35 a - \tfrac45 b\bigr)^2 + \bigl(\tfrac45 a + \tfrac35 b\bigr)^2 = \tfrac{9 + 16}{25} a^2 + \tfrac{16 + 9}{25} b^2 = a^2 + b^2 , $$
perché i termini con $ab$ si cancellano. La somma dei quadrati di tutti e tre i numeri è un invariante. All'inizio vale $9 + 16 + 144 = 169$, mentre nell'obiettivo vale $16 + 36 + 144 = 196$, quindi l'obiettivo non è raggiungibile.

## Espressioni simmetriche

In entrambi gli esempi la lavagna contiene una raccolta di numeri e l'ordine in cui sono disposti non conta. Quindi un invariante deve essere un'espressione simmetrica nei numeri: una somma $\sum g(x)$ o un prodotto $\prod g(x)$ della stessa funzione $g$ applicata a ciascun numero, oppure una combinazione di queste espressioni. Questo restringe la ricerca. Dati la mossa $a, b \mapsto c$, cerca una funzione $g$ tale che
$$ g(a) + g(b) = g(c) \qquad \text{oppure} \qquad g(a) \, g(b) = g(c) . $$

Per $c = a + b + ab$ la forma del prodotto funziona con $g(x) = 1 + x$. Per $c = \frac{ab}{a + b}$ la forma della somma funziona con $g(x) = \frac1x$, poiché $\frac{a + b}{ab} = \frac1a + \frac1b$. Per $c = \lvert a - b \rvert$ della Sezione 1 non esiste una $g$ esatta, ma $g(x) = x$ funziona modulo 2. Quando la mossa trasforma due numeri in due numeri, come nella rotazione, chiediamo invece $g(a) + g(b) = g(a') + g(b')$.

::: check chk:ivt-algebraic
1. Sulla lavagna $1, 2, 3, 4$, una mossa cancella $a$ e $b$ e scrive $a + b + ab$. Qual è l'ultimo numero?
2. Sulla lavagna $\frac12, \frac13, \frac16$, una mossa cancella $a$ e $b$ e scrive $\frac{ab}{a + b}$. Qual è l'ultimo numero?
3. Mostra con un esempio che il prodotto dei tre numeri non è un invariante della mossa di rotazione.
:::
