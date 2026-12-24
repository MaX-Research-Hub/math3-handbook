---
title: Monomi
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/01-poly-monomials.md
source_hash: "4058cb20"
translator: agent
reviewed_by: ""
---

Un'aiuola quadrata ha il lato $3x$ metri. La sua area è $3x \cdot 3x = 9x^2$ metri quadrati. Una scatola con spigoli $x$, $2x$ e $5x$ cm ha volume $x \cdot 2x \cdot 5x = 10x^3$ cm³. Espressioni come $9x^2$ e $10x^3$ sono un numero moltiplicato per una potenza di una lettera. Sono i mattoni con cui costruiamo i polinomi.

## I monomi e il loro grado

::: definition def:poly-monomial (Monomio)
Un **monomio** nella lettera $x$ è un'espressione $ax^n$, dove $a$ è un numero e $n$ è un numero intero $0, 1, 2, \ldots$. Il numero $a$ è il *coefficiente* del monomio.
:::

Quindi $9x^2$, $-4x^3$, $\frac{1}{2}x$ e $x^5$ sono monomi. I loro coefficienti sono $9$, $-4$, $\frac{1}{2}$ e $1$. Anche il numero 7 è un monomio, perché $7 = 7x^0$: nel Capitolo 1 abbiamo posto $x^0 = 1$. Anche $-x^2 = (-1)x^2$ è un monomio con coefficiente $-1$. Un coefficiente può essere una frazione o un radicale, come in $\sqrt{2}\,x^3$.

::: example ex:poly-not-monomial
Queste espressioni non sono monomi.

(a) $\dfrac{3}{x} = 3x^{-1}$. L'esponente $-1$ non è uno dei numeri $0, 1, 2, \ldots$

(b) $\sqrt{x}$. Non è della forma $x^n$ con $n$ intero, perché $\left(\sqrt{x}\right)^2 = x$ darebbe $x^{2n} = x$ per ogni $x > 0$, e quindi $2n = 1$.

(c) $x^2 + x$. Questa è una somma di due monomi, non un monomio.
:::

L'esponente di un monomio ci dice quanti fattori $x$ contiene. Questo numero ha un nome.

::: definition def:poly-degree-monomial (Grado di un monomio)
Sia $a \ne 0$. Il **grado di un monomio** $ax^n$ è l'esponente $n$. Un monomio in più lettere, come $ax^my^k$, ha grado $m + k$, cioè la somma degli esponenti di tutte le sue lettere. Il monomio 0 non ha grado.
:::

Quindi $9x^2$ ha grado 2, $-4x^3$ ha grado 3, $5x$ ha grado 1, e il numero 7 ha grado 0. Con due lettere, $3x^2y$ ha grado $2 + 1 = 3$, e $xy$ ha grado 2. In geometria il grado indica il tipo di grandezza: le lunghezze come $3x$ hanno grado 1, le aree come $xy$ hanno grado 2, e i volumi come $xyz$ hanno grado 3.

Perché 0 non ha grado? Possiamo scrivere $0 = 0x^2 = 0x^7 = 0x^{100}$. Tutte queste forme sono corrette, quindi nessun esponente è migliore di un altro. Per questo la definizione richiede $a \ne 0$.

::: example ex:poly-degree-monomial
(a) Il monomio $-\frac{2}{3}x^4$ ha coefficiente $-\frac{2}{3}$ e grado 4.

(b) Il monomio $x^3y^2z$ ha coefficiente 1 e grado $3 + 2 + 1 = 6$.

(c) Il monomio $0.5$ ha grado 0. Il monomio $0x^5$ è il monomio 0, quindi non ha grado.
:::

## Il prodotto di due monomi

Per moltiplicare monomi, moltiplichiamo i coefficienti e sommiamo gli esponenti. La @fig:poly-mono-product lo mostra con un'area: un rettangolo $2x$ per $3x$ si divide in 6 quadrati $x$ per $x$, quindi la sua area è $6x^2$.

::: figure fig:poly-mono-product {fig=s15-poly-mono-product width=0.6}
Un rettangolo con lati $2x$ e $3x$. Si divide in $2 \cdot 3 = 6$ quadrati di lato $x$, quindi la sua area è $(2x)(3x) = 6x^2$. Un quadrato è ombreggiato.
:::

::: proposition prop:poly-mono-product (Prodotto di monomi)
Per tutti i numeri $a$ e $b$ e i numeri interi $m, n \ge 0$,
$$ \left(ax^m\right)\left(bx^n\right) = ab\,x^{m+n}. $$
Se $a \ne 0$ e $b \ne 0$, allora il grado del prodotto è $m + n$, cioè la somma dei gradi.
:::

