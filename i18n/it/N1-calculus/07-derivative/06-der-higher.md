---
title: Derivate superiori
source: content/N1-calculus/07-derivative/06-der-higher.md
source_hash: "689f433d"
translator: agent
reviewed_by: ""
---

La derivata $f'$ di una funzione derivabile è una nuova funzione, e può avere a sua volta una derivata. Per la pietra che cade, $s(t) = 5t^2$ dà la velocità $s'(t) = 10t$, e la derivata della velocità è l'accelerazione $10$, in metri al secondo per secondo.

::: definition def:higher-derivative (Derivate superiori)
Sia $f$ derivabile su un intervallo aperto $I$. Se $f'$ è derivabile in un punto $a \in I$, la sua derivata in quel punto è la **derivata seconda** $f''(a) = (f')'(a)$. Allo stesso modo, la derivata di ordine $n$ è $f^{(n)} = \big(f^{(n - 1)}\big)'$, con $f^{(0)} = f$, $f^{(1)} = f'$ e $f^{(2)} = f''$. Diciamo che $f$ è $n$ volte derivabile su $I$ quando $f^{(n)}$ esiste in ogni punto di $I$. Queste sono le **derivate superiori** di $f$.
:::

::: lean def:higher-derivative
:::

Leibniz scriveva $\frac{d^2 f}{dx^2}$ per $f''$ e $\frac{d^n f}{dx^n}$ per $f^{(n)}$. Le parentesi in $f^{(n)}$ distinguono l'ordine di una derivata da una potenza: $f^{(2)}(x) = f''(x)$, mentre $f^2(x)$ spesso indica $f(x)^2$.

::: example ex:der-higher (Derivate superiori)
1. Per $p(x) = x^3 - 2x$: $p' = 3x^2 - 2$, $p'' = 6x$, $p''' = 6$, e $p^{(n)} = 0$ per $n \ge 4$. In generale, un polinomio di grado $m$ ha $p^{(m)}$ costante, uguale a $m!$ volte il coefficiente direttore, e $p^{(n)} = 0$ per $n > m$.
2. Per $f(x) = 1/x$ su $(0, \infty)$: $f' = -x^{-2}$, $f'' = 2x^{-3}$, $f''' = -6x^{-4}$, e per induzione
$$ f^{(n)}(x) = \frac{(-1)^n \, n!}{x^{n + 1}} . $$
Il passo induttivo è $\big((-1)^n n! \, x^{-n - 1}\big)' = (-1)^n n! \, (-n - 1) x^{-n - 2} = (-1)^{n + 1} (n + 1)! \, x^{-n - 2}$. Qui si usa $(x^{-m})' = -m x^{-m - 1}$ per $m \ge 1$, che si ottiene dalla regola del quoziente: $(1/x^m)' = -m x^{m - 1}/x^{2m}$.
3. Per $f(x) = x^k$ con $k \ge 1$ intero e $n \le k$: $f^{(n)}(x) = k(k - 1)\cdots(k - n + 1) \, x^{k - n}$. In $x = 0$ essa vale 0 per $n < k$, e $f^{(k)}(0) = k!$.
:::

Una funzione può essere derivabile su un intervallo senza che la sua derivata sia continua. L'@exr:der-x2-sin lo mostra per $x^2 \sin(1/x)$. Quindi l'esistenza di $f'$ e la sua continuità sono due condizioni diverse, e la definizione seguente tiene conto di entrambe.

::: definition def:class-ck (Le classi $C^k$)
Sia $I$ un intervallo aperto e $k \ge 0$ un intero. Una funzione $f$ su $I$ è di classe $C^k$ su $I$ quando $f$ è derivabile $k$ volte su $I$ e $f^{(k)}$ è continua su $I$. La classe $C^0$ è costituita dalle funzioni continue. Una funzione di classe $C^1$ è **derivabile con continuità**. Una funzione di classe $C^k$ per ogni $k$ è di classe $C^\infty$, o **liscia**.
:::

