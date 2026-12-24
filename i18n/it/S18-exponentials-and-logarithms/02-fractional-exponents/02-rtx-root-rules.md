---
title: "Regole per le radici"
source: content/S18-exponentials-and-logarithms/02-fractional-exponents/02-rtx-root-rules.md
source_hash: "80165b0f"
translator: agent
reviewed_by: ""
---

Prendi un cubo con spigolo $s$ e volume $V = s^3$. Raddoppia ogni spigolo. Il nuovo cubo è formato da 8 copie del precedente, come mostra la @fig:rtx-scale, quindi il suo volume è $8V$. Il suo spigolo è $2s$. Quindi $\sqrt[3]{8V} = 2\sqrt[3]{V} = \sqrt[3]{8} \cdot \sqrt[3]{V}$. La radice cubica di un prodotto è il prodotto delle radici cubiche. Questa sezione dimostra questa regola e altre tre.

::: figure fig:rtx-scale {fig=s18-rtx-scale width=0.85}
(a) Un cubo con spigolo $s$ e volume $V$. (b) Il cubo con spigolo $2s$ è formato da 8 copie, quindi il suo volume è $8V$ e $\sqrt[3]{8V} = 2\sqrt[3]{V}$.
:::

Tutte le dimostrazioni usano una sola idea. Per dimostrare che un numero $x$ è $\sqrt[n]{a}$, verifica che $x^n = a$ e, per $n$ pari, anche che $x \ge 0$. Per la @prop:rtx-power-order nessun altro numero supera questa verifica. In questa sezione i numeri sotto un segno di radice di indice pari sono 0 o positivi.

## Prodotti e quozienti

::: proposition prop:rtx-product (La radice di un prodotto)
Sia $n \ge 2$. Per $a \ge 0$ e $b \ge 0$, e per tutti i reali $a$ e $b$ quando $n$ è dispari,

$$\sqrt[n]{ab} = \sqrt[n]{a} \cdot \sqrt[n]{b}.$$
:::

::: proof
Sia $x = \sqrt[n]{a} \cdot \sqrt[n]{b}$. Per la proprietà $(uv)^n = u^n v^n$ di S15, $x^n = \left(\sqrt[n]{a}\right)^n \left(\sqrt[n]{b}\right)^n = ab$. Per $n$ pari entrambe le radici sono 0 o positive, quindi $x \ge 0$. Quindi $x$ è la radice $n$-esima di $ab$.
:::

::: proposition prop:rtx-quotient (La radice di un quoziente)
Nelle stesse condizioni, e con $b \ne 0$, $\sqrt[n]{\dfrac{a}{b}} = \dfrac{\sqrt[n]{a}}{\sqrt[n]{b}}$.
:::

::: proof
Sia $x = \frac{\sqrt[n]{a}}{\sqrt[n]{b}}$. Allora $x^n = \frac{a}{b}$ per la proprietà $\left(\frac{u}{v}\right)^n = \frac{u^n}{v^n}$, e $x \ge 0$ per $n$ pari.
:::

Queste sono la @prop:surd-product e la @prop:surd-quotient di S15 per ogni indice. Le usiamo come lì, per estrarre dalla radice una potenza perfetta.

::: example ex:rtx-simplify
Semplifica (a) $\sqrt[3]{54}$, (b) $\sqrt[4]{48}$, (c) $\sqrt[3]{-250}$ e (d) $\sqrt[3]{16} + \sqrt[3]{54}$.

(a) $54 = 27 \cdot 2$, quindi $\sqrt[3]{54} = \sqrt[3]{27} \cdot \sqrt[3]{2} = 3\sqrt[3]{2}$.

(b) $48 = 16 \cdot 3$, quindi $\sqrt[4]{48} = 2\sqrt[4]{3}$.

(c) $-250 = (-125) \cdot 2$, quindi $\sqrt[3]{-250} = -5\sqrt[3]{2}$.

(d) $\sqrt[3]{16} = 2\sqrt[3]{2}$ e $\sqrt[3]{54} = 3\sqrt[3]{2}$. Sono radicali simili, con lo stesso indice e lo stesso numero sotto la radice, quindi la somma è $5\sqrt[3]{2}$.
:::

Come in S15, un radicale è nella forma più semplice quando nessun fattore sotto il segno di radice è una potenza $n$-esima diversa da 1 e nessuna radice resta al denominatore.

::: example ex:rtx-denominator
Scrivi $\dfrac{6}{\sqrt[3]{2}}$ senza radici al denominatore.

