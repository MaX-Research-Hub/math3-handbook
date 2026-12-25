---
title: La prima forma del teorema fondamentale
source: content/N1-calculus/11-fundamental-theorem-calculus/02-ftc-first.md
source_hash: "30b600c9"
translator: agent
reviewed_by: ""
---

La @fig:ftc-strip mostra perché $F' = f$. Quando $x$ si sposta in $x + h$, la funzione integrale guadagna la striscia
$$ F(x + h) - F(x) = \int_x^{x + h} f(t) \, dt . $$
Se $f$ è continua in $x$ e $h$ è piccolo, allora $f(t)$ è vicina a $f(x)$ sulla striscia. La striscia è allora vicina a un rettangolo di larghezza $h$ e altezza $f(x)$, e il rapporto incrementale $\big( F(x + h) - F(x) \big)/h$ è vicino a $f(x)$.

::: figure fig:ftc-strip {fig=n1-ftc-strip width=0.8}
La striscia sotto $f(t) = 0.6 + 0.8t - 0.15t^2$ da $x = 1.4$ a $x + h = 2.1$, con $h = 0.7$ abbastanza grande perché le parti si vedano. La striscia ha area $F(x + h) - F(x) = 1.07415$, e il rettangolo tratteggiato di altezza $f(x) = 1.426$ ha area $f(x) h = 0.9982$. La differenza è la regione sottile sopra il rettangolo, e diventa piccola rispetto a $h$ per $h \to 0$.
:::

::: theorem thm:ftc-first (Teorema fondamentale del calcolo, prima forma)
Sia $f$ integrabile su $[a, b]$ e sia $F(x) = \int_a^x f$ la sua funzione integrale. Se $f$ è continua in un punto $c \in [a, b]$, allora $F$ è derivabile in $c$ e
$$ F'(c) = f(c) . $$
In $c = a$ e $c = b$ la derivata è quella unilaterale della @def:differentiable-on.
:::

