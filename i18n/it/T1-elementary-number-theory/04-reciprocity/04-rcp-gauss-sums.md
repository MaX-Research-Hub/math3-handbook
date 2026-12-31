---
title: Somme di Gauss
source: content/T1-elementary-number-theory/04-reciprocity/04-rcp-gauss-sums.md
source_hash: "e443e8bb"
translator: agent
reviewed_by: ""
---

La seconda dimostrazione della legge richiede un nuovo oggetto. Sia $p$ un primo dispari e $\zeta = e^{2\pi i/p} = \cos(2\pi/p) + i \sin(2\pi/p)$. Allora $\zeta^p = 1$, quindi $\zeta^a$ dipende solo da $a$ modulo $p$, e $1, \zeta, \dots, \zeta^{p-1}$ sono i vertici di un poligono regolare di $p$ lati sulla circonferenza goniometrica. Per un intero $m$ con $p \nmid m$, la somma della serie geometrica dà
$$
\sum_{a=0}^{p-1} \zeta^{am} = \frac{\zeta^{pm} - 1}{\zeta^m - 1} = 0.
$$

::: definition def:rcp-gauss-sum
Sia $p$ un primo dispari. La **somma di Gauss** modulo $p$ è il numero complesso
$$
g = \sum_{a=1}^{p-1} \left(\frac{a}{p}\right) \zeta^a.
$$
È il valore $g = G(\zeta)$ del polinomio $G(x) = \sum_{a=1}^{p-1} \left(\frac{a}{p}\right) x^a$, i cui coefficienti sono $\pm 1$.
:::

Quindi $g$ somma i vertici $\zeta^a$ per i residui $a$ e li sottrae per i non residui.

::: example ex:rcp-gauss-five
Per $p = 5$ i residui sono 1 e 4, quindi $g = \zeta - \zeta^2 - \zeta^3 + \zeta^4$. Poiché $\zeta^4 = \overline{\zeta}$ e $\zeta^3 = \overline{\zeta^2}$, si ha $2 \cos 72^\circ - 2 \cos 144^\circ$. Con $\cos 72^\circ = (\sqrt 5 - 1)/4$ e $\cos 144^\circ = -(\sqrt 5 + 1)/4$,
$$
g = \frac{\sqrt 5 - 1}{2} + \frac{\sqrt 5 + 1}{2} = \sqrt 5.
$$
La @fig:rcp-gauss-sum-five rappresenta i quattro termini come vettori.
:::

::: figure fig:rcp-gauss-sum-five {fig=t1-rcp-gauss-sum-five width=0.5}
La somma di Gauss per $p = 5$. I termini $\zeta$ e $\zeta^4$ (blu) sono vertici del pentagono regolare, mentre $-\zeta^2$ e $-\zeta^3$ (arancione) sono vertici ruotati di $180^\circ$. Messi uno di seguito all'altro, i quattro vettori terminano in $\sqrt 5 \approx 2.236$ sull'asse reale.
:::

Per $p = 13$ i residui 1, 3, 4, 9, 10, 12 formano coppie $a$, $13 - a$, poiché $-1$ è un residuo. Quindi
$$
g = 2\bigl(\cos\tfrac{2\pi}{13} + \cos\tfrac{6\pi}{13} + \cos\tfrac{8\pi}{13}\bigr) - 2\bigl(\cos\tfrac{4\pi}{13} + \cos\tfrac{10\pi}{13} + \cos\tfrac{12\pi}{13}\bigr) \approx 3.6056,
$$
e $\sqrt{13} \approx 3.6056$. La @fig:rcp-gauss-sum mostra i dodici termini. In tutti e due gli esempi $g^2 = p$. Per $p = 3$, $g = \zeta - \zeta^2 = i\sqrt 3$, e $g^2 = -3$. La regola generale è il risultato principale di questa sezione.

::: figure fig:rcp-gauss-sum {fig=t1-rcp-gauss-sum width=0.6}
I dodici termini $\left(\frac{a}{13}\right) \zeta^a$ della somma di Gauss modulo 13, messi uno di seguito all'altro. I termini per $a$ e $13 - a$ sono immagini speculari, quindi il percorso è simmetrico rispetto alla verticale per il suo punto medio. Termina in $\sqrt{13}$.
:::

## Sostituzioni

Le congruenze di polinomi modulo $x^p - 1$ tengono conto della regola $\zeta^p = 1$. Due polinomi $A$ e $B$ a coefficienti interi sono congruenti modulo $x^p - 1$ se $A - B = (x^p - 1) U$ per un polinomio $U$ a coefficienti interi. Poiché $x^p - 1$ divide $x^m - x^{m-p}$ per $m \geq p$, ogni potenza $x^m$ è congruente a $x^r$, con $r$ il resto di $m$ modulo $p$. Sostituendo $x = \zeta$ in una congruenza di questo tipo ottieni un'equazione, poiché $\zeta^p - 1 = 0$.

