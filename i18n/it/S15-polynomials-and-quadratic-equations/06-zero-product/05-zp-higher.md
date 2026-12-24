---
title: Gradi superiori ed equazioni dalle loro radici
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/05-zp-higher.md
source_hash: "15f026ef"
translator: agent
reviewed_by: ""
---

La legge di annullamento del prodotto non fa caso al grado dei fattori. Se riusciamo a scrivere un polinomio di grado 3 o 4 come prodotto di fattori di grado 1 o 2, allora il metodo della Sezione 2 risolve l'equazione «polinomio $= 0$». Nella seconda parte di questa sezione rovesciamo il metodo: partiamo dalle radici e costruiamo l'equazione.

## Equazioni di terzo e quarto grado

::: example ex:zp-cubic
Risolvi $x^3 - 4x = 0$.

Il fattore comune è $x$ e il resto è una differenza di due quadrati:
$$ x^3 - 4x = x(x^2 - 4) = x(x - 2)(x + 2). $$
Per il @cor:zp-three-factors, $x = 0$ oppure $x - 2 = 0$ oppure $x + 2 = 0$. Quindi le radici sono $-2$, 0 e 2. La @fig:zp-cubic le mostra come i tre punti in cui il grafico interseca l'asse $x$.

Uno studente che divide per $x$ all'inizio ottiene $x^2 = 4$ e perde la radice 0, come nell'@pit:zp-divide.
:::

::: figure fig:zp-cubic {fig=s15-zp-cubic width=0.5}
Il grafico di $y = x^3 - 4x$ interseca l'asse $x$ nelle tre radici $-2$, 0 e 2.
:::

::: example ex:zp-grouping
Risolvi $x^3 - 2x^2 - 9x + 18 = 0$.

Non c'è un fattore comune a tutti e quattro i termini, quindi raggruppiamo i termini a coppie, come nel Capitolo 5:
$$ x^3 - 2x^2 - 9x + 18 = x^2(x - 2) - 9(x - 2) = (x^2 - 9)(x - 2) = (x - 3)(x + 3)(x - 2). $$
Quindi le radici sono 3, $-3$ e 2. Verifica con $x = 2$: $8 - 8 - 18 + 18 = 0$.
:::

::: example ex:zp-quartic
Risolvi $x^4 - 5x^2 + 4 = 0$.

Il polinomio contiene solo potenze pari di $x$. Pensa a $x^2$ come a una singola incognita $u$: allora $u^2 - 5u + 4 = (u - 1)(u - 4)$. Quindi
$$ x^4 - 5x^2 + 4 = (x^2 - 1)(x^2 - 4) = (x - 1)(x + 1)(x - 2)(x + 2). $$
Un prodotto di quattro fattori è 0 esattamente quando uno dei fattori è 0. (Usa il @cor:zp-three-factors con il terzo fattore $(x - 2)(x + 2)$, e poi ancora il @thm:zp-zero-product.) Le radici sono quindi $-2$, $-1$, 1 e 2. Il Capitolo 8 riprende le equazioni di questo tipo.
:::

Un polinomio di grado 3 non sempre si può scomporre con gli strumenti del Capitolo 5. Quando la scomposizione funziona, la legge di annullamento del prodotto conclude il lavoro. Quando non funziona, servono altri metodi, e li trovi in S17.

## Dalle radici all'equazione

Ora rovesciamo la domanda. Quale equazione di secondo grado ha per radici 2 e $-5$? La legge di annullamento del prodotto ne dà subito una:
$$ (x - 2)(x + 5) = 0. $$
Le sue radici sono esattamente 2 e $-5$. Sviluppala per ottenere la forma normale $x^2 + 3x - 10 = 0$. Ogni equazione $a(x - 2)(x + 5) = 0$ con $a \ne 0$ ha le stesse radici, per esempio $2x^2 + 6x - 20 = 0$. La @fig:zp-given-roots mostra tre grafici di questo tipo con radici 1 e 4.

