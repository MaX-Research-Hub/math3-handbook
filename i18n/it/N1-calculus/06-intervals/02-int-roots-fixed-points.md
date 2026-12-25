---
title: Radici e punti fissi
source: content/N1-calculus/06-intervals/02-int-roots-fixed-points.md
source_hash: "652e6153"
translator: agent
reviewed_by: ""
---

Il teorema dei valori intermedi riduce un problema di esistenza a trovare due valori di segno opposto. Questa sezione lo usa tre volte: per le radici dei polinomi, per i punti fissi delle applicazioni e per le corde orizzontali di un grafico.

Un polinomio di grado pari può non avere radici reali, come mostra $x^2 + 1$. Un polinomio di grado dispari ne ha una. Per $p(x) = x^3 - 10x^2 - 5$ i valori in $0$, $1$ e $5$ sono tutti negativi, ma per $x$ grande il termine $x^3$ è maggiore degli altri messi insieme, quindi lì $p(x) > 0$. Per $x$ negativo e grande in valore assoluto, $x^3$ è negativo e di nuovo prevale sul resto, quindi $p(x) < 0$.

::: proposition prop:odd-degree-root (I polinomi di grado dispari hanno una radice reale)
Sia $p(x) = c_n x^n + c_{n-1} x^{n-1} + \dots + c_0$ con $n$ dispari e $c_n \ne 0$. Allora $p(c) = 0$ per qualche numero reale $c$.
:::

::: proof
Dividiamo per $c_n$, così che $c_n = 1$. Sia $S = |c_0| + |c_1| + \dots + |c_{n-1}|$ e $M = \max(1, 2S)$. Per $|x| \ge M$,
$$ \left| \frac{c_{n-1}}{x} + \frac{c_{n-2}}{x^2} + \dots + \frac{c_0}{x^n} \right| \le \frac{|c_{n-1}| + \dots + |c_0|}{|x|} = \frac{S}{|x|} \le \frac12 , $$
poiché $|x|^j \ge |x|$ per $j \ge 1$. Allora $p(x) = x^n (1 + r(x))$, dove $r(x)$ è la somma a sinistra, e $1 + r(x) \ge \tfrac12 > 0$. Quindi $p(M)$ ha il segno di $M^n > 0$, e $p(-M)$ ha il segno di $(-M)^n < 0$, perché $n$ è dispari. Il polinomio $p$ è continuo per la @prop:polynomials-continuous, e il @thm:intermediate-value su $[-M, M]$ dà una radice.
:::

::: lean prop:odd-degree-root
:::

Per $x^3 - 10x^2 - 5$ la dimostrazione dà $S = 15$ e $M = 30$. Allora $p(30) = 17995 > 0$ e $p(-30) = -36005 < 0$. La stima è larga: la radice sta tra 10 e 11, poiché $p(10) = -5$ e $p(11) = 116$.

Il secondo uso riguarda i punti fissi. Un'applicazione che manda un intervallo in sé sposta quasi tutti i punti. La domanda è se qualche punto resta dov'è.

::: definition def:int-fixed-point (Punto fisso)
Sia $f : D \to \mathbb{R}$. Un punto $p \in D$ con $f(p) = p$ è un **punto fisso** di $f$.
:::

Sul grafico, un punto fisso è un punto dove il grafico incontra la diagonale $y = x$. La @fig:int-fixed-point mostra due applicazioni di $[0, 1]$ in $[0, 1]$. Un grafico nel quadrato unitario comincia sul lato sinistro, sulla diagonale o sopra di essa, e finisce sul lato destro, sulla diagonale o sotto di essa. Se è tracciato senza staccare la penna, deve incontrare la diagonale.

::: figure fig:int-fixed-point {fig=n1-fixed-point-diagonal width=0.9}
Applicazioni continue di $[0, 1]$ in $[0, 1]$ e la diagonale $y = x$. (a) $f(x) = 0.9 - 0.8x + 0.3x^2$ comincia sopra la diagonale e finisce sotto di essa, e ha un punto fisso $p \approx 0.5505$. (b) $f(x) = x - 3(x - 0.2)(x - 0.5)(x - 0.85)$ ha i tre punti fissi $0.2$, $0.5$ e $0.85$.
:::

::: proposition prop:fixed-point-interval (Punti fissi in un intervallo)
Sia $f : [a, b] \to [a, b]$ continua. Allora $f$ ha un punto fisso.
:::

