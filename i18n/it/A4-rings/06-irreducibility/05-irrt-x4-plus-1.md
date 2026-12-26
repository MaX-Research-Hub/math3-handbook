---
title: Un polinomio che si scompone modulo ogni primo
source: content/A4-rings/06-irreducibility/05-irrt-x4-plus-1.md
source_hash: "7f3c1868"
translator: agent
reviewed_by: ""
---

Per il @thm:irrt-mod-p, un polinomio monico irriducibile modulo un primo è irriducibile su $\mathbb{Q}$. Si potrebbe sperare nel viceversa: un polinomio irriducibile dovrebbe restare irriducibile modulo almeno un primo. Questa sezione mostra che la speranza fallisce già per $x^4 + 1$.

## L'enunciato

La dimostrazione richiede un fatto sui quadrati in $\mathbb{F}_p$.

::: lemma lem:irrt-squares (Prodotto di non quadrati)
Sia $p$ un primo dispari. Se $a$ e $b$ in $\mathbb{F}_p$ non sono nulli e non sono quadrati, allora $ab$ è un quadrato.
:::

::: proof
L'applicazione $s(c) = c^2$ è un omomorfismo dal gruppo $\mathbb{F}_p^\times$ degli elementi non nulli in sé stesso. Il suo nucleo è formato dalle radici di $x^2 - 1$, che sono $1$ e $-1$, e queste sono distinte poiché $p$ è dispari. Quindi l'immagine $H$, il gruppo dei quadrati non nulli, ha $(p - 1)/2$ elementi e ha indice 2 in $\mathbb{F}_p^\times$. Quindi $H$ ha una sola altra classe laterale, l'insieme dei non quadrati. Poiché $a$ e $b$ appartengono entrambi a quest'insieme, $b = ah$ per un certo $h \in H$. Allora $ab = a^2 h$ è un prodotto di due quadrati, e quindi un quadrato.
:::

::: lean lem:irrt-squares
:::

::: proposition prop:irrt-x4-plus-1 (Il polinomio $x^4 + 1$)
Il polinomio $x^4 + 1$ è irriducibile su $\mathbb{Q}$. Per ogni primo $p$, la sua riduzione modulo $p$ è riducibile in $\mathbb{F}_p[x]$.
:::

La prima parte usa una traslazione e il criterio di Eisenstein. La seconda parte usa il @lem:irrt-squares.

::: proof
*Su $\mathbb{Q}$.* Per il teorema del binomio,
$$ (x + 1)^4 + 1 = x^4 + 4x^3 + 6x^2 + 4x + 2 . $$
Questo è un polinomio di Eisenstein rispetto a 2: il primo 2 divide $4, 6, 4, 2$, il coefficiente direttore è 1 e $4 \nmid 2$. Quindi è irriducibile per il @thm:irrt-eisenstein, e lo è anche $x^4 + 1$ per la @prop:irrt-shift.

*Modulo 2.* L'applicazione di Frobenius dà $(x + 1)^4 = x^4 + 1$ in $\mathbb{F}_2[x]$.

*Modulo un primo dispari $p$.* Per il @lem:irrt-squares, uno tra $-1$, $2$ e $-2$ è un quadrato in $\mathbb{F}_p$. Infatti, se $-1$ e $2$ sono entrambi non quadrati, allora il loro prodotto $-2$ è un quadrato. In ogni caso scriviamo una scomposizione:

1. se $-1 = a^2$, allora $x^4 + 1 = x^4 - a^2 = (x^2 - a)(x^2 + a)$;
2. se $2 = b^2$, allora $x^4 + 1 = (x^2 + 1)^2 - 2x^2 = (x^2 + bx + 1)(x^2 - bx + 1)$;
3. se $-2 = c^2$, allora $x^4 + 1 = (x^2 - 1)^2 + 2x^2 = (x^2 + cx - 1)(x^2 - cx - 1)$.

In ogni caso $x^4 + 1$ è un prodotto di due polinomi di secondo grado in $\mathbb{F}_p[x]$, quindi è riducibile.
:::

::: lean prop:irrt-x4-plus-1
:::

Per esempio, modulo 3 si ha $-1 \equiv 2$, ed entrambi sono non quadrati, ma $-2 \equiv 1 = 1^2$. Quindi $c = 1$, e
$$ x^4 + 1 \equiv (x^2 + x - 1)(x^2 - x - 1) = (x^2 + x + 2)(x^2 + 2x + 2) \pmod 3 . $$
Modulo 5 si ha $-1 \equiv 4 = 2^2$, e $x^4 + 1 \equiv (x^2 - 2)(x^2 + 2)$. Modulo 7 si ha $2 \equiv 9 = 3^2$, e $x^4 + 1 \equiv (x^2 + 3x + 1)(x^2 - 3x + 1)$. I test del pacchetto scompongono $x^4 + 1$ modulo ogni primo inferiore a 100, e confermano che non è mai irriducibile.

## Quando i fattori sono lineari

