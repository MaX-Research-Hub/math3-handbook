---
title: Le regole di derivazione
source: content/N1-calculus/07-derivative/04-der-rules.md
source_hash: "bb23ab9a"
translator: agent
reviewed_by: ""
---

La definizione dà le derivate di poche funzioni. Le regole di questa sezione danno le derivate di tutte le funzioni costruite da queste mediante somme, prodotti, quozienti e composizioni, senza un nuovo limite per ogni funzione.

::: theorem thm:derivative-rules (Regole di somma, prodotto e quoziente)
Siano $f$ e $g$ derivabili in $a$, e sia $c$ un numero. Allora $f + g$, $cf$ e $fg$ sono derivabili in $a$, con
$$ (f + g)'(a) = f'(a) + g'(a) , \qquad (cf)'(a) = c f'(a) , \qquad (fg)'(a) = f'(a) g(a) + f(a) g'(a) . $$
Inoltre, se $g(a) \ne 0$, allora $f/g$ è definita vicino ad $a$ ed è derivabile in $a$, con
$$ \Big( \frac fg \Big)'(a) = \frac{f'(a) g(a) - f(a) g'(a)}{g(a)^2} . $$
:::

::: proof
Il rapporto incrementale di $f + g$ è la somma di quelli di $f$ e $g$, e quello di $cf$ è $c$ volte quello di $f$. Quindi le prime due regole seguono dalla @prop:cont-limit-algebra. Per il prodotto aggiungiamo e sottraiamo $f(a) g(a + h)$ al numeratore:
$$ \frac{f(a + h) g(a + h) - f(a) g(a)}{h} = \frac{f(a + h) - f(a)}{h} \, g(a + h) + f(a) \, \frac{g(a + h) - g(a)}{h} . $$
Per $h \to 0$, i due rapporti tendono a $f'(a)$ e $g'(a)$, e $g(a + h) \to g(a)$ perché $g$ è continua in $a$ per il @thm:differentiable-continuous. Le regole sui limiti danno $f'(a) g(a) + f(a) g'(a)$.

