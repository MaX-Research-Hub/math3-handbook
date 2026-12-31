---
title: Esercizi
source: content/T1-elementary-number-theory/08-pell/exercises.md
source_hash: "05ceea78"
translator: agent
reviewed_by: ""
---

::: exercise exr:pell-small {level=1}
Trova la soluzione fondamentale di $x^2 - d y^2 = 1$ per $d = 2, 3, 5, 6, 7$ provando $y = 1, 2, 3, \dots$. Poi confronta ogni risposta con il periodo di $\sqrt d$ e il @thm:pell-from-cf.
:::

::: exercise exr:pell-next {level=1}
Usa le soluzioni fondamentali per $d = 2$ e $d = 5$ per trovare le tre soluzioni positive successive di ogni equazione.
:::

::: exercise exr:pell-identity {level=1}
Verifica l'identità della @prop:pell-composition sviluppando i due membri. Poi componi $(9, 4)$ con se stesso per $d = 5$, e componi con se stesso la soluzione $(2, 1)$ di $x^2 - 5y^2 = -1$.
:::

::: exercise exr:pell-13-29 {level=2}
Usa gli sviluppi $\sqrt{13} = [3; \overline{1, 1, 1, 1, 6}]$ e $\sqrt{29} = [5; \overline{2, 1, 1, 2, 10}]$ per trovare le soluzioni positive minime di $x^2 - d y^2 = -1$ e $x^2 - d y^2 = 1$ per tutti e due i valori di $d$. Verifica che la seconda è il quadrato della prima.
:::

::: exercise exr:pell-near-isosceles {level=2}
Trova tutti i triangoli rettangoli a lati interi i cui cateti sono interi consecutivi $a$ e $a + 1$. Dimostra che l'ipotenusa $c$ soddisfa $(2a + 1)^2 - 2c^2 = -1$, ed elenca i primi quattro triangoli.
:::

::: exercise exr:pell-recurrence-3 {level=2}
Dimostra che le soluzioni positive di $x^2 - 3y^2 = 1$ soddisfano $x_{n+1} = 4x_n - x_{n-1}$ e $y_{n+1} = 4y_n - y_{n-1}$. Poi dimostra che $y_n$ è pari esattamente quando $n$ è pari.
:::

::: exercise exr:pell-no-negative {level=2}
Dimostra che $x^2 - d y^2 = -1$ non ha soluzione per $d = 3, 6, 7, 11, 12, 21, 34$. Per quali di questi valori basta una congruenza, e per quali serve il periodo?
:::

::: exercise exr:pell-brahmagupta-two {level=2}
Questa è la regola di Brahmagupta. Supponi $a^2 - d b^2 = -2$. Dimostra che $x = a^2 + 1$ e $y = ab$ risolvono $x^2 - d y^2 = 1$. Enuncia e dimostra la regola per $a^2 - d b^2 = 2$. Usala con $9^2 - 83 \cdot 1^2 = -2$, e con la terna $(221, 27, -2)$ del chakravala per $d = 67$.
:::

::: exercise exr:pell-classes-3 {level=2}
Dimostra che ogni soluzione di $x^2 - 3y^2 = -2$ è $\pm(1 + \sqrt 3)(2 + \sqrt 3)^n$ per un intero $n$. Quante classi ha $x^2 - 3y^2 = 6$?
:::

::: exercise exr:pell-prime-negative {level=3}
Sia $p \equiv 1 \pmod 4$ primo e sia $(x_1, y_1)$ la soluzione fondamentale di $x^2 - p y^2 = 1$. Dimostra che $x_1$ è dispari. Scomponi $(x_1 - 1)(x_1 + 1) = p y_1^2$ e dimostra che $x_1 \pm 1 = 2s^2$ e $x_1 \mp 1 = 2p t^2$ per una scelta dei segni, con $s$ e $t$ interi positivi. Escludi una scelta per la minimalità di $(x_1, y_1)$, e concludi dall'altra che $s^2 - p t^2 = -1$.
:::

::: exercise exr:pell-chakravala-start {level=3}
Dimostra che la prima terna del chakravala soddisfa $|k| < \sqrt d$. Poi dimostra che il passo della @prop:pell-chakravala dà anche $\gcd(b', k') = 1$, così che si possa fare il passo successivo.
:::

::: exercise exr:pell-square-triangular {level=3}
Sia $u_n$ l'$n$-esimo numero quadrato triangolare, con $u_0 = 0$, $u_1 = 1$, $u_2 = 36$. Dimostra che $u_{n+1} = 34u_n - u_{n-1} + 2$. Usa l'@ex:pell-triangular e la @prop:pell-recurrence.
:::

::: exercise exr:pell-group {level=3}
Sia $\eta$ una soluzione di $x^2 - d y^2 = -1$ con $\eta > 1$ minima. Dimostra che le soluzioni di $x^2 - d y^2 = \pm 1$ sono esattamente $\pm\eta^n$ per $n \in \mathbb{Z}$, e che $x^2 - d y^2 = -1$ vale esattamente per $n$ dispari.
:::

::: exercise exr:pell-cattle {level=4 source=lenstra2002}
Segui l'esposizione di Lenstra del problema dei buoi. Risolvi le sette condizioni lineari e dimostra che $4657$ deve dividere $m$. Ricava l'equazione $h^2 - D t^2 = 1$ della @sec:pell-cattle. Spiega perché la soluzione minima del problema dei buoi viene dalla soluzione fondamentale di questa equazione. Poi spiega perché $u^n$, dove $u$ è la soluzione fondamentale per $D_0 = 4729494$, richiede che $n$ sia un multiplo di 2329.
:::

::: exercise exr:pell-williams {level=4 source=williams1965}
Leggi come Williams, German e Zarnke risolsero il problema dei buoi nel 1965, e confronta il loro metodo con quello di Amthor descritto nella @sec:pell-cattle. Perché calcolare la frazione continua di $\sqrt D$ su tutto il suo periodo di 203254 termini è una pessima idea? Stima quante parole a 36 bit servono per un intero con 206545 cifre decimali.
:::

::: exercise exr:pell-table {level=2 compute=true}
Usa la funzione Go `Fundamental` per calcolare la soluzione fondamentale per ogni non quadrato $d \leq 1000$. Quale $d$ dà il valore di $x_1$ più grande e quante cifre ha? Per quanti $d \leq 1000$ il periodo di $\sqrt d$ è dispari? Confronta il tempo con `Chakravala`.
:::