::: proposition prop:zp-given-roots (L'equazione con radici date)
Siano $r$, $s$ e $a$ numeri reali, con $a \ne 0$. Le radici dell'equazione
$$ a(x - r)(x - s) = 0 $$
sono esattamente i numeri $r$ e $s$. Questa equazione è di secondo grado e la sua forma normale è
$$ ax^2 - a(r + s)x + ars = 0. $$
:::

::: proof
Per prima cosa troviamo le radici. Poiché $a \ne 0$, il @cor:zp-three-factors con i tre fattori $a$, $x - r$ e $x - s$ dà: il prodotto è 0 esattamente quando $x - r = 0$ oppure $x - s = 0$, cioè esattamente quando $x = r$ oppure $x = s$.

A questo punto sviluppiamo il prodotto:

| Passo | Motivo |
|---|---|
| $(x - r)(x - s) = x^2 - sx - rx + rs$ | proprietà distributiva, quattro prodotti |
| $= x^2 - (r + s)x + rs$ | raccogli i termini in $x$ |
| $a(x - r)(x - s) = ax^2 - a(r + s)x + ars$ | moltiplica ogni termine per $a$ |

Il coefficiente di $x^2$ è $a \ne 0$, quindi l'equazione è di secondo grado.
:::

::: figure fig:zp-given-roots {fig=s15-zp-given-roots width=0.5}
I grafici di $y = a(x - 1)(x - 4)$ per $a = 1$ (linea piena), $a = \frac{1}{2}$ (tratteggiata) e $a = -1$ (linea leggera). Intersecano tutti l'asse $x$ nelle stesse due radici, 1 e 4.
:::

::: example ex:zp-from-roots
(a) Trova un'equazione di secondo grado con radici $\frac{1}{2}$ e $-3$ e coefficienti interi.

Per la @prop:zp-given-roots, $(x - \frac{1}{2})(x + 3) = 0$ ha queste radici. Prendi $a = 2$ per eliminare la frazione: $2(x - \frac{1}{2})(x + 3) = (2x - 1)(x + 3) = 2x^2 + 5x - 3$. Quindi $2x^2 + 5x - 3 = 0$ funziona. Questa è l'equazione dell'@ex:zp-factor-2.

(b) Trova un'equazione di secondo grado la cui unica radice sia 7.

Supponi $r = s = 7$: l'equazione $(x - 7)^2 = 0$, oppure $x^2 - 14x + 49 = 0$, ha l'unica radice 7.
:::

La forma normale nella @prop:zp-given-roots mostra una regolarità. Quando $a = 1$, il coefficiente di $x$ è meno la somma delle radici e il termine noto è il loro prodotto. Nell'esempio qui sopra, $-(2 + (-5)) = 3$ e $2 \cdot (-5) = -10$. Il Capitolo 11 studia questa regolarità per ogni equazione di secondo grado (@thm:vieta-factor).

La proposizione mostra anche che l'equazione con due radici date non è unica: ogni $a$ diverso da 0 ne dà una. Nella @fig:zp-given-roots le curve sono diverse, ma intersecano l'asse $x$ negli stessi due punti. In S17 la stessa idea permette di costruire polinomi di qualsiasi grado $n$ a partire da $n$ radici date, e mostra che un polinomio di grado $n$ ha al massimo $n$ radici.

::: pitfall pit:zp-sign-of-root (Il segno nel fattore)
La radice $r$ dà il fattore $x - r$, con segno meno. Quindi la radice $-5$ dà $x - (-5) = x + 5$, non $x - 5$. Verifica sostituendo la radice nel fattore: deve dare 0.
:::

::: check chk:zp-higher
1. Risolvi $2x^3 - 18x = 0$.
2. Risolvi $x^3 + x^2 - 4x - 4 = 0$.
3. Trova un'equazione di secondo grado in forma normale con radici 3 e $-4$.
4. Trova un'equazione di secondo grado a coefficienti interi con radici $\frac{2}{3}$ e 1.
:::