Per il quoziente, $g$ è continua in $a$ con $g(a) \ne 0$, quindi per la @prop:cont-sign esiste un $\delta > 0$ tale che $g(x) \ne 0$ per $|x - a| < \delta$. Su questo intervallo $1/g$ è definita, e per $0 < |h| < \delta$
$$ \frac1h \Big( \frac{1}{g(a + h)} - \frac{1}{g(a)} \Big) = - \frac{g(a + h) - g(a)}{h} \cdot \frac{1}{g(a + h) \, g(a)} . $$
Questo tende a $-g'(a)/g(a)^2$. Quindi $(1/g)'(a) = -g'(a)/g(a)^2$. La regola del prodotto per $f \cdot (1/g)$ dà allora
$$ \Big( \frac fg \Big)'(a) = \frac{f'(a)}{g(a)} - \frac{f(a) g'(a)}{g(a)^2} = \frac{f'(a) g(a) - f(a) g'(a)}{g(a)^2} . $$
:::

::: lean thm:derivative-rules
:::

La regola del prodotto si vede in una figura. Siano $f$ e $g$ positive, e pensa a $f(x) g(x)$ come all'area di un rettangolo con lati $f(x)$ e $g(x)$. Quando $x$ cresce di $h$, i lati crescono di $\Delta f = f(a + h) - f(a)$ e $\Delta g = g(a + h) - g(a)$, e la @fig:der-product-rule-area mostra la nuova area. L'aumento dell'area è $\Delta f \, g(a) + f(a) \, \Delta g + \Delta f \, \Delta g$. Diviso per $h$, i primi due termini danno la regola del prodotto, e il termine dell'angolo, $\Delta f \, \Delta g / h$, tende a 0.

::: figure fig:der-product-rule-area {fig=n1-product-rule-area width=0.7}
Il prodotto $f(a) g(a)$ come area di un rettangolo. Quando $x$ cresce da $a$ ad $a + h$, l'area cresce delle due strisce $\Delta f \, g(a)$ e $f(a) \, \Delta g$ e del rettangolino nell'angolo, $\Delta f \, \Delta g$. Ciascuna striscia è dell'ordine di $h$, il rettangolino è dell'ordine di $h^2$.
:::

::: proposition prop:power-rule (Regola delle potenze)
Per ogni intero $n \ge 1$ la funzione $x^n$ è derivabile su $\mathbb{R}$, con $(x^n)' = n x^{n - 1}$.
:::

::: proof
Per induzione su $n$. Per $n = 1$, $(x)' = 1 = 1 \cdot x^0$ per l'@ex:der-from-definition. Supponiamo $(x^n)' = n x^{n - 1}$. Poiché $x^{n + 1} = x \cdot x^n$, la regola del prodotto dà
$$ (x^{n + 1})' = 1 \cdot x^n + x \cdot n x^{n - 1} = (n + 1) x^n . $$
:::

Con la regola della somma, ogni polinomio è derivabile su $\mathbb{R}$, e la sua derivata è di nuovo un polinomio: per $p(x) = \sum_{k=0}^{n} c_k x^k$ si ottiene $p'(x) = \sum_{k=1}^{n} k c_k x^{k - 1}$. Con la regola del quoziente, ogni funzione razionale $p/q$ è derivabile in ogni punto dove $q \ne 0$. L'@exr:der-integer-powers estende la regola delle potenze a tutti gli interi $n$.

::: example ex:der-rules (Usare le regole)
1. $p(x) = 3x^4 - 5x^2 + 7$ ha $p'(x) = 12x^3 - 10x$.
2. Per $x \ne 1$,
$$ \Big( \frac{x^2 + 1}{x - 1} \Big)' = \frac{2x(x - 1) - (x^2 + 1) \cdot 1}{(x - 1)^2} = \frac{x^2 - 2x - 1}{(x - 1)^2} . $$
3. Per $x > 0$ la regola del prodotto dà $(x \sqrt x)' = \sqrt x + x \cdot \frac{1}{2\sqrt x} = \frac32 \sqrt x$. Quindi la regola delle potenze vale anche per $x^{3/2}$; la @sec:der-inverse lo dimostra per ogni potenza razionale.
:::

La regola più utile è quella per le composizioni. Per $h(x) = (1 + x^2)^{10}$ si potrebbe sviluppare la potenza in un polinomio di grado 20, ma la **regola della catena** dà subito la derivata. L'idea è nella @fig:der-chain-rule-gears: vicino ad $a$ la funzione $g$ dilata le lunghezze piccole di un fattore circa $g'(a)$, e vicino a $g(a)$ la funzione $f$ le dilata di un fattore circa $f'(g(a))$. Quindi $f \circ g$ le dilata di un fattore vicino al prodotto dei due.

::: figure fig:der-chain-rule-gears {fig=n1-chain-rule-gears width=0.9}
La regola della catena per $g(x) = x^2$ in $a = 1$ e $f(u) = u^{3/2}$ in $b = g(1) = 1$, con $g'(1) = 2$ e $f'(1) = \tfrac32$. L'intervallo $[1, 1.1]$ di lunghezza $0.1$ va con $g$ in $[1, 1.21]$, di lunghezza circa $2 \cdot 0.1$, e poi con $f$ in $[1, 1.331]$, di lunghezza circa $\tfrac32 \cdot 2 \cdot 0.1 = 0.3$. La composizione è $x^3$, con derivata 3 in 1.
:::

::: theorem thm:chain-rule (Regola della catena)
Sia $g$ definita su un intervallo aperto che contiene $a$ e derivabile in $a$. Sia $f$ definita su un intervallo aperto $J$ che contiene $b = g(a)$ e derivabile in $b$. Allora $f \circ g$ è definita su un intervallo aperto che contiene $a$, è derivabile in $a$, e
$$ (f \circ g)'(a) = f'(g(a)) \, g'(a) . $$
:::

::: proof
La funzione $g$ è continua in $a$ per il @thm:differentiable-continuous, e $J$ contiene un intervallo $(b - r, b + r)$ con $r > 0$. Quindi esiste un $\delta > 0$ tale che $|g(x) - b| < r$ per $|x - a| < \delta$, e $f \circ g$ è definita su $(a - \delta, a + \delta)$.

Per la @prop:linear-approximation esiste una funzione $\varepsilon$ tale che
$$ f(b + k) = f(b) + f'(b) k + k \, \varepsilon(k) , $$
dove $\varepsilon$ è continua in 0 con $\varepsilon(0) = 0$. Per $|h| < \delta$ poniamo $k(h) = g(a + h) - g(a)$. Allora $g(a + h) = b + k(h)$, e
$$ f(g(a + h)) - f(g(a)) = f'(b) \, k(h) + k(h) \, \varepsilon(k(h)) = \big( f'(b) + \varepsilon(k(h)) \big) \, k(h) . $$
Per $h \ne 0$ dividiamo per $h$:
$$ \frac{f(g(a + h)) - f(g(a))}{h} = \big( f'(b) + \varepsilon(k(h)) \big) \, \frac{g(a + h) - g(a)}{h} . $$
Per $h \to 0$ l'ultimo rapporto tende a $g'(a)$. La funzione $h \mapsto k(h)$ è continua in 0 con $k(0) = 0$, e $\varepsilon$ è continua in 0, quindi per il @thm:composition-continuous si ha $\varepsilon(k(h)) \to \varepsilon(0) = 0$. Le regole sui limiti danno il limite $f'(b) \, g'(a)$.
:::

Nella notazione di Leibniz, con $y = f(u)$ e $u = g(x)$, la regola della catena si scrive
$$ \frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx} , $$
che sembra una semplificazione di $du$. La scrittura aiuta la memoria, ma la dimostrazione richiede di più, come mostra il riquadro qui sotto.

