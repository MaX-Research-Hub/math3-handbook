---
title: Ridurre i termini simili
source: content/S11-expressions-and-equations/03-like-terms/02-collecting-like-terms.md
source_hash: "a274980d"
translator: agent
reviewed_by: ""
---

Le tessere della @fig:lik-opening sono un modo per vedere un'espressione. Le usiamo in tutto il capitolo, quindi diamo loro un nome.

::: definition def:lik-tiles (Tessere algebriche) {lean="none: a picture for expressions, not a statement"}
Le **tessere algebriche** sono pezzi piatti che rappresentano i termini di un'espressione. Un quadratino rappresenta $1$. Una tessera lunga rappresenta $x$: la sua lunghezza non è un numero intero di quadratini, perché $x$ può essere qualsiasi numero. Un quadrato grande rappresenta $x^2$. Una tessera bianca con il bordo tratteggiato rappresenta l'opposto della tessera colorata della stessa forma.
:::

La @fig:lik-tile-set mostra ogni tipo di tessera. Una **tessera algebrica** è l'immagine di un numero. Puoi disporre le tessere su un tavolo, disegnarle o ritagliarle da un cartoncino.

::: figure fig:lik-tile-set {fig=s11-lik-tile-set width=0.8}
I sei tipi di tessere algebriche. Le tessere colorate sono $1$, $x$ e $x^2$; ogni tessera bianca tratteggiata è l'opposto della tessera colorata della stessa forma.
:::

## Mettere insieme le tessere dello stesso tipo

Disponi le tessere di $2x + 3$ e di $3x + 1$, come nella @fig:lik-collect. Poi metti insieme le tessere lunghe e i quadratini. Ci sono $5$ tessere lunghe e $4$ quadratini, quindi $2x + 3 + 3x + 1 = 5x + 4$.

::: figure fig:lik-collect {fig=s11-lik-collect width=0.9}
Le tessere di $2x + 3$ e $3x + 1$, ordinate per forma: cinque tessere $x$ e quattro tessere unità, quindi la somma è $5x + 4$.
:::

I termini $2x$ e $3x$ si possono mettere insieme perché sono dello stesso tipo. Anche i termini $3$ e $1$ sono dello stesso tipo.

::: definition def:lik-like-terms (Termini simili) {lean="none: a word of school algebra; Lean collects terms with ring_nf"}
Due termini sono **termini simili** quando hanno le stesse lettere con le stesse potenze. Solo i loro coefficienti possono essere diversi. I termini noti sono termini simili tra loro.
:::

::: example ex:lik-like (Simili o no?)
- $3x$ e $-5x$ sono termini simili.
- $4ab$ e $ba$ sono termini simili, perché $ba = ab$.
- $7$ e $-2$ sono termini simili: sono tutti e due termini noti.
- $2x$ e $2x^2$ non sono termini simili: le potenze di $x$ sono diverse.
- $3x$ e $3y$ non sono termini simili: le lettere sono diverse.
:::

Ridurre i termini simili significa sommarli in un solo termine. Conta le tessere: due tessere $x$ e tre tessere $x$ fanno cinque tessere $x$. Quindi sommi i coefficienti e mantieni la lettera: $2x + 3x = 5x$. In altre parole, $x + x$ e poi $x + x + x$ fanno $x + x + x + x + x$, che è $5x$ per ogni numero $x$. La @fig:lik-value-table controlla alcuni numeri.

::: figure fig:lik-value-table {fig=s11-lik-value-table width=0.65}
La tabella dei valori di $2x + 3x$ e di $5x$. In ogni colonna i due valori sono uguali, come dice il conteggio delle tessere.
:::

## Coppie che si annullano

Una tessera colorata e una tessera bianca della stessa forma fanno $x + (-x) = 0$ oppure $1 + (-1) = 0$. Formano una coppia che si annulla. Puoi togliere una coppia così, oppure aggiungerne una, e il valore non cambia.

::: example ex:lik-zero-pairs (Ridurre con termini negativi)
Riduci i termini simili di $3x + 2 - x - 5$.

Passo 1. Leggila come una somma: $3x + 2 + (-x) + (-5)$.

Passo 2. Disponi le tessere: tre tessere $x$, una tessera $-x$, due tessere unità e cinque tessere $-1$, come nella @fig:lik-zero-pairs.

Passo 3. Circonda le coppie che si annullano: una coppia di $x$ e $-x$, due coppie di $1$ e $-1$.

Passo 4. Conta ciò che resta: due tessere $x$ e tre tessere $-1$.

Quindi $3x + 2 - x - 5 = 2x - 3$. Con i coefficienti: $3 - 1 = 2$ e $2 - 5 = -3$.
:::

::: figure fig:lik-zero-pairs {fig=s11-lik-zero-pairs width=0.6}
Le tessere di $3x + 2 - x - 5$. Ogni anello contiene una coppia che si annulla. Dopo aver tolto le coppie, restano due tessere $x$ e tre tessere $-1$: $2x - 3$.
:::

I termini che non sono simili restano separati. L'espressione $2x + 3y$ è già nella sua forma più breve: una tessera $x$ e una tessera $y$ hanno forme diverse, e nessuna tessera rappresenta la loro somma.

::: pitfall pit:lik-5xy (2x + 3y non è 5xy)
Non puoi sommare termini non simili. Per $x = 2$ e $y = 1$ il valore di $2x + 3y$ è $4 + 3 = 7$, ma $5xy$ è $5 \cdot 2 \cdot 1 = 10$. Basta una coppia di numeri per cui i valori sono diversi per mostrare che le due espressioni non sono uguali.
:::

::: pitfall pit:lik-x-plus-x (x + x è 2x, non x al quadrato)
Sommare $x$ con $x$ dà due volte $x$, cioè $2x$. Moltiplicare $x$ per $x$ dà $x^2$. La @fig:lik-x-plus-x mostra che sono forme diverse, e per $x = 3$ i valori $6$ e $9$ sono diversi.
:::

::: figure fig:lik-x-plus-x {fig=s11-lik-x-plus-x width=0.5}
Due tessere $x$ affiancate fanno $2x$. Il quadrato $x^2$ è una forma diversa e, per la maggior parte dei numeri, anche un valore diverso: per $x = 3$ sono $6$ e $9$.
:::

::: check chk:lik-collect
1. Riduci i termini simili: $4a + 7 + 2a - 3$.
2. Riduci i termini simili: $5x - 8x + 1$.
3. Puoi ridurre $3m + 3n$ a un solo termine? Perché?
4. $y + y + y$ è uguale a $3y$ o a $y^3$?
:::