::: proposition prop:rcp-shift (Somme di Gauss con un fattore)
Sia $p \nmid b$. Allora $G(x^b) \equiv \left(\frac{b}{p}\right) G(x)$ modulo $x^p - 1$. Quindi
$$
\sum_{a=1}^{p-1} \left(\frac{a}{p}\right) \zeta^{ab} = \left(\frac{b}{p}\right) g.
$$
:::

::: proof
$G(x^b) = \sum_a \left(\frac{a}{p}\right) x^{ab}$, e $x^{ab} \equiv x^{c}$ con $c \equiv ab \pmod p$, $0 < c < p$. Quando $a$ percorre $1, \dots, p - 1$, anche $c$ li percorre, poiché $b$ è invertibile. Per la @prop:qres-multiplicative, $\left(\frac{c}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$, quindi $\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)\left(\frac{c}{p}\right)$. Quindi $G(x^b) \equiv \left(\frac{b}{p}\right) \sum_c \left(\frac{c}{p}\right) x^c$. Per la seconda affermazione, poni $x = \zeta$.
:::

## Il quadrato di una somma di Gauss

Sia $\Phi_p(x) = 1 + x + x^2 + \dots + x^{p-1}$. Allora $(x - 1) \Phi_p(x) = x^p - 1$, e $\Phi_p(\zeta) = 0$, dalla somma qui sopra con $m = 1$.

::: theorem thm:rcp-gauss-sum-square (Il quadrato di una somma di Gauss)
Sia $p$ un primo dispari. Allora
$$
G(x)^2 \equiv \left(\frac{-1}{p}\right) \bigl(p - \Phi_p(x)\bigr) \pmod{x^p - 1}, \qquad g^2 = \left(\frac{-1}{p}\right) p.
$$
:::

::: proof
Poni $\varepsilon = \left(\frac{-1}{p}\right)$. Sviluppa $G(x)^2 = \sum_{a, b} \left(\frac{ab}{p}\right) x^{a+b}$ e riduci gli esponenti modulo $p$. Il coefficiente di $x^m$, per $0 \leq m < p$, diventa $c_m = \sum_{a} \left(\frac{a(m - a)}{p}\right)$, una somma su tutti gli $a$ modulo $p$, poiché i termini con $a \equiv 0$ o $a \equiv m$ sono nulli.

Per $m = 0$: $\left(\frac{-a^2}{p}\right) = \varepsilon$ per ognuno dei $p - 1$ elementi invertibili $a$, quindi $c_0 = \varepsilon (p - 1)$.

Per $m \not\equiv 0$: poni $a = mt$. Quando $a$ percorre le classi modulo $p$, anche $t$ le percorre, e $a(m - a) = m^2 t(1 - t)$. Quindi
$$
c_m = \sum_t \left(\frac{t(1 - t)}{p}\right) = \varepsilon \sum_t \left(\frac{t^2 - t}{p}\right) = \varepsilon \sum_t \left(\frac{4t^2 - 4t}{p}\right) = \varepsilon \sum_t \left(\frac{(2t - 1)^2 - 1}{p}\right).
$$
Quando $t$ percorre le classi, anche $2t - 1$ le percorre, quindi la @prop:qres-quadratic-sum con $a = -1$ dà $c_m = -\varepsilon$. Quindi
$$
G(x)^2 \equiv \varepsilon (p - 1) - \varepsilon (x + x^2 + \dots + x^{p-1}) = \varepsilon \bigl(p - \Phi_p(x)\bigr).
$$
Poni $x = \zeta$ e usa $\Phi_p(\zeta) = 0$ per ottenere $g^2 = \varepsilon p$.
:::

Quindi $g = \pm\sqrt p$ per $p \equiv 1 \pmod 4$ e $g = \pm i \sqrt p$ per $p \equiv 3 \pmod 4$. Gauss lo sapeva nel 1801, ma il segno gli costò altri quattro anni. Dimostrò nel 1805 che il segno è sempre $+$, e pubblicò la dimostrazione nel 1811. Gli esempi $p = 3, 5, 13$ qui sopra sono coerenti. La radice quadrata $\sqrt{\pm p}$ è ora espressa come somma di radici dell'unità, e questo è il fatto che la sezione successiva trasforma in una dimostrazione della legge.

::: check chk:rcp-gauss-sums
1. Scrivi la somma di Gauss modulo 7 come somma di potenze di $\zeta$, e di' quanto vale $g^2$.
2. Per $p = 5$ e $b = 2$, verifica la @prop:rcp-shift: scrivi esplicitamente $\sum_a \left(\frac{a}{5}\right) \zeta^{2a}$.
3. Trova il coefficiente $c_m$ della dimostrazione per $p = 5$ e $m = 1$ elencando i termini.
:::