Serve un cubo sotto la radice al denominatore. Moltiplica numeratore e denominatore per $\sqrt[3]{4}$: allora $\sqrt[3]{2} \cdot \sqrt[3]{4} = \sqrt[3]{8} = 2$. Quindi $\dfrac{6}{\sqrt[3]{2}} = \dfrac{6\sqrt[3]{4}}{2} = 3\sqrt[3]{4}$. Moltiplicare per $\sqrt[3]{2}$ non basta, perché $\sqrt[3]{2} \cdot \sqrt[3]{2} = \sqrt[3]{4}$ non è un numero intero.
:::

## Una radice di una radice, e una potenza di una radice

Qual è la radice quadrata della radice quadrata di 81? È $\sqrt{9} = 3$, che è anche $\sqrt[4]{81}$. La @fig:rtx-root-root mostra questo come due macchine in fila.

::: figure fig:rtx-root-root {fig=s18-rtx-root-root width=0.85}
Due macchine per la radice quadrata in fila fanno il lavoro di una macchina per la radice quarta: $81 \to 9 \to 3$ e $81 \to 3$. Allo stesso modo, una radice quadrata dopo una radice cubica è una radice sesta: $64 \to 4 \to 2$.
:::

::: proposition prop:rtx-root-root (Una radice di una radice)
Siano $m, n \ge 2$ numeri interi e $a \ge 0$. Allora $\sqrt[m]{\sqrt[n]{a}} = \sqrt[mn]{a}$.
:::

::: proof
Sia $x = \sqrt[m]{\sqrt[n]{a}}$. Allora $x \ge 0$ e $x^{mn} = \left(x^m\right)^n = \left(\sqrt[n]{a}\right)^n = a$. Quindi $x$ è la radice $mn$-esima di $a$.
:::

::: proposition prop:rtx-power-root (Una potenza di una radice)
Sia $n \ge 2$ un numero intero e $m$ un intero. Sia $a \ge 0$, e $a > 0$ quando $m \le 0$. Allora $\left(\sqrt[n]{a}\right)^m = \sqrt[n]{a^m}$.
:::

::: proof
Sia $x = \left(\sqrt[n]{a}\right)^m$. Allora $x \ge 0$ e per la proprietà $\left(u^m\right)^n = u^{mn} = \left(u^n\right)^m$ per esponenti interi, $x^n = \left(\left(\sqrt[n]{a}\right)^n\right)^m = a^m$. Quindi $x$ è la radice $n$-esima di $a^m$.
:::

Quindi $\left(\sqrt[3]{8}\right)^2 = 2^2 = 4$ e $\sqrt[3]{8^2} = \sqrt[3]{64} = 4$. Il primo modo è più facile a mano: prendi prima la radice, mentre il numero è piccolo.

## Le somme sono diverse

::: pitfall pit:rtx-sum ($\sqrt[3]{8 + 27}$ è uguale a $\sqrt[3]{8} + \sqrt[3]{27}$?)
No. Le regole riguardano prodotti e quozienti. Qui $\sqrt[3]{8} + \sqrt[3]{27} = 2 + 3 = 5$, ma $5^3 = 125$, non 35. Infatti $\sqrt[3]{35} \approx 3.27$. La @fig:rtx-sum-pitfall lo mostra: un cubo che contiene quanto due cubi insieme è molto più piccolo del cubo che ha per spigolo la somma dei loro spigoli.
:::

::: figure fig:rtx-sum-pitfall {fig=s18-rtx-sum-pitfall width=0.9}
(a) Due cubi con spigoli 2 e 3, volumi 8 e 27. (b) Un cubo con volume $8 + 27 = 35$ ha spigolo $\sqrt[3]{35} \approx 3.27$, non $2 + 3 = 5$. Il quadrato tratteggiato mostra lo spigolo 5.
:::

::: check chk:rtx-root-rules
1. Semplifica $\sqrt[3]{40}$, $\sqrt[4]{162}$ e $\sqrt[5]{-64}$.
2. Calcola $\sqrt[3]{4} \cdot \sqrt[3]{16}$ e $\dfrac{\sqrt[4]{48}}{\sqrt[4]{3}}$.
3. Scrivi $\sqrt{\sqrt[3]{5}}$ come un'unica radice e calcola $\left(\sqrt[5]{32}\right)^3$.
4. Scrivi $\dfrac{10}{\sqrt[3]{5}}$ senza radici al denominatore.
:::