::: proof
In un prodotto di numeri possiamo cambiare l'ordine dei fattori e mettere le parentesi dove vogliamo. Quindi
$$ \left(ax^m\right)\left(bx^n\right) = (ab)\left(x^m x^n\right) = ab\,x^{m+n}, $$
per la proprietà delle potenze $x^m x^n = x^{m+n}$ della @prop:exp-product. Se $a \ne 0$ e $b \ne 0$, allora $ab \ne 0$, perché un prodotto di due numeri diversi da 0 è diverso da 0. Quindi il prodotto è un monomio con coefficiente diverso da 0, e il suo grado è $m + n$.
:::

::: example ex:poly-mono-product
(a) $\left(4x^3\right)\left(-5x^2\right) = -20x^5$.

(b) $\left(\frac{1}{2}x\right)\left(6x^4\right) = 3x^5$.

(c) $\left(3x^2y\right)\left(2xy^3\right) = 6x^3y^4$. Sommiamo gli esponenti di ogni lettera separatamente: $2 + 1 = 3$ per $x$ e $1 + 3 = 4$ per $y$. I gradi sono $3$ e $4$, e il prodotto ha grado $7 = 3 + 4$.

(d) $\left(-2x^3\right)^2 = (-2)^2\left(x^3\right)^2 = 4x^6$, per le proprietà della potenza di un prodotto e della potenza di una potenza (@prop:exp-product-base e @prop:exp-power).
:::

::: pitfall pit:poly-mono-product
In un prodotto di monomi gli esponenti si sommano. Non si moltiplicano, e i coefficienti non finiscono nell'esponente.

| Sbagliato | Corretto |
| --- | --- |
| $2x \cdot 3x = 6x$ | $2x \cdot 3x = 6x^2$ |
| $x^2 \cdot x^3 = x^6$ | $x^2 \cdot x^3 = x^5$ |
| $\left(3x^2\right)^2 = 3x^4$ | $\left(3x^2\right)^2 = 9x^4$ |
:::

## Monomi simili

Due monomi in $x$ sono *simili* quando hanno la stessa potenza di $x$. Quindi $3x^2$ e $-7x^2$ sono monomi simili, ma $3x^2$ e $3x^3$ non lo sono. Sommiamo i monomi simili come sommiamo i termini simili in S11: per la proprietà distributiva,
$$ ax^n + bx^n = (a + b)x^n. $$
Per esempio $3x^2 + 5x^2 = 8x^2$ e $4x^3 - 9x^3 = -5x^3$. Se la somma dei coefficienti è 0, la somma è il monomio 0: $2x^4 - 2x^4 = 0$.

La somma di due monomi non simili non ha una forma più breve. Per esempio $x^2 + x^3$ non è $x^5$: per $x = 2$ la somma è $4 + 8 = 12$, mentre $2^5 = 32$.

::: pitfall pit:poly-add-unlike
Non sommare gli esponenti quando sommi monomi. La regola «somma gli esponenti» vale per i prodotti. Per le somme, solo i monomi simili si combinano, e l'esponente non cambia: $x^2 + x^2 = 2x^2$, non $x^4$.
:::

## Il quoziente di due monomi

Un quoziente di monomi può essere un monomio. Per $b \ne 0$ e $n \ge m$, la proprietà del quoziente della @prop:exp-quotient dà
$$ \frac{ax^n}{bx^m} = \frac{a}{b}\,x^{n - m} \quad (x \ne 0). $$
Per esempio $\frac{12x^5}{4x^2} = 3x^3$ e $\frac{-6x^4}{9x^4} = -\frac{2}{3}$.

Se $n < m$, il quoziente non è un monomio. Per esempio $\frac{2x^2}{x^5} = 2x^{-3} = \frac{2}{x^3}$, e l'esponente $-3$ è negativo.

::: check chk:poly-monomials
1. Quali di queste sono monomi: $-x^4$, $\frac{x}{5}$, $\frac{5}{x}$, $x^2 - 1$, $\sqrt{3}\,x^2$? Trova il grado di ciascun monomio.
2. Trova il grado di $7x^2y^5$ e di $-y$.
3. Calcola $\left(-3x^2\right)\left(4x^5\right)$, $\left(2x^3\right)^3$ e $\frac{15x^6}{5x^2}$.
4. Semplifica $6x^3 - 2x^3 + x^3$. Puoi semplificare $6x^3 + 2x^2$?
:::
