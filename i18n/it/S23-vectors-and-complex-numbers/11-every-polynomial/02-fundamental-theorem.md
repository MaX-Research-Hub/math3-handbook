---
title: Il teorema fondamentale dell'algebra
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/02-fundamental-theorem.md
source_hash: "0fc29895"
translator: agent
reviewed_by: ""
---

Il polinomio reale $x^2 + 1$ non ha radici reali. I numeri complessi sono stati introdotti proprio per dargliene una, il numero $i$. Viene spontanea una domanda: servono altri numeri nuovi per $z^2 = i$, o per $z^5 + z + 1 = 0$? Il Capitolo 10 ha mostrato che $z^n = w$ ha sempre soluzioni in $\mathbb{C}$. La risposta è la stessa per tutti i polinomi.

::: theorem thm:fta-fundamental (Teorema fondamentale dell'algebra)
Ogni polinomio di grado $n \ge 1$ a coefficienti complessi ha almeno una radice complessa.
:::

Questo enunciato è il **teorema fondamentale dell'algebra**. La Sezione 3 spiega perché è vero, con un disegno di circonferenze e delle loro immagini. Quella spiegazione usa due fatti sulle funzioni continue, che dimostreremo nei volumi successivi. Gauss pubblicò una dimostrazione completa nel 1816 (vedi le note).

::: lean thm:fta-fundamental
:::

Il teorema dà una radice. Il teorema del fattore dà poi tutte le altre.

::: corollary cor:fta-linear-factors (Fattori di grado uno)
Sia $p$ un polinomio di grado $n \ge 1$ a coefficienti complessi e coefficiente direttore $a_n$. Allora esistono numeri complessi $z_1, z_2, \dots, z_n$, non necessariamente distinti, tali che
$$ p(z) = a_n\,(z - z_1)(z - z_2) \cdots (z - z_n). $$ {#eq:fta-linear-factors}
Le radici di $p$ sono i numeri $z_1, \dots, z_n$, e nessun altro.
:::

::: proof
Procediamo per induzione su $n$. Per $n = 1$, $a_1 z + a_0 = a_1\left(z - \left(-\frac{a_0}{a_1}\right)\right)$. Sia $n \ge 2$. Per il @thm:fta-fundamental, $p$ ha una radice $z_1$, e per il @thm:fta-factor, $p(z) = (z - z_1)\,q(z)$, dove $q$ ha grado $n - 1$ e coefficiente direttore $a_n$. Per l'ipotesi induttiva, $q(z) = a_n(z - z_2) \cdots (z - z_n)$. Per l'ultima affermazione, poniamo $z = c$ nell'@eq:fta-linear-factors. Il prodotto è $0$ esattamente quando un fattore $c - z_j$ è $0$.
:::

::: lean cor:fta-linear-factors
:::

Un numero può comparire più volte nell'elenco $z_1, \dots, z_n$. Per esempio, $z^3 - 3z + 2 = (z - 1)^2(z + 2)$. Il numero di volte in cui $c$ compare è la [molteplicità]{.idx} della radice $c$. Qui $1$ è una radice di molteplicità $2$, e $-2$ è una radice di molteplicità $1$. Se contiamo ogni radice tante volte quante è la sua molteplicità, un polinomio di grado $n$ ha esattamente $n$ radici.

::: example ex:fta-z4-minus-1
Le radici di $z^4 - 1$ sono le radici quarte dell'unità $1, i, -1, -i$. Quindi
$$ z^4 - 1 = (z - 1)(z - i)(z + 1)(z + i). $$
Allo stesso modo $z^n - 1 = (z - 1)(z - \omega)(z - \omega^2) \cdots (z - \omega^{n - 1})$ per ogni $n \ge 1$.
:::

I fattori mostrano anche la grandezza di $p(z)$. Prendi il modulo di entrambi i membri dell'@eq:fta-linear-factors:
$$ |p(z)| = |a_n|\,|z - z_1|\,|z - z_2| \cdots |z - z_n|. $$ {#eq:fta-distances}
Ogni $|z - z_j|$ è la distanza da $z$ alla radice $z_j$. Quindi $|p(z)|$ è $|a_n|$ volte il prodotto delle distanze da $z$ alle radici (@fig:fta-product). Vale $0$ esattamente nelle radici, ed è piccolo vicino a una radice.

::: figure fig:fta-product {fig=s23-fta-product width=0.5}
Per $p(z) = z^3 - z + 1$ e $z = 1 + i$, il prodotto $d_1 d_2 d_3$ delle distanze dalle tre radici è $|p(1 + i)| = |-2 + i| = \sqrt{5}$.
:::

## Polinomi a coefficienti reali

Un polinomio a coefficienti reali è anche un polinomio a coefficienti complessi, quindi ha $n$ radici complesse. Queste radici hanno una simmetria.

::: theorem thm:fta-conjugate-roots (Radici coniugate)
Sia $p$ un polinomio a coefficienti reali. Se $c$ è una radice di $p$, allora anche $\overline{c}$ è una radice di $p$.
:::

::: proof
Il coniugato di una somma è la somma dei coniugati, e il coniugato di un prodotto è il prodotto dei coniugati (Capitolo 7). Un numero reale $a$ soddisfa $\overline{a} = a$. Quindi
$$ \overline{p(c)} = \overline{a_n}\,\overline{c}^{\,n} + \dots + \overline{a_1}\,\overline{c} + \overline{a_0} = a_n\,\overline{c}^{\,n} + \dots + a_1\,\overline{c} + a_0 = p(\overline{c}). $$
Se $p(c) = 0$, allora $p(\overline{c}) = \overline{0} = 0$.
:::

::: lean thm:fta-conjugate-roots
:::

Le radici di un polinomio reale sono quindi simmetriche rispetto all'asse reale. Il pannello (a) della @fig:fta-conjugate mostra le cinque radici di $z^5 + z + 1$. Due sono le radici cubiche dell'unità $\omega$ e $\overline{\omega}$, poiché $z^5 + z + 1 = (z^2 + z + 1)(z^3 - z^2 + 1)$.

::: figure fig:fta-conjugate {fig=s23-fta-conjugate width=0.8}
(a) Le radici di $z^5 + z + 1$ vengono a coppie coniugate, più una radice reale. (b) Le radici di $z^3 - i$ sono $-i$ e $\pm\frac{\sqrt{3}}{2} + \frac{1}{2}\,i$. Il coniugato $i$ della radice $-i$ non è una radice.
:::

::: pitfall pit:fta-real-coefficients (I coefficienti devono essere reali)
Il @thm:fta-conjugate-roots richiede coefficienti reali. Il polinomio $z - i$ ha la radice $i$, ma non la radice $-i$. Il pannello (b) della @fig:fta-conjugate mostra $z^3 - i$: la radice $-i$ c'è, ma il suo coniugato no. Prima di usare le radici coniugate, controlla che tutti i coefficienti siano reali.
:::

Per una coppia di radici coniugate $c$ e $\overline{c}$, il prodotto dei due fattori è reale:
$$ (z - c)(z - \overline{c}) = z^2 - (c + \overline{c})\,z + c\,\overline{c} = z^2 - 2\operatorname{Re} c \; z + |c|^2. $$ {#eq:fta-real-quadratic}
Otteniamo così una scomposizione con soli numeri reali.

::: corollary cor:fta-real-factors (Fattori reali)
Ogni polinomio di grado $n \ge 1$ a coefficienti reali è il prodotto di un numero reale, di fattori reali $x - r$ e di fattori reali $x^2 + bx + d$ con $b^2 - 4d < 0$.
:::

::: proof
Procediamo per induzione su $n$. Se $p$ ha una radice reale $r$, allora $p(x) = (x - r)\,q(x)$. La divisione nella dimostrazione del @thm:fta-factor usa solo i coefficienti di $p$ e il numero $r$, quindi $q$ ha coefficienti reali. Altrimenti $p$ ha una radice $c$ che non è reale, per il @thm:fta-fundamental, e anche $\overline{c} \ne c$ è una radice. Applicando due volte il @thm:fta-factor, $p(x) = (x - c)(x - \overline{c})\,q(x)$, e il prodotto dei primi due fattori è il polinomio reale di secondo grado $s(x)$ dell'@eq:fta-real-quadratic. Non ha radici reali, quindi $b^2 - 4d < 0$. Anche $q$ ha coefficienti reali. Infatti sia $\overline{q}$ il polinomio i cui coefficienti sono i coniugati di quelli di $q$. Allora $s\,\overline{q} = \overline{p} = p = s\,q$, quindi $s\,(q - \overline{q})$ è il polinomio nullo. Se $q - \overline{q}$ non fosse nullo, il prodotto avrebbe un coefficiente direttore diverso da $0$. Quindi $q = \overline{q}$. Applichiamo l'ipotesi induttiva a $q$.
:::

::: lean cor:fta-real-factors
:::

::: example ex:fta-leibniz
Scomponiamo $x^4 + 1$ in fattori reali.

Le radici di $z^4 = -1$ sono $\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$ e $-\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$. Per la prima coppia, $2\operatorname{Re} c = \sqrt{2}$ e $|c|^2 = 1$. Per la seconda coppia, $2\operatorname{Re} c = -\sqrt{2}$ e $|c|^2 = 1$. Per l'@eq:fta-real-quadratic,
$$ x^4 + 1 = \left(x^2 - \sqrt{2}\,x + 1\right)\left(x^2 + \sqrt{2}\,x + 1\right). $$
Verifica: il prodotto è $(x^2 + 1)^2 - 2x^2 = x^4 + 1$. La @fig:fta-real-factors mostra le due coppie.
:::

::: figure fig:fta-real-factors {fig=s23-fta-real-factors width=0.55}
Le quattro radici di $x^4 + 1$. Ogni coppia coniugata dà un fattore reale di secondo grado.
:::

I fattori di secondo grado hanno grado pari. Quindi un polinomio reale di grado dispari deve avere un fattore $x - r$.

::: corollary cor:fta-odd-degree (Grado dispari)
Ogni polinomio di grado dispari a coefficienti reali ha almeno una radice reale.
:::

::: proof
Nel @cor:fta-real-factors, il grado di $p$ è il numero dei fattori $x - r$ più il doppio del numero dei fattori di secondo grado. Se il grado è dispari, il numero dei fattori $x - r$ è dispari, quindi è almeno $1$, e $r$ è una radice reale.
:::

::: lean cor:fta-odd-degree
:::

Lo si vede anche dal grafico: per grado dispari e $a_n > 0$, $p(x)$ è negativo quando $x$ è molto a sinistra e positivo quando $x$ è molto a destra, quindi il grafico attraversa l'asse $x$. Il pannello (a) della @fig:fta-opening ne è un esempio. Per grado pari non esiste una regola simile: $x^4 + 1$ non ha radici reali.

::: check chk:fta-fundamental
1. Un polinomio a coefficienti reali ha le radici $3$ e $2 - i$. Trova un'altra radice.
2. Scomponi $z^2 + 2z + 5$ in fattori di grado $1$, e $x^3 - 8$ in fattori reali.
3. Un polinomio di grado $3$ a coefficienti reali può avere esattamente due radici reali, ciascuna di molteplicità $1$? Spiega.
:::