::: proof
Sia $g(x) = f(x) - x$, che è continua su $[a, b]$. Poiché $f(a) \ge a$ e $f(b) \le b$, si ha $g(a) \ge 0 \ge g(b)$. Per il @thm:intermediate-value esiste un $p \in [a, b]$ con $g(p) = 0$, cioè $f(p) = p$.
:::

::: example ex:int-fixed-points (Punti fissi)
1. Sia $f(x) = (x^2 + 1)/3$ su $[0, 1]$. Per $0 \le x \le 1$ si ottiene $\tfrac13 \le f(x) \le \tfrac23$, quindi $f$ manda $[0, 1]$ in sé, e ha un punto fisso. L'equazione $x^2 + 1 = 3x$ dà $p = (3 - \sqrt5)/2 \approx 0.382$; l'altra soluzione $(3 + \sqrt5)/2$ non sta in $[0, 1]$.
2. L'applicazione $f(x) = x^2$ su $[0, 1]$ ha i due punti fissi $0$ e $1$. La proposizione promette almeno uno, non esattamente uno.
3. Controesempi. L'applicazione $x \mapsto x + 1$ su $\mathbb{R}$ non ha punti fissi; $\mathbb{R}$ non è un intervallo chiuso e limitato. L'applicazione $x \mapsto x/2$ su $(0, 1]$ non ha punti fissi; l'intervallo non è chiuso. L'applicazione di $[0, 1]$ con $f(x) = 1$ per $x < \tfrac12$ e $f(x) = 0$ per $x \ge \tfrac12$ non ha punti fissi; non è continua.
:::

Il terzo uso riguarda le corde. Un sentiero tra le colline comincia e finisce alla stessa quota. Esiste una corda orizzontale del profilo lunga la metà del percorso, misurato in orizzontale? La @fig:int-chord mostra tali corde per un profilo.

::: figure fig:int-chord {fig=n1-universal-chord width=0.8}
Il grafico di $f(x) = 4x(1 - x)(0.4 + x)$ su $[0, 1]$, con $f(0) = f(1) = 0$. Esiste una corda orizzontale di lunghezza $\tfrac12$, i cui estremi stanno sul grafico alla stessa quota, e una di lunghezza $\tfrac13$.
:::

::: proposition prop:int-half-chord (Una corda orizzontale lunga la metà)
Sia $f$ continua su $[0, 1]$ con $f(0) = f(1)$. Allora esiste un $x \in [0, \tfrac12]$ con $f(x + \tfrac12) = f(x)$.
:::

::: proof
Sia $g(x) = f(x + \tfrac12) - f(x)$ per $x \in [0, \tfrac12]$. È continua, e
$$ g(0) + g(\tfrac12) = \big(f(\tfrac12) - f(0)\big) + \big(f(1) - f(\tfrac12)\big) = f(1) - f(0) = 0 . $$
Quindi $g(0)$ e $g(\tfrac12)$ sono entrambi $0$ oppure hanno segno opposto. In entrambi i casi il @thm:intermediate-value dà un $x \in [0, \tfrac12]$ con $g(x) = 0$.
:::

La stessa idea con $g(x) = f(x + \tfrac1n) - f(x)$ dà una corda di lunghezza $1/n$ per ogni $n \ge 1$. Per lunghezze che non sono della forma $1/n$ l'enunciato può essere falso; l'@exr:int-universal-chord tratta entrambi i casi.

::: pitfall pit:int-into-itself
La @prop:fixed-point-interval richiede un'applicazione di $[a, b]$ nello stesso intervallo $[a, b]$. L'applicazione $f(x) = x + 1$ è continua su $[0, 1]$, con valori nell'intervallo chiuso $[1, 2]$, e non ha punti fissi. La dimostrazione si inceppa subito: $f(b) \le b$ è falso.
:::

::: check chk:int-roots-fixed-points
1. Determina l'$M$ della dimostrazione della @prop:odd-degree-root per $p(x) = x^3 + 4x - 2$, e verifica i segni di $p(M)$ e $p(-M)$.
2. Dimostra che $f(x) = 1 - x^3$ ha un punto fisso in $[0, 1]$, e localizzalo in un intervallo di lunghezza $\tfrac14$.
3. Perché la @prop:fixed-point-interval non si applica a $f(x) = 2x$ su $[0, 1]$, benché $f$ abbia il punto fisso 0?
:::
