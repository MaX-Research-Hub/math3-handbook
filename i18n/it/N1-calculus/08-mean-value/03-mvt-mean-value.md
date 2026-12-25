---
title: Il teorema del valor medio
source: content/N1-calculus/08-mean-value/03-mvt-mean-value.md
source_hash: "79ad7208"
translator: agent
reviewed_by: ""
---

Inclina la figura del teorema di Rolle in modo che i due estremi stiano ad altezze diverse. La tangente orizzontale diventa una tangente parallela alla corda. Questo è il teorema del valor medio, e la dimostrazione toglie l'inclinazione.

::: theorem thm:mean-value (Teorema del valor medio)
Sia $f$ continua su $[a, b]$ e derivabile su $(a, b)$, con $a < b$. Allora esiste un $c \in (a, b)$ tale che
$$ f'(c) = \frac{f(b) - f(a)}{b - a} . $$ {#eq:mvt-mean-value}
:::

::: proof
Sia $m = \big(f(b) - f(a)\big)/(b - a)$ la pendenza della corda, e sia $\ell(x) = f(a) + m(x - a)$ la retta per $(a, f(a))$ e $(b, f(b))$. La funzione $g = f - \ell$ è continua su $[a, b]$ e derivabile su $(a, b)$, con $g'(x) = f'(x) - m$. Inoltre $g(a) = 0$ e $g(b) = f(b) - f(a) - m(b - a) = 0$. Per il @thm:rolle esiste un $c \in (a, b)$ con $g'(c) = 0$, cioè $f'(c) = m$.
:::

::: lean thm:mean-value
:::

In Italia il **teorema del valor medio** (@thm:mean-value) è noto anche come teorema di Lagrange. In termini di moto, sia $f(t)$ la posizione di un'automobile al tempo $t$. Allora il membro di destra dell'@eq:mvt-mean-value è la velocità media su $[a, b]$, e $f'(c)$ è la velocità al tempo $c$. Il teorema garantisce un istante in cui la velocità è uguale a quella media. Sono utili altre due forme dell'@eq:mvt-mean-value. La prima è
$$ f(b) - f(a) = f'(c)\,(b - a) . $$
La seconda pone $b = a + h$ e scrive $c = a + \theta h$ con $0 < \theta < 1$:
$$ f(a + h) = f(a) + f'(a + \theta h)\, h . $$
Confronta con l'approssimazione lineare della @prop:linear-approximation. Lì la pendenza è $f'(a)$ e c'è un termine di errore. Qui non c'è termine di errore, ma la pendenza è quella in un punto sconosciuto fra $a$ e $a + h$. Questa forma vale anche per $h < 0$: si applica il teorema a $[a + h, a]$.

::: example ex:mvt-root-101 (Una stima di una radice)
Sia $f(x) = \sqrt x$ su $[100, 101]$. Il teorema del valor medio fornisce un $c \in (100, 101)$ con
$$ \sqrt{101} - 10 = \frac{1}{2\sqrt c} . $$
Poiché $10 < \sqrt c < \sqrt{101} < 11$, il membro di destra sta fra $\tfrac1{22}$ e $\tfrac1{20}$. Quindi $10.045 < \sqrt{101} < 10.05$. Infatti $\sqrt{101} = 10.0498\ldots$. Il teorema dà limiti sicuri, non solo un valore approssimato, perché si conosce l'intervallo in cui cade $c$.
:::

Cauchy dimostrò una forma del teorema con due funzioni. Immagina un punto che si muove nel piano, con posizione $\big(g(t), f(t)\big)$ al tempo $t$. La corda dal punto iniziale al punto finale ha direzione $\big(g(b) - g(a), f(b) - f(a)\big)$, e la velocità al tempo $t$ è $\big(g'(t), f'(t)\big)$. Il teorema afferma che in un certo istante la velocità è parallela alla corda, come nella @fig:mvt-cauchy-mvt.

::: theorem thm:cauchy-mean-value (Teorema del valor medio di Cauchy)
Siano $f$ e $g$ continue su $[a, b]$ e derivabili su $(a, b)$, con $a < b$. Allora esiste un $c \in (a, b)$ tale che
$$ \big(f(b) - f(a)\big)\, g'(c) = \big(g(b) - g(a)\big)\, f'(c) . $$
Inoltre, se $g'(x) \ne 0$ per ogni $x \in (a, b)$, allora $g(b) \ne g(a)$ e
$$ \frac{f(b) - f(a)}{g(b) - g(a)} = \frac{f'(c)}{g'(c)} . $$ {#eq:mvt-cauchy}
:::

::: proof
Sia $h(x) = \big(f(b) - f(a)\big) g(x) - \big(g(b) - g(a)\big) f(x)$. È continua su $[a, b]$ e derivabile su $(a, b)$. Sviluppando i prodotti si trova
$$ h(a) = f(b) g(a) - f(a) g(b) = h(b) . $$
Per il @thm:rolle esiste un $c \in (a, b)$ con $h'(c) = 0$, che è la prima affermazione. Se $g' \ne 0$ su $(a, b)$, allora $g(b) \ne g(a)$, perché altrimenti il @thm:rolle applicato a $g$ fornirebbe uno zero di $g'$. Si può dunque dividere per $g'(c)$ e per $g(b) - g(a)$, e si ottiene l'@eq:mvt-cauchy.
:::

::: figure fig:mvt-cauchy-mvt {fig=n1-cauchy-mvt width=0.75}
La curva $t \mapsto \big(g(t), f(t)\big) = (3t - t^2, t)$ per $0 \le t \le 2.5$, da $(0, 0)$ a $(1.25, 2.5)$, e la sua corda. Al tempo $t = 1.25$ la velocità $\big(g'(t), f'(t)\big) = (0.5, 1)$ è parallela alla corda, e la retta tangente in quel punto è disegnata a colori. La curva torna indietro da $t = 1.5$ in poi, quindi non è il grafico di una funzione di $g$.
:::

Per $g(x) = x$ il teorema di Cauchy è il teorema del valor medio. Non si può dimostrarlo applicando il teorema del valor medio separatamente a $f$ e a $g$: si otterrebbero due punti $c_1$ e $c_2$, in generale diversi, come mostra l'@exr:mvt-cauchy-practice. La forma di Cauchy è lo strumento per la regola di L'Hôpital nella @sec:mvt-lhopital.

::: check chk:mvt-mean-value
1. Trova tutti i punti $c$ che il teorema del valor medio fornisce per $x^3$ su $[0, 3]$.
2. Usa il teorema del valor medio per dimostrare che $\sqrt{1 + x} < 1 + \tfrac x2$ per $x > 0$.
3. Un'automobile percorre 100 chilometri in 70 minuti. Dimostra che in un certo istante la sua velocità superò 85 chilometri orari.
:::
