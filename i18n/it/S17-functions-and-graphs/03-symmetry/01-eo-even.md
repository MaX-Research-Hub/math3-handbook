---
title: "Funzioni pari"
source: content/S17-functions-and-graphs/03-symmetry/01-eo-even.md
source_hash: "4989d259"
translator: agent
reviewed_by: ""
---

Piega un foglio di carta lungo l'asse $y$ del grafico di $y = x^2$. La metà sinistra della parabola cade esattamente sulla metà destra. Il punto $(-2, 4)$ coincide con il punto $(2, 4)$, e $(-3, 9)$ coincide con $(3, 9)$. Il motivo è la regola $(-x)^2 = x^2$: gli ingressi $x$ e $-x$ danno la stessa uscita. In questa sezione diamo un nome alle funzioni con questa proprietà e dimostriamo che cosa significa per il grafico.

## La definizione

Prima serve una condizione sul dominio. Se $f$ accetta 2 ma non $-2$, non possiamo confrontare $f(2)$ con $f(-2)$.

::: definition def:eo-symmetric-domain (Insieme simmetrico)
Un insieme $D$ di numeri reali è simmetrico quando $-x$ appartiene a $D$ per ogni $x$ in $D$.
:::

Gli insiemi $\mathbb{R}$, $[-3, 3]$, $(-1, 1)$ e «tutti gli $x \ne 0$» sono simmetrici. Gli insiemi $[0, \infty)$ e $[-1, 2]$ non lo sono.

::: definition def:eo-even (Funzione pari)
Sia $f$ una funzione con un dominio simmetrico $D$. Allora $f$ è pari quando $f(-x) = f(x)$ per ogni $x$ in $D$.
:::

Le funzioni di questo tipo sono le **funzioni pari**. Le funzioni $x^2$, $x^4$, $x^6$, una funzione costante, $\frac{1}{x^2 + 1}$ e $\frac{1}{x^2}$ sono pari. Per esempio, $\frac{1}{(-x)^2 + 1} = \frac{1}{x^2 + 1}$ per ogni $x$. Anche il valore assoluto $|x|$ di S10 è pari, perché $|-x| = |x|$. Il Capitolo 4 lo studia.

## Il grafico di una funzione pari

Lo specchio rispetto all'asse $y$ manda il punto $(p, q)$ in $(-p, q)$. Diciamo che un insieme di punti è simmetrico rispetto all'asse $y$ quando questo specchio porta l'insieme in sé stesso.

::: theorem thm:eo-even-graph (Grafico di una funzione pari)
Sia $f$ una funzione con un dominio simmetrico. Allora $f$ è pari esattamente quando il suo grafico è simmetrico rispetto all'asse $y$: per ogni punto $(p, q)$ del grafico, il punto $(-p, q)$ appartiene anche lui al grafico.
:::

::: proof
Sia $f$ pari e sia $(p, q)$ un punto del grafico. Allora $q = f(p)$. Il numero $-p$ sta nel dominio, e $f(-p) = f(p) = q$. Quindi $(-p, q)$ sta nel grafico.

Ora supponiamo che il grafico abbia questa proprietà e sia $x$ un punto del dominio. Il punto $(x, f(x))$ sta nel grafico, quindi anche $(-x, f(x))$ vi sta. Un punto del grafico sopra $-x$ ha altezza $f(-x)$, quindi $f(-x) = f(x)$. Quindi $f$ è pari.
:::

Nel linguaggio del Capitolo 2, $f$ è pari esattamente quando $f(-x) = f(x)$, cioè quando l'immagine simmetrica $y = f(-x)$ del grafico coincide con il grafico stesso (@thm:tr-mirror-y).

