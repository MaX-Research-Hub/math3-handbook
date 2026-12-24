---
title: "Ogni funzione ha una parte pari e una parte dispari"
source: content/S17-functions-and-graphs/03-symmetry/04-eo-split.md
source_hash: "1541372d"
translator: agent
reviewed_by: ""
---

Il polinomio $x^3 + x^2 - 2x + 1$ non è né pari né dispari. Però si spezza naturalmente in due parti: i termini con esponenti pari, $x^2 + 1$, e i termini con esponenti dispari, $x^3 - 2x$. La prima parte è pari e la seconda è dispari. In questa sezione mostriamo che ogni funzione con dominio simmetrico si spezza in questo modo, anche quando non ha termini da classificare.

## Trovare le parti

Supponi che $f = E + O$, con $E$ pari e $O$ dispari. Allora per ogni $x$ nel dominio
$$ f(x) = E(x) + O(x), \qquad f(-x) = E(x) - O(x). $$
Somma le due equazioni e dividi per 2, poi sottraile e dividi per 2. Ottieni
$$ E(x) = \frac{f(x) + f(-x)}{2}, \qquad O(x) = \frac{f(x) - f(-x)}{2}. $$
Quindi se le parti esistono, sono date da queste formule. Ora verifichiamo che queste formule funzionano sempre.

::: theorem thm:eo-split (Parte pari e parte dispari)
Sia $f$ una funzione con dominio simmetrico $D$. Poni
$$ E(x) = \frac{f(x) + f(-x)}{2}, \qquad O(x) = \frac{f(x) - f(-x)}{2} $$
per $x$ in $D$. Allora $E$ è pari, $O$ è dispari e $f = E + O$. Queste sono le uniche funzioni con queste tre proprietà.
:::

::: proof
Le funzioni $E$ e $O$ sono definite su $D$, perché $D$ è simmetrico. Per $x$ in $D$,
$$ E(-x) = \frac{f(-x) + f(x)}{2} = E(x), \qquad O(-x) = \frac{f(-x) - f(x)}{2} = -O(x). $$
Quindi $E$ è pari e $O$ è dispari. Inoltre $E(x) + O(x) = \frac{2f(x)}{2} = f(x)$.

Sia $E_1$ pari e $O_1$ dispari, con $f = E_1 + O_1$. Il calcolo prima del teorema mostra che $E_1(x) = \frac{f(x) + f(-x)}{2} = E(x)$ e $O_1(x) = O(x)$ per ogni $x$. Quindi $E_1 = E$ e $O_1 = O$.
:::

La funzione $E$ è la **parte pari** di $f$, e $O$ è la **parte dispari**. La parte pari è la media di $f$ e della sua immagine simmetrica rispetto all'asse $y$. La parte dispari è la metà della differenza.

::: example ex:eo-split-poly
Sia $f(x) = x^3 + x^2 - 2x + 1$. Allora $f(-x) = -x^3 + x^2 + 2x + 1$, e
$$ E(x) = \frac{2x^2 + 2}{2} = x^2 + 1, \qquad O(x) = \frac{2x^3 - 4x}{2} = x^3 - 2x. $$
Le formule separano i termini con esponente pari da quelli con esponente dispari. La @fig:eo-split mostra $f$ e le sue due parti. Per ogni $x$, l'altezza di $f$ è la somma delle altre due altezze. Per esempio, per $x = 2$ si ottiene $E(2) = 5$, $O(2) = 4$ e $f(2) = 9$.
:::

::: figure fig:eo-split {fig=s17-eo-split width=0.8}
La funzione $y = x^3 + x^2 - 2x + 1$ (tratto pieno), la sua parte pari $y = x^2 + 1$ (tratteggiata) e la sua parte dispari $y = x^3 - 2x$ (punteggiata). Per ogni $x$, l'altezza della curva a tratto pieno è la somma delle altre due altezze.
:::

## Funzioni senza termini

In una frazione non ci sono termini da separare, ma le formule funzionano comunque.

::: example ex:eo-split-fraction
Sia $f(x) = \frac{1}{1 - x}$ sul dominio simmetrico $(-1, 1)$. Allora
$$ E(x) = \frac12\left(\frac{1}{1 - x} + \frac{1}{1 + x}\right) = \frac12 \cdot \frac{(1 + x) + (1 - x)}{1 - x^2} = \frac{1}{1 - x^2}, $$
$$ O(x) = \frac12\left(\frac{1}{1 - x} - \frac{1}{1 + x}\right) = \frac12 \cdot \frac{(1 + x) - (1 - x)}{1 - x^2} = \frac{x}{1 - x^2}. $$
Verifica: $\frac{1}{1 - x^2} + \frac{x}{1 - x^2} = \frac{1 + x}{(1 - x)(1 + x)} = \frac{1}{1 - x}$. La parte pari è pari e la parte dispari è dispari, per le regole della @prop:eo-rules.
:::

::: example ex:eo-split-shift
Sia $f(x) = (x + 1)^2$. Allora $f(x) = x^2 + 2x + 1$. La parte pari è $x^2 + 1$ e la parte dispari è $2x$. Quindi la parabola traslata è una parabola $x^2 + 1$ più una retta per l'origine.
:::

::: example ex:eo-split-even
Se $f$ è pari, allora $f(-x) = f(x)$, quindi la sua parte pari è $f$ e la sua parte dispari è 0. Se $f$ è dispari, la sua parte pari è 0 e la sua parte dispari è $f$. Quindi $f$ è pari esattamente quando la sua parte dispari è la funzione nulla.
:::

La decomposizione funziona anche per le funzioni esponenziali di S18, il cui dominio è $\mathbb{R}$. Per esempio, la parte pari di $2^x$ è $\frac{2^x + 2^{-x}}{2}$, e la sua parte dispari è $\frac{2^x - 2^{-x}}{2}$.

::: pitfall pit:eo-split-domain (La decomposizione richiede un dominio simmetrico)
La funzione $\sqrt x$ non ha parte pari né parte dispari, perché $\sqrt{-x}$ non è definita per $x > 0$. Prima di usare le formule, controlla che il dominio sia simmetrico.
:::

::: check chk:eo-split
1. Trova la parte pari e la parte dispari di $f(x) = 2x^4 - x^3 + 5x - 3$.
2. Trova la parte pari e la parte dispari di $f(x) = (x - 2)^2$.
3. La funzione $f$ ha $f(3) = 10$ e $f(-3) = 4$. Trova $E(3)$, $O(3)$, $E(-3)$ e $O(-3)$.
4. Dimostra che la parte dispari di $f(x) = \frac{1}{x + 2}$ sul dominio $(-2, 2)$ è $\frac{-x}{4 - x^2}$.
:::
