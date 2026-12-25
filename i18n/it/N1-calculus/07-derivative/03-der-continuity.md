---
title: Le funzioni derivabili sono continue
source: content/N1-calculus/07-derivative/03-der-continuity.md
source_hash: "dbb4e78d"
translator: agent
reviewed_by: ""
---

Un salto nel grafico di $f$ in $a$ rende grande il rapporto incrementale. Per la funzione gradino $H$ del Capitolo 5, con $H(x) = 0$ per $x < 0$ e $H(x) = 1$ per $x \ge 0$, il rapporto in 0 è $\big(H(h) - H(0)\big)/h = -1/h$ per $h < 0$. Il rapporto non è limitato vicino a 0, quindi $H$ non ha derivata in 0. Il teorema che segue dice che è sempre così.

::: theorem thm:differentiable-continuous (Le funzioni derivabili sono continue)
Se $f$ è derivabile in $a$, allora $f$ è continua in $a$.
:::

::: proof
Per $h \ne 0$ abbastanza vicino a 0,
$$ f(a + h) - f(a) = \frac{f(a + h) - f(a)}{h} \cdot h . $$
Per $h \to 0$ il primo fattore tende a $f'(a)$ e il secondo tende a 0. Per la @prop:cont-limit-algebra il prodotto tende a $f'(a) \cdot 0 = 0$. Quindi $\lim_{h \to 0} f(a + h) = f(a)$, che è la continuità di $f$ in $a$.
:::

::: lean thm:differentiable-continuous
:::

Il viceversa è falso. Ecco tre modi in cui una funzione continua può non avere derivata; la @fig:der-corner ne mostra due.

::: figure fig:der-corner {fig=n1-corner width=1}
Due funzioni continue senza derivata in 0. (a) $|x|$: le secanti a destra hanno tutte pendenza 1, quelle a sinistra pendenza $-1$, e nessuna retta è la tangente. (b) $\sqrt[3]{x}$: le secanti per l'origine diventano sempre più ripide, e il grafico ha una tangente verticale, che non è una retta $y = mx + c$.
:::

**Un punto angoloso.** Per $f(x) = |x|$ in 0 il rapporto è $|h|/h$, che vale $1$ per $h > 0$ e $-1$ per $h < 0$. I limiti laterali esistono ma sono diversi, quindi il limite non esiste (@prop:cont-two-sides). La derivata destra $f'_+(0) = 1$ e la derivata sinistra $f'_-(0) = -1$ sono le pendenze delle due metà del grafico. In generale, $f$ è derivabile in un punto interno $a$ se e solo se esistono entrambe le derivate laterali e sono uguali, sempre per la @prop:cont-two-sides.

**Una tangente verticale.** Per $f(x) = \sqrt[3]{x}$ in 0 il rapporto è $\sqrt[3]{h}/h = 1/\sqrt[3]{h^2}$, che tende a $\infty$ per $h \to 0$. Le secanti tendono all'asse verticale. Diciamo che il grafico ha una tangente verticale in 0, ma lì $f$ non è derivabile: la derivata è un numero reale, e $\infty$ non lo è. Lo stesso vale per $\sqrt x$ in 0 da destra.

**Un'oscillazione.** Per $g(x) = x \sin(1/x)$ con $g(0) = 0$ (il Capitolo 16 definisce $\sin$; qui usiamo solo $|\sin t| \le 1$ e i valori dell'@ex:cont-sequential-no-limit), il rapporto in 0 è
$$ \frac{g(h) - g(0)}{h} = \sin\frac 1h , $$
che non ha limite per $h \to 0$ (@ex:cont-sequential-no-limit). Quindi in 0 $g$ è continua (@ex:cont-x-sin) ma non derivabile. Un altro fattore $x$ cambia la situazione. Per $k(x) = x^2 \sin(1/x)$ con $k(0) = 0$, il rapporto in 0 è $h \sin(1/h)$, e $|h \sin(1/h)| \le |h|$. Per la @prop:cont-squeeze il rapporto tende a 0, quindi $k'(0) = 0$. L'@exr:der-x2-sin mostra che $k'$ esiste in ogni punto ma non è continua in 0.

In questi esempi la derivata manca in un solo punto. Nel 1872 Weierstrass diede una funzione continua su $\mathbb{R}$ che non ha derivata in nessun punto [@oconnor1998w]. Il suo grafico è spigoloso a tutte le scale. Il Capitolo 14 costruisce una funzione di questo tipo come somma di una serie di funzioni continue.

::: pitfall pit:der-formula-at-point
Una formula per $f'(x)$ nei punti $x \ne a$ non dice nulla su $f'(a)$. Sia $f(x) = x^2$ per $x \ne 0$ e $f(0) = 1$. Per $x \ne 0$ la funzione coincide con $t^2$ per $t$ vicino a $x$, quindi $f'(x) = 2x$, e $2x \to 0$ per $x \to 0$. Ma $f$ non è continua in 0, quindi per il @thm:differentiable-continuous lì non ha derivata. In un punto speciale torna al rapporto della @def:derivative.
:::

::: check chk:der-continuity
1. Trova le derivate laterali di $f(x) = |x^2 - 4|$ in 2. $f$ è derivabile in 2?
2. Sia $f(x) = x^2$ per $x \le 1$ e $f(x) = 2x - 1$ per $x > 1$. $f$ è derivabile in 1?
3. $x|x|$ è derivabile in 0? Usa il rapporto incrementale.
:::
