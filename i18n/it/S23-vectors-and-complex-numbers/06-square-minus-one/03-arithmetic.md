---
title: Sommare e moltiplicare
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/03-arithmetic.md
source_hash: "fc0d8ad9"
translator: agent
reviewed_by: ""
---

Calcoliamo con $a + bi$ come con un'espressione in una lettera $i$, con una regola in più: ogni $i^2$ diventa $-1$. Per le somme non succede nulla di nuovo. Per i prodotti, la regola $i^2 = -1$ cambia il risultato.

::: definition def:cx-operations (Somma e prodotto)
Siano $z = a + bi$ e $w = c + di$ numeri complessi. La loro somma, la loro differenza e il loro prodotto sono
$$ z + w = (a + c) + (b + d)i, \qquad z - w = (a - c) + (b - d)i, $$ {#eq:cx-sum}
$$ zw = (ac - bd) + (ad + bc)i. $$ {#eq:cx-product}
:::

::: lean def:cx-operations
:::

Quindi sommiamo le parti reali e sommiamo le parti immaginarie. La formula del prodotto viene dai quattro prodotti dei termini in $(a + bi)(c + di)$, come nella @fig:cx-product-grid:
$$ (a + bi)(c + di) = ac + adi + bci + bdi^2 = (ac - bd) + (ad + bc)i. $$
Non c'è bisogno di imparare a memoria l'@eq:cx-product. Moltiplica le parentesi e sostituisci $i^2$ con $-1$.

::: figure fig:cx-product-grid {fig=s23-cx-product-grid width=0.85}
Il prodotto di due parentesi come tabella. Ogni cella è il prodotto della sua riga per la sua colonna. (a) La cella $bdi^2$ è il numero reale $-bd$, quindi va nella parte reale. (b) Per $(2 + 3i)(4 - i)$ le celle danno $8 + 3 + (-2 + 12)i = 11 + 10i$.
:::

::: example ex:cx-products
$$ (2 + 3i) + (4 - i) = 6 + 2i, \qquad (2 + 3i) - (4 - i) = -2 + 4i, $$
$$ (2 + 3i)(4 - i) = 8 - 2i + 12i - 3i^2 = 11 + 10i, $$
$$ (1 + i)^2 = 1 + 2i + i^2 = 2i, \qquad i\,(4 + 3i) = 4i + 3i^2 = -3 + 4i, \qquad 5\,(2 - i) = 10 - 5i. $$
Un numero reale che moltiplica $a + bi$ ne moltiplica entrambe le parti. Il prodotto di due numeri complessi non reali può essere reale: $(3 + 2i)(3 - 2i) = 9 - 4i^2 = 13$.
:::

## Le regole dell'aritmetica

La somma e il prodotto di numeri complessi seguono le stesse regole dei numeri reali.

::: proposition prop:cx-rules (Regole dell'aritmetica)
Per tutti i numeri complessi $z$, $w$ e $u$:

(a) $z + w = w + z$ e $zw = wz$;

(b) $(z + w) + u = z + (w + u)$ e $(zw)u = z(wu)$;

(c) $z(w + u) = zw + zu$;

(d) $z + 0 = z$ e $1 \cdot z = z$, e per $z = a + bi$ il numero $-z = -a - bi$ soddisfa $z + (-z) = 0$.
:::

::: proof
Ogni regola segue dall'@eq:cx-sum, dall'@eq:cx-product e dalle regole dei numeri reali. Dimostriamo la regola per il prodotto in (a). Siano $z = a + bi$ e $w = c + di$. Allora
$$ wz = (ca - db) + (cb + da)i = (ac - bd) + (ad + bc)i = zw. $$
Le regole per le somme valgono parte per parte. Le altre regole per i prodotti sono calcoli più lunghi dello stesso tipo (@exr:cx-associative).
:::

::: lean prop:cx-rules
:::

Le regole hanno una conseguenza importante. Ogni identità algebrica dimostrata solo a partire da queste regole vale anche per i numeri complessi. Esempi: $(z + w)^2 = z^2 + 2zw + w^2$, $(z + w)(z - w) = z^2 - w^2$ e lo sviluppo di $(z + w)^3$. Quindi il calcolo di Bombelli nella Sezione 1 è un calcolo corretto con numeri complessi. Nella nostra notazione $\sqrt{-1}$ è $i$ e $\sqrt{-121}$ è $11i$, e
$$ (2 + i)^3 = (2 + i)^2 (2 + i) = (3 + 4i)(2 + i) = 6 + 3i + 8i + 4i^2 = 2 + 11i. $$

## Potenze di i

Le potenze di $i$ si ripetono dopo quattro passi:
$$ i^1 = i, \qquad i^2 = -1, \qquad i^3 = i^2 \cdot i = -i, \qquad i^4 = i^2 \cdot i^2 = 1, \qquad i^5 = i^4 \cdot i = i. $$
Ogni moltiplicazione per $i$ fa fare un passo lungo il ciclo della @fig:cx-powers. Dopo quattro passi si torna al punto di partenza. Quindi $i^n$ dipende solo dal resto di $n$ nella divisione per 4.

::: figure fig:cx-powers {fig=s23-cx-powers width=0.4}
Le potenze di $i$. Ogni freccia è una moltiplicazione per $i$, e quattro frecce riportano al punto di partenza. Nel Capitolo 7 i quattro numeri diventano quattro punti del piano, in queste posizioni.
:::

::: example ex:cx-powers-of-i
Poiché $2026 = 4 \cdot 506 + 2$, si ha $i^{2026} = (i^4)^{506}\, i^2 = -1$. Poiché $i \cdot (-i) = -i^2 = 1$, il numero $-i$ è l'inverso di $i$: $\frac{1}{i} = -i$. Inoltre $1 + i + i^2 + i^3 = 1 + i - 1 - i = 0$. Con $(1 + i)^2 = 2i$ si ottiene $(1 + i)^4 = (2i)^2 = -4$ e $(1 + i)^8 = 16$.
:::

## I numeri complessi non sono ordinati

Per i numeri reali possiamo dire quale di due numeri è maggiore. Per i numeri complessi un ordine così non esiste.

::: pitfall pit:cx-no-order (Niente «minore di» per i numeri complessi)
Non scrivere $z < w$ per numeri complessi non reali. Supponiamo che esista un ordine $<$ con le regole abituali: tra due numeri diversi, uno è maggiore, e il prodotto di due numeri positivi è positivo. Se $i > 0$, allora $i \cdot i > 0$, quindi $-1 > 0$. Se $i < 0$, allora $-i > 0$, e $(-i)(-i) = i^2 = -1 > 0$. In entrambi i casi si ottiene $-1 > 0$, che è falso. Nel Capitolo 7 confrontiamo le grandezze dei numeri complessi tramite il modulo, che è un numero reale.
:::

::: check chk:cx-arithmetic
1. Calcola $(3 - 2i) + (-1 + 5i)$, $(3 - 2i) - (-1 + 5i)$ e $(3 - 2i)(-1 + 5i)$.
2. Calcola $i^7$, $i^{100}$ e $i^{2027}$.
3. Calcola $(1 - i)^2$ e $(1 - i)^4$.
:::