Se $f$ è di classe $C^{k+1}$, allora $f^{(k)}$ è derivabile e quindi continua per il @thm:differentiable-continuous, dunque $f$ è di classe $C^k$. Per lo stesso teorema ogni $f^{(j)}$ con $j < k$ è continua. Quindi le classi formano una catena
$$ C^\infty \subseteq \dots \subseteq C^2 \subseteq C^1 \subseteq C^0 . $$
I polinomi sono lisci su $\mathbb{R}$, poiché ogni derivata è di nuovo un polinomio. Le funzioni razionali sono lisce dove il denominatore non è 0, per la regola del quoziente e per induzione. Il Capitolo 16 mostra che $\exp$, $\sin$ e $\cos$ sono lisce su $\mathbb{R}$.

Le inclusioni sono strette: per ogni $k$ esiste una funzione di classe $C^k$ che non è di classe $C^{k+1}$. Le funzioni $x^k |x|$ ne sono esempi.

::: example ex:der-ck-ladder (Una derivata in più a ogni passo)
1. $f(x) = x|x|$ vale $x^2$ per $x \ge 0$ e $-x^2$ per $x < 0$. Quindi $f'(x) = 2x$ per $x > 0$ e $f'(x) = -2x$ per $x < 0$. In 0 il rapporto vale $h|h|/h = |h|$, che tende a 0, quindi $f'(0) = 0$. In tutto, $f'(x) = 2|x|$ su $\mathbb{R}$. Questa funzione è continua, quindi $f$ è di classe $C^1$. Ma $2|x|$ non ha derivata in 0, quindi $f$ non è derivabile due volte e non è di classe $C^2$.
2. $f(x) = x^2 |x| = |x|^3$. Allo stesso modo $f'(x) = 3x|x|$ su $\mathbb{R}$; in 0 il rapporto è $h|h|$, con limite 0. Per il caso 1, $f'' = 6|x|$, che è continua ma non ha derivata in 0. Quindi $f$ è di classe $C^2$ e non di classe $C^3$.
3. Per induzione, $x^k |x|$ è di classe $C^k$ e non di classe $C^{k+1}$ su $\mathbb{R}$.
:::

La @fig:der-ck-ladder mostra il caso 2. Il punto angoloso di $|x|$ è nascosto anche in $|x|^3$, ma emerge solo dopo due derivate. A ogni derivata il grafico diventa un po' meno liscio, finché appare lo spigolo.

::: figure fig:der-ck-ladder {fig=n1-ck-ladder width=1}
La funzione $|x|^3$ e le sue derivate. (a) $|x|^3$, che sembra liscia in 0. (b) La sua derivata $3x|x|$, che ha ancora una tangente in 0. (c) La sua derivata seconda $6|x|$, con un punto angoloso in 0. Quindi $|x|^3$ è di classe $C^2$ ma non ha derivata terza in 0.
:::

La regola del prodotto si estende alle derivate superiori. Se $f$ e $g$ sono derivabili due volte, allora
$$ (fg)'' = (f'g + fg')' = f''g + 2f'g' + fg'' . $$
I coefficienti $1, 2, 1$ sono quelli di $(x + y)^2$, e l'@exr:der-leibniz dimostra la regola di Leibniz per $(fg)^{(n)}$ con i coefficienti binomiali.

::: pitfall pit:der-ck-check-point
Per stabilire se una funzione definita a tratti è di classe $C^k$, studia con il rapporto incrementale, a ogni ordine, il punto in cui i pezzi si incontrano. Per $f(x) = x^2$ per $x \le 0$ e $f(x) = x^3$ per $x > 0$, i due pezzi hanno derivate $2x$ e $3x^2$, entrambe nulle in 0, e il rapporto in 0 tende a 0 da entrambi i lati. Quindi $f'$ esiste ed è continua, e $f$ è di classe $C^1$. Le derivate seconde $2$ e $6x$ hanno in 0 limiti 2 e 0, e $f''(0)$ non esiste: il rapporto $f'(h)/h$ vale $2$ per $h < 0$ e $3h$ per $h > 0$.
:::

::: check chk:der-higher
1. Calcola $f^{(n)}(x)$ per $f(x) = 1/(1 - x)$ su $(-\infty, 1)$.
2. La funzione $f(x) = x^3$ per $x \ge 0$ e $f(x) = 0$ per $x < 0$ è di classe $C^2$? Di classe $C^3$?
3. Dimostra che $(fg)''' = f'''g + 3f''g' + 3f'g'' + fg'''$ per $f$ e $g$ derivabili tre volte.
:::