::: proof
Sia $h \ne 0$ con $c + h \in [a, b]$. Per l'additività nella forma dell'@eq:ri-additivity-any-order, $F(c + h) - F(c) = \int_c^{c + h} f$, anche per $h < 0$. La costante $f(c)$ ha integrale $\int_c^{c + h} f(c) \, dt = f(c) h$, quindi
$$ \frac{F(c + h) - F(c)}{h} - f(c) = \frac1h \int_c^{c + h} \big( f(t) - f(c) \big) \, dt . $$ {#eq:ftc-quotient}
Sia $\varepsilon > 0$. Poiché $f$ è continua in $c$, esiste un $\delta > 0$ tale che $|f(t) - f(c)| < \varepsilon$ per ogni $t \in [a, b]$ con $|t - c| < \delta$. Sia $0 < |h| < \delta$. Ciascun $t$ compreso tra $c$ e $c + h$ soddisfa $|t - c| \le |h| < \delta$, quindi su quell'intervallo vale $-\varepsilon < f(t) - f(c) < \varepsilon$. L'intervallo ha lunghezza $|h|$ e l'@eq:ri-integral-bounds dà
$$ \Big| \int_c^{c + h} \big( f(t) - f(c) \big) \, dt \Big| \le \varepsilon |h| . $$
Con l'@eq:ftc-quotient, il rapporto incrementale differisce da $f(c)$ al massimo di $\varepsilon$. Ciò vale per ogni $h$ con $0 < |h| < \delta$, quindi il limite del rapporto incrementale per $h \to 0$ è $f(c)$. In $c = a$ compare solo $h > 0$ e in $c = b$ solo $h < 0$, il che dà le derivate unilaterali.
:::

::: lean thm:ftc-first
:::

::: corollary cor:ftc-continuous (Integranda continua)
Se $f$ è continua su $[a, b]$, allora la sua funzione integrale $F$ è derivabile su $[a, b]$ e $F' = f$.
:::

Quindi l'integrazione rende una funzione più regolare di un grado. Una funzione integrabile dà una $F$ continua (@prop:integral-function-continuous), e una funzione continua dà una $F$ derivabile con derivata continua. Su un intervallo aperto, una funzione di classe $C^k$ ha funzioni integrali di classe $C^{k+1}$ (@def:class-ck).

## Punti di discontinuità

Il teorema non dice nulla in un punto in cui $f$ non è continua. La @fig:ftc-chain mostra che cosa può accadere in un salto.

::: figure fig:ftc-chain {fig=n1-ftc-chain width=1}
(a) La funzione $f(t) = 0.5 + 0.5t$ per $t < 2$ e $f(t) = 0.5$ per $t \ge 2$ su $[0, 4]$, con un salto in 2. (b) La sua funzione integrale $F$, con $F(x) = 0.5x + 0.25x^2$ per $x \le 2$ e $F(x) = 2 + 0.5(x - 2)$ per $x \ge 2$. (c) La derivata di $F$, che coincide con $f$ tranne che in 2. Lì la derivata a sinistra è $1.5$ e quella a destra è $0.5$, quindi $F'(2)$ non esiste.
:::

Al salto la striscia della @fig:ftc-strip ha un'altezza vicina a $1.5$ a sinistra di 2 e vicina a $0.5$ a destra, quindi i due rapporti incrementali unilaterali hanno limiti diversi. L'@exr:ftc-jumps lo dimostra in generale. Una modifica di $f$ in un punto, invece, non cambia alcun integrale (@exr:ri-change-one-point), quindi non cambia affatto $F$.

::: example ex:ftc-one-point (Una derivata che non è l'integranda)
Sia $f(0) = 1$ e $f(t) = 0$ per $t \ne 0$, su $[-1, 1]$. Allora $F(x) = \int_{-1}^x f = 0$ per ogni $x$, quindi $F'(0) = 0 \ne f(0)$. La funzione $F$ è derivabile in 0, ma la sua derivata lì non è $f(0)$. La prima forma richiede la continuità nel punto.
:::

## Estremi che dipendono da $x$

Con la regola della catena (@thm:chain-rule), la prima forma permette di derivare anche integrali i cui estremi sono funzioni di $x$.

::: example ex:ftc-variable-limit (Un estremo superiore $x^2$)
Sia $G(x) = \int_0^{x^2} \sqrt{1 + t^4} \, dt$ per $x \in \mathbb{R}$. L'integranda è continua su $\mathbb{R}$. Quindi $F(u) = \int_0^u \sqrt{1 + t^4} \, dt$ è definita per ogni $u$ reale, e il @cor:ftc-continuous su ogni intervallo $[-r, r]$ dà $F'(u) = \sqrt{1 + u^4}$. Poiché $G(x) = F(x^2)$, la regola della catena dà
$$ G'(x) = F'(x^2) \cdot 2x = 2x \sqrt{1 + x^8} . $$
Per un estremo inferiore che dipende da $x$, usa prima $\int_{u(x)}^{c} f = -\int_c^{u(x)} f$. Per esempio, $H(x) = \int_x^1 \sqrt{1 + t^4} \, dt = -F(x) + F(1)$ ha $H'(x) = -\sqrt{1 + x^4}$.
:::

In questo esempio non abbiamo mai calcolato $F$, e nessuna formula con le funzioni studiate a scuola la dà. La prima forma fornisce comunque la derivata di $F$.

::: pitfall pit:ftc-not-a-formula
La prima forma dimostra che per $f$ continua esiste una funzione con derivata $f$, cioè $F$. Non promette una formula per $F$ in termini di polinomi, radici, $\exp$, $\ln$, $\sin$ e $\cos$. Per $\sqrt{1 + t^4}$ o per $\exp(-t^2)$ una simile formula non esiste, ed è un teorema di Liouville degli anni Trenta dell'Ottocento. La funzione $F$ esiste comunque, e i suoi valori si possono calcolare con le somme.
:::

::: check chk:ftc-first
1. Calcola $F'(x)$ per $F(x) = \int_0^x (1 + t^2)^5 \, dt$, senza sviluppare la potenza.
2. Calcola $G'(x)$ per $G(x) = \int_x^3 \frac{dt}{1 + t^4}$.
3. Sia $f(t) = -1$ per $t < 0$ e $f(t) = 1$ per $t \ge 0$, su $[-1, 1]$. In quali punti la sua funzione integrale $F$ è derivabile, e quanto vale $F'$ in quei punti? Usa l'@ex:ftc-integral-functions.
:::