::: pitfall pit:der-chain-false-proof
Una dimostrazione breve della regola della catena moltiplica e divide per $g(a + h) - g(a)$:
$$ \frac{f(g(a + h)) - f(g(a))}{h} = \frac{f(g(a + h)) - f(g(a))}{g(a + h) - g(a)} \cdot \frac{g(a + h) - g(a)}{h} . $$
Questo non funziona quando $g(a + h) = g(a)$ per passi $h$ vicini a 0 quanto si vuole. Accade se $g$ è costante, e anche per $g(x) = x^2 \sin(1/x)$ in 0, che è 0 in ogni $x = 1/(n\pi)$. La dimostrazione qui sopra non divide mai per $k(h)$, quindi vale in tutti i casi.
:::

::: example ex:der-chain (Usare la regola della catena)
1. $\big((1 + x^2)^{10}\big)' = 10 (1 + x^2)^9 \cdot 2x = 20x(1 + x^2)^9$, con $f(u) = u^{10}$ e $g(x) = 1 + x^2$.
2. $\big(\sqrt{1 + x^2}\big)' = \dfrac{1}{2\sqrt{1 + x^2}} \cdot 2x = \dfrac{x}{\sqrt{1 + x^2}}$, con $f(u) = \sqrt u$, che è derivabile per $u > 0$.
3. $\Big(\dfrac{1}{(1 + x^2)^3}\Big)' = -\dfrac{1}{(1 + x^2)^6} \cdot 3(1 + x^2)^2 \cdot 2x = -\dfrac{6x}{(1 + x^2)^4}$, con $f(u) = 1/u$ e $g(x) = (1 + x^2)^3$, e di nuovo la regola della catena per $g$.
4. Il Capitolo 16 dimostra che $\sin' = \cos$. Allora $\big(\sin(x^2)\big)' = 2x \cos(x^2)$.
:::

::: check chk:der-rules
1. Deriva $\dfrac{x^3 - 2x}{x^2 + 1}$.
2. Deriva $(2x + 1)^5$ con la regola della catena, e controlla il coefficiente di $x^4$ nella derivata con lo sviluppo di $(2x + 1)^5$.
3. Deriva $\sqrt{x^2 - 2x + 5}$, e spiega perché è derivabile su tutto $\mathbb{R}$.
:::