Per alcuni primi i polinomi di secondo grado si spezzano ulteriormente. Modulo 17, l'elemento $2$ soddisfa $2^4 = 16 = -1$, quindi $2$ è una radice di $x^4 + 1$, e
$$ x^4 + 1 \equiv (x - 2)(x - 8)(x - 9)(x - 15) \pmod{17} . $$
Le radici sono $2, 2^3, 2^5, 2^7$ modulo 17. La proposizione seguente indica quali primi si comportano come 17.

::: proposition prop:irrt-x4-plus-1-roots (Radici di $x^4 + 1$ modulo $p$)
Sia $p$ un primo dispari. Allora $x^4 + 1$ ha una radice in $\mathbb{F}_p$ esattamente quando $p \equiv 1 \pmod 8$, e in tal caso è un prodotto di quattro fattori di primo grado distinti.
:::

::: proof
Supponiamo che $a^4 = -1$ in $\mathbb{F}_p$. Allora $a^8 = 1$ e $a^4 \neq 1$, poiché $-1 \neq 1$ per $p$ dispari. Quindi l'ordine di $a$ divide 8 ma non 4, ed è 8. Per il teorema di Lagrange l'ordine divide $p - 1$, quindi $p \equiv 1 \pmod 8$.

Viceversa, sia $8 \mid p - 1$. Il gruppo $\mathbb{F}_p^\times$ è ciclico (@prop:fab-field-cyclic), quindi ha un elemento $a$ di ordine 8. Allora $(a^4)^2 = 1$ e $a^4 \neq 1$, quindi $a^4 = -1$. Gli elementi $a, a^3, a^5, a^7$ sono distinti, e ciascuno è una radice, poiché $(a^k)^4 = (a^4)^k = (-1)^k = -1$ per $k$ dispari. Un polinomio di grado 4 con quattro radici distinte è il prodotto dei quattro fattori di primo grado (@thm:pring-roots).
:::

Per gli altri primi dispari, la @prop:irrt-x4-plus-1 dà due polinomi di secondo grado, e questi non hanno radici. Quindi i gradi dei fattori di $x^4 + 1$ modulo $p$ sono $1, 1, 1, 1$ quando $p = 2$ o $p \equiv 1 \pmod 8$, e $2, 2$ per tutti gli altri primi. La @fig:irrt-x4-plus-1 mostra i due schemi per i primi inferiori a 50.

::: figure fig:irrt-x4-plus-1 {fig=a4-irrt-x4-plus-1 width=0.95}
La scomposizione di $x^4 + 1$ modulo i primi $p < 50$. Ogni primo è una casella su una retta, etichettata con $p \bmod 8$. Una casella con quattro quadratini piccoli significa quattro fattori di primo grado, mentre una casella con due barre lunghe significa due fattori irriducibili di secondo grado. I primi 2, 17 e 41 hanno quattro fattori di primo grado, e $2$ dà la radice $1$ quattro volte. Gli altri primi hanno due fattori di secondo grado. Nessun primo lascia $x^4 + 1$ irriducibile.
:::

## Che cosa insegna l'esempio

Il criterio di grado della @prop:irrt-mod-p-degrees non può dimostrare che $x^4 + 1$ è irriducibile. Ogni primo ammette un fattore di grado 2, ed entrambi gli schemi sono compatibili con una scomposizione in due polinomi di secondo grado su $\mathbb{Q}$. È necessario il criterio di Eisenstein dopo una traslazione.

Le tre scomposizioni della dimostrazione spiegano anche da dove provengono i polinomi di secondo grado. Su $\mathbb{C}$ le radici di $x^4 + 1$ sono $(\pm 1 \pm i)/\sqrt 2$. Raggruppandole a coppie nei tre modi possibili si ottengono le tre scomposizioni
$$ (x^2 - i)(x^2 + i) , \qquad (x^2 + \sqrt 2 x + 1)(x^2 - \sqrt 2 x + 1) , \qquad (x^2 + \sqrt{-2} x - 1)(x^2 - \sqrt{-2} x - 1) . $$
Le tre scomposizioni richiedono $\sqrt{-1}$, $\sqrt 2$ oppure $\sqrt{-2}$. Nessuno di questi è razionale, quindi $x^4 + 1$ è irriducibile su $\mathbb{Q}$. Ma modulo ogni primo ne esiste uno. A5 dimostra una forma generale con la teoria di Galois: un polinomio su $\mathbb{Q}$ il cui gruppo di Galois non contiene un ciclo che attraversa tutte le radici è riducibile modulo ogni primo che non divide il suo discriminante. Per $x^4 + 1$ il gruppo di Galois ha quattro elementi e nessun elemento di ordine 4.

Lo stesso accade per $x^4 - 10x^2 + 1$, il polinomio che ha per radice $\sqrt 2 + \sqrt 3$ (@exr:irrt-biquadratic). Al contrario, $x^5 - x - 1$ è irriducibile modulo 3, quindi per quel polinomio un primo basta.

::: check chk:irrt-x4-plus-1
1. Trova la scomposizione di $x^4 + 1$ modulo 11 data dalla dimostrazione.
2. Trova le quattro radici di $x^4 + 1$ modulo 41.
3. $x^4 + 1$ è divisibile per $x^2 + 1$ modulo qualche primo?
4. Dimostra che $x^4 + 64$ è riducibile su $\mathbb{Q}$. Perché la stessa identità non scompone $x^4 + 1$?
:::
