---
title: Metodi
source: content/T1-elementary-number-theory/09-diophantine/01-dio-methods.md
source_hash: "998dcbfc"
translator: agent
reviewed_by: ""
---

::: definition def:dio-diophantine (Equazione diofantea)
Un'**equazione diofantea** è un'equazione $f(x_1, \dots, x_n) = 0$, dove $f$ è un polinomio a coefficienti interi, con la richiesta che le incognite siano numeri interi. A volte si chiede che le incognite siano razionali, e in quel caso il testo lo precisa.
:::

Le domande sono sempre le stesse: esiste una soluzione? Sono in numero finito o infinito? Si possono elencare tutte? Un'equazione diofantea sugli interi può essere difficile già con due incognite e grado 3, e in generale nessun algoritmo decide se esiste una soluzione. Conviene quindi raccogliere metodi che funzionano spesso.

## Equazioni lineari

L'equazione lineare $ax + by = c$ è stata risolta in F1. Ammette soluzione esattamente quando $g = \gcd(a, b)$ divide $c$ (@prop:div-linear-solvable), e l'algoritmo di Euclide esteso ne trova una $(x_0, y_0)$. Se $(x, y)$ è un'altra soluzione, allora $a(x - x_0) = -b(y - y_0)$, quindi $(b/g)$ divide $x - x_0$. Così tutte le soluzioni sono
$$
x = x_0 + \frac{b}{g} t, \qquad y = y_0 - \frac{a}{g} t, \qquad t \in \mathbb{Z} .
$$
Per $6x + 10y = 14$ si ha $g = 2$ e $(x_0, y_0) = (-1, 2)$, quindi le soluzioni sono $(-1 + 5t, 2 - 3t)$.

## La scomposizione in fattori

Se un membro si scompone in fattori, i fattori devono dividere l'altro membro, e un numero ha un numero finito di divisori. Prendi $x^2 - y^2 = n$ con $n > 0$. Allora $(x - y)(x + y) = n$ e i due fattori hanno la stessa parità. Così ogni scomposizione $n = de$ con $d \leq e$ e $d \equiv e \pmod 2$ dà una soluzione $x = (d + e)/2$, $y = (e - d)/2$ in interi non negativi. Per $n = 15$ le scomposizioni $1 \cdot 15$ e $3 \cdot 5$ danno $(8, 7)$ e $(4, 1)$. Se $n \equiv 2 \pmod 4$, allora $d$ ed $e$ non possono avere la stessa parità e non esiste soluzione.

Spesso si riesce a far comparire un prodotto. L'equazione $xy = x + y$ diventa $(x - 1)(y - 1) = 1$ aggiungendo 1 a tutti e due i membri. Così $x - 1 = y - 1 = \pm 1$ e le soluzioni sono $(2, 2)$ e $(0, 0)$. Allo stesso modo $xy = ax + by$ diventa $(x - b)(y - a) = ab$.

## Le congruenze

Una soluzione in interi è una soluzione modulo ogni $m$. Quindi se l'equazione non ha soluzione modulo un certo $m$, non ha soluzione intera. I quadrati modulo 4 sono 0 e 1, quindi una somma di due quadrati è 0, 1 o 2 modulo 4. Perciò
$$
x^2 + y^2 = 4n + 3
$$
non ha soluzione. I cubi modulo 9 sono 0, 1 e 8, poiché $(3k \pm 1)^3 \equiv \pm 1 \pmod 9$. Una somma di due cubi è allora 0, 1, 2, 7 o 8 modulo 9. Così $x^3 + y^3 = 9n + 4$ non ha soluzione. Il metodo ha dei limiti: $x^2 + y^2 = 3z^2$ ha la soluzione $(0, 0, 0)$ modulo ogni $m$, e una congruenza va combinata con un'altra idea (@sec:dio-conics).

## Le stime

Una disuguaglianza può ridurre un'equazione a un numero finito di casi. Trova tutti gli interi positivi con
$$
\frac1x + \frac1y + \frac1z = 1 .
$$
Puoi supporre $x \leq y \leq z$. Allora $1 \leq 3/x$, quindi $x \leq 3$, e $x = 1$ è impossibile. Se $x = 2$, allora $1/y + 1/z = 1/2$ e $y \leq 4$, il che dà $(2, 3, 6)$ e $(2, 4, 4)$. Se $x = 3$, allora $y = z = 3$. Quindi le soluzioni sono $(2, 3, 6)$, $(2, 4, 4)$, $(3, 3, 3)$ e le loro permutazioni.

Il quarto metodo, la discesa, è l'oggetto della @sec:dio-descent. Nella maggior parte delle dimostrazioni di questo capitolo si usano insieme due o più di questi metodi.

::: check chk:dio-methods
1. Trova tutte le soluzioni di $9x + 15y = 21$.
2. Trova tutte le soluzioni di $x^2 - y^2 = 24$ in interi non negativi.
3. Dimostra che $x^2 - 3y^2 = 2$ non ha soluzione intera lavorando modulo 3.
:::
