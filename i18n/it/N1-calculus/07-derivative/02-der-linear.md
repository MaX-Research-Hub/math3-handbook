---
title: La migliore approssimazione lineare
source: content/N1-calculus/07-derivative/02-der-linear.md
source_hash: "86d5b1c3"
translator: agent
reviewed_by: ""
---

Vicino ad $a$ il grafico di una funzione derivabile è vicino alla sua retta tangente. Per dire quanto, si scrive il valore di $f$ in $a + h$ come valore della retta tangente più un errore:
$$ f(a + h) = f(a) + f'(a) h + E(h) . $$
Per $f(x) = x^2$ l'errore è $E(h) = (a + h)^2 - a^2 - 2ah = h^2$. L'errore non è solo piccolo quando $h$ è piccolo: è piccolo rispetto a $h$, perché $E(h)/h = h$ tende a 0. Questa è la proprietà che caratterizza la derivata.

::: proposition prop:linear-approximation (Approssimazione lineare)
Sia $f$ definita su un intervallo aperto che contiene $a$, e sia $L$ un numero. Allora $f$ è derivabile in $a$ con $f'(a) = L$ se e solo se esiste una funzione $\varepsilon$, definita per gli $h$ tali che $a + h$ appartiene all'intervallo, tale che
$$ f(a + h) = f(a) + L h + h \, \varepsilon(h) , \qquad \varepsilon(0) = 0 , \qquad \lim_{h \to 0} \varepsilon(h) = 0 . $$ {#eq:der-linear-approximation}
:::

::: proof
Sia $f'(a) = L$. Per $h \ne 0$ poniamo $\varepsilon(h) = \big(f(a + h) - f(a)\big)/h - L$, e poniamo $\varepsilon(0) = 0$. Allora l'@eq:der-linear-approximation vale per $h \ne 0$ per la definizione di $\varepsilon$, e per $h = 0$ entrambi i membri valgono $f(a)$. Per la @def:derivative, $\varepsilon(h) \to L - L = 0$. Viceversa, sia $\varepsilon$ come nell'@eq:der-linear-approximation. Per $h \ne 0$ dividiamo per $h$ e otteniamo
$$ \frac{f(a + h) - f(a)}{h} = L + \varepsilon(h) , $$
che tende a $L$. Quindi $f'(a) = L$.
:::

::: lean prop:linear-approximation
:::

Le condizioni $\varepsilon(0) = 0$ e $\varepsilon(h) \to 0$ dicono insieme che $\varepsilon$ è continua in 0 con valore 0. La dimostrazione della regola della catena nella @sec:der-rules usa $\varepsilon$ in questa forma. Il termine di errore $h\,\varepsilon(h)$ è piccolo rispetto a $h$; il Capitolo 9 lo scrive come $o(h)$, «o piccolo di $h$».

La proposizione spiega perché la retta tangente è l'**approssimazione lineare** di $f$ in $a$, e perché è la migliore. Una retta per $(a, f(a))$ con pendenza $M$ ha errore $f(a + h) - f(a) - Mh = (L - M)h + h\,\varepsilon(h)$. Diviso per $h$, l'errore tende a $L - M$. Quindi la retta tangente è l'unica retta per $(a, f(a))$ il cui errore è piccolo rispetto a $h$. Ogni altra retta ha un errore dell'ordine di $|L - M|\,|h|$ per $h$ piccolo. La @fig:der-linear-approximation mostra l'errore per la radice quadrata.

::: figure fig:der-linear-approximation {fig=n1-linear-approximation width=0.8}
Il grafico di $\sqrt x$ e la sua retta tangente in $a = 4$, con pendenza $\tfrac14$. Da $4$ a $4 + h$ la retta tangente sale di $h/4$, e il grafico sta più in basso, di un tratto lungo quanto l'errore $|E(h)|$, colorato. Per $h$ piccolo l'errore è circa $h^2/64$, quindi diminuisce molto più rapidamente di $h$.
:::

::: example ex:der-estimates (Stime dalla retta tangente)
1. Per $\sqrt x$ in $a = 4$, la derivata è $1/(2\sqrt 4) = \tfrac14$ per l'@ex:der-from-definition. Quindi $\sqrt{4 + h} \approx 2 + h/4$. Per $h = 0.1$ si ottiene $\sqrt{4.1} \approx 2.025$, mentre $\sqrt{4.1} = 2.0248457\dots$; l'errore è circa $0.00015$. Per stimarlo, osserva che $(2 + h/4)^2 = 4 + h + h^2/16$, quindi per $h > 0$
$$ 0 < 2 + \frac h4 - \sqrt{4 + h} = \frac{h^2/16}{2 + h/4 + \sqrt{4 + h}} < \frac{h^2}{64} . $$
2. Per $(1 + h)^n$ in $h = 0$, la derivata di $x^n$ in 1 è $n$, per la @prop:power-rule. Quindi $(1 + h)^n \approx 1 + nh$. Per $1.001^{10}$ si ottiene $1.01$, mentre $1.001^{10} = 1.0100451\dots$.
3. Per $1/x$ in $a = 1$, la derivata è $-1$, quindi $1/(1 + h) \approx 1 - h$. L'errore è $1/(1 + h) - (1 - h) = h^2/(1 + h)$, piccolo rispetto a $h$.
:::

L'approssimazione è buona vicino ad $a$ e può essere scarsa lontano da essa. La tangente a $\sqrt x$ in 4 dà $\sqrt 9 \approx 2 + 5/4 = 3.25$, con un errore di $0.25$. Il Capitolo 9 aggiunge termini in $h^2$, $h^3$ e potenze superiori e dimostra stime dell'errore a una data distanza da $a$.

La forma dell'@eq:der-linear-approximation è quella che i volumi successivi estendono. Per una funzione di due variabili una singola pendenza non basta; la derivata in un punto diventa un'applicazione lineare, e $Lh$ diventa il suo valore in un vettore $h$. In quel caso il rapporto della @def:derivative non ha significato, perché non si può dividere per un vettore, ma la condizione «l'errore è piccolo rispetto a $h$» ha ancora senso.

Un'altra forma della derivata evita il termine di errore. Se $f$ è derivabile in $a$, poniamo $\varphi(x) = \big(f(x) - f(a)\big)/(x - a)$ per $x \ne a$ e $\varphi(a) = f'(a)$. Allora
$$ f(x) - f(a) = \varphi(x)(x - a) \quad \text{per ogni } x , $$
e $\varphi$ è continua in $a$. Viceversa, se una tale $\varphi$ è continua in $a$, allora $f$ è derivabile in $a$ con $f'(a) = \varphi(a)$. Questa è la forma di Carathéodory; nell'@exr:der-caratheodory serve a dimostrare la regola della catena.

::: check chk:der-linear
1. Stima $1/1.02$ con la retta tangente a $1/x$ in 1, e stima l'errore.
2. Per $f(x) = x^2$ in $a = 1$, trova $\varepsilon(h)$ nell'@eq:der-linear-approximation.
3. Dimostra che per $f(x) = |x|$ in 0 non esistono un numero $L$ e una funzione $\varepsilon$ come nell'@eq:der-linear-approximation.
:::