::: example ex:eo-quartic
Sia $f(x) = x^4 - 4x^2 + 3$. Allora $f(-x) = (-x)^4 - 4(-x)^2 + 3 = x^4 - 4x^2 + 3 = f(x)$, perché una potenza pari di $-x$ coincide con la stessa potenza di $x$. Quindi $f$ è pari. La @fig:eo-even mostra il grafico. Troviamo le radici con la sostituzione $u = x^2$: $u^2 - 4u + 3 = (u - 1)(u - 3)$, quindi $x^2 = 1$ oppure $x^2 = 3$. Le radici sono $\pm 1$ e $\pm\sqrt3$. Stanno a coppie, come prevede il teorema.
:::

::: figure fig:eo-even {fig=s17-eo-even width=0.8}
La funzione pari $y = x^4 - 4x^2 + 3$. Lo specchio rispetto all'asse $y$ manda il grafico in sé stesso. Le radici $\pm1$ e $\pm\sqrt3$ stanno a coppie, e così anche i due punti più bassi.
:::

## Metà del lavoro

Il teorema fa risparmiare lavoro. Per disegnare una funzione pari, traccia il grafico per $x \ge 0$ e riflettilo rispetto all'asse $y$. Per trovare i valori di una funzione pari, trovaili per $x \ge 0$. L'immagine di $f$ è l'immagine di $f$ sulla parte del dominio con $x \ge 0$, perché $f(-x)$ ripete il valore $f(x)$.

::: example ex:eo-bump
Sia $f(x) = \frac{1}{x^2 + 1}$. È pari, quindi studiamo $x \ge 0$. Lì, al crescere di $x$, cresce anche $x^2 + 1$, così la frazione decresce. Per $x = 0$ vale 1 e resta sempre positiva. Per $0 < y \le 1$, l'ingresso $x = \sqrt{\frac1y - 1}$ dà $f(x) = y$. Quindi l'immagine è $(0, 1]$. Il grafico è una gobba con la cima in $(0, 1)$, uguale dalle due parti.
:::

## Non pari

Per dimostrare che una funzione è pari dobbiamo provare che $f(-x) = f(x)$ per ogni $x$ del dominio. Per dimostrare che non è pari basta un solo $x$ con $f(-x) \ne f(x)$.

::: example ex:eo-not-even
(a) Sia $f(x) = x^2 + 2x$ su $\mathbb{R}$. Allora $f(1) = 3$ e $f(-1) = -1$. Quindi $f$ non è pari. Il suo grafico è una parabola con asse $x = -1$, non $x = 0$.

(b) Sia $g(x) = x^2$ sul dominio $[-1, 2]$. Il dominio non è simmetrico: $g$ accetta 2 ma non $-2$. Quindi $g$ non è pari, anche se la sua regola è quella di una funzione pari. La @fig:eo-not-even mostra entrambi i casi.
:::

::: figure fig:eo-not-even {fig=s17-eo-not-even width=1}
Due funzioni che non sono pari. (a) $y = x^2 + 2x$: i punti sopra $1$ e $-1$ hanno altezze diverse. (b) $y = x^2$ su $[-1, 2]$: il dominio non è simmetrico e la parte del grafico su $(1, 2]$ non ha immagine simmetrica.
:::

::: pitfall pit:eo-one-pair (Una coppia non è una dimostrazione)
La funzione $f(x) = x^2 + x^3 - x$ ha $f(1) = 1$ e $f(-1) = 1$. Questo non la rende pari: $f(2) = 10$ ma $f(-2) = -2$. Valori uguali su una coppia di ingressi non dimostrano nulla. Per dimostrare che una funzione è pari bisogna usare un $x$ qualsiasi.
:::

::: check chk:eo-even
1. Quali di queste sono pari sul loro dominio naturale: $3x^2 - 5$, $x^2 - x$, $\frac{2}{x^4 + 1}$, $\sqrt{x}$, $\sqrt{9 - x^2}$?
2. Una funzione pari $f$ ha $f(4) = -7$ e $f(-1) = 2$. Trova $f(-4)$ e $f(1)$.
3. Il grafico di una funzione pari passa per $(3, 5)$ e $(-2, 0)$. Indica altri due punti del grafico.
4. La funzione costante $f(x) = 6$ su $\mathbb{R}$ è pari? È pari sul dominio $[0, 1]$?
:::
