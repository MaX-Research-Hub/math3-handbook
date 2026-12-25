---
title: Che cosa dice la derivata sulla funzione
source: content/N1-calculus/08-mean-value/04-mvt-consequences.md
source_hash: "dff7279a"
translator: agent
reviewed_by: ""
---

Il teorema di Lagrange trasforma informazioni su $f'$ in informazioni su $f$. Se su un intervallo conosciamo il segno di $f'$ o un numero che $|f'|$ non supera, l'@eq:mvt-mean-value dà la stessa informazione per la pendenza di ogni corda, e quindi per le differenze $f(y) - f(x)$.

::: proposition prop:zero-derivative-constant (Derivata nulla)
Sia $f$ continua su un intervallo $I$ e derivabile con $f'(x) = 0$ in ogni punto interno $x$ di $I$. Allora $f$ è costante su $I$.
:::

::: proof
Siano $x < y$ punti di $I$. Tutti i punti compresi tra $x$ e $y$ sono punti interni di $I$. Per il @thm:mean-value esiste un $c \in (x, y)$ tale che $f(y) - f(x) = f'(c)(y - x) = 0$. Quindi $f(x) = f(y)$ per ogni $x, y \in I$.
:::

::: lean prop:zero-derivative-constant
:::

::: corollary cor:mvt-same-derivative (Derivate uguali)
Se $f$ e $g$ sono derivabili su un intervallo $I$ con $f' = g'$, allora $f - g$ è costante su $I$.
:::

::: proof
Applichiamo la @prop:zero-derivative-constant a $f - g$, la cui derivata è $f' - g' = 0$.
:::

Quindi una funzione su un intervallo è determinata dalla sua derivata e da un valore. Se $f'(x) = 3x^2$ su $\mathbb{R}$ e $f(1) = 2$, allora $f - x^3$ è costante, e la costante è $f(1) - 1 = 1$. Quindi $f(x) = x^3 + 1$. Il Capitolo 11 usa questo fatto per calcolare integrali.

::: pitfall pit:mvt-interval-needed
L'intervallo nella @prop:zero-derivative-constant non può essere sostituito con un insieme qualsiasi. La funzione $f(x) = x/|x|$ su $\mathbb{R} \setminus \{0\}$ ha derivata 0 in ogni punto, ma $f(-1) = -1$ e $f(1) = 1$. Il suo dominio è formato da due intervalli, e $f$ è costante su ciascuno di essi.
:::

Il segno di $f'$ determina il verso di $f$. Diciamo che $f$ è crescente su $I$ quando $x < y$ implica $f(x) \le f(y)$ per ogni $x, y \in I$, e decrescente quando $x < y$ implica $f(x) \ge f(y)$. Le versioni strette sono quelle della @def:strictly-monotone.

::: proposition prop:derivative-sign-monotone (Il segno della derivata)
Sia $f$ continua su un intervallo $I$ e derivabile in ogni punto interno di $I$.

1. Se $f' \ge 0$ nei punti interni, allora $f$ è crescente su $I$; se in quei punti $f' > 0$, allora $f$ è strettamente crescente su $I$.
2. Se $f' \le 0$ nei punti interni, allora $f$ è decrescente su $I$; se in quei punti $f' < 0$, allora $f$ è strettamente decrescente su $I$.
3. Se $f$ è crescente su $I$, allora $f'(x) \ge 0$ in ogni punto interno $x$.
:::

::: proof
Siano $x < y$ in $I$. Per il @thm:mean-value, $f(y) - f(x) = f'(c)(y - x)$ per un qualche $c \in (x, y)$, punto interno. Se $f'(c) \ge 0$ la differenza è $\ge 0$, e se $f'(c) > 0$ è $> 0$. Questo dimostra il punto 1; il punto 2 è analogo con i segni invertiti. Per il punto 3, se $f$ è crescente, il rapporto $\big(f(x + h) - f(x)\big)/h$ è $\ge 0$ per $h > 0$ e per $h < 0$, poiché il numeratore ha il segno di $h$. Il suo limite $f'(x)$ è allora $\ge 0$.
:::

La @fig:mvt-monotone-sign illustra la proposizione per un polinomio di terzo grado.

::: figure fig:mvt-monotone-sign {fig=n1-monotone-sign width=0.8}
In alto, il grafico di $f(x) = \tfrac13 x^3 - x^2 - 3x$. In basso, la sua derivata $f'(x) = x^2 - 2x - 3 = (x + 1)(x - 3)$, con il suo segno. Dove $f' > 0$, su $(-\infty, -1)$ e su $(3, \infty)$, la funzione $f$ cresce; lì il suo grafico è disegnato a colori. Dove $f' < 0$, su $(-1, 3)$, decresce.
:::

Il viceversa della forma stretta è falso: $x^3$ è strettamente crescente, ma la sua derivata è 0 in 0. Una funzione strettamente crescente ha $f' \ge 0$ per il punto 3, non di più. Non basta nemmeno una derivata positiva in un solo punto: nell'@exr:mvt-positive-at-point una funzione con $f'(0) > 0$ non è crescente in nessun intorno di 0.

La proposizione individua gli estremi locali tra i punti critici. Nella @fig:mvt-monotone-sign, $f$ cresce su $(-\infty, -1]$ e decresce su $[-1, 3]$, quindi ha un massimo locale in $-1$. Decresce su $[-1, 3]$ e cresce su $[3, \infty)$, quindi ha un minimo locale in 3. Questo è il criterio della prima derivata: un massimo locale dove $f'$ passa da $+$ a $-$, e un minimo locale dove passa da $-$ a $+$.

::: example ex:mvt-bernoulli (Disuguaglianza di Bernoulli)
Per ogni intero $n \ge 1$ e ogni $x > -1$ vale $(1 + x)^n \ge 1 + nx$. Sia $g(x) = (1 + x)^n - 1 - nx$ su $(-1, \infty)$. Allora $g'(x) = n\big((1 + x)^{n - 1} - 1\big)$. Questa derivata è $\le 0$ per $-1 < x \le 0$ e $\ge 0$ per $x \ge 0$. Quindi $g$ decresce su $(-1, 0]$ e cresce su $[0, \infty)$, e $g(x) \ge g(0) = 0$ per ogni $x > -1$.
:::

Se $|f'|$ non supera un certo numero, nemmeno la rapidità con cui $f$ varia lo supera.

::: proposition prop:mvt-lipschitz (Derivata limitata)
Sia $f$ continua su un intervallo $I$ e derivabile nei suoi punti interni, con $|f'(x)| \le M$ in tutti questi punti. Allora $|f(x) - f(y)| \le M|x - y|$ per ogni $x, y \in I$.
:::

::: proof
Per $x \ne y$, il @thm:mean-value fornisce un $c$ compreso tra $x$ e $y$ tale che $|f(x) - f(y)| = |f'(c)|\,|x - y| \le M|x - y|$.
:::

Ad esempio, $|x^3 - y^3| \le 3|x - y|$ per $x, y \in [-1, 1]$, poiché $|3t^2| \le 3$ su $[-1, 1]$. Una funzione con questa proprietà per un qualche $M$ si dice lipschitziana. Per l'@exr:cont-lipschitz essa è uniformemente continua. Il Capitolo 13 usa questa stima per dimostrare che il metodo di Newton converge.

::: check chk:mvt-consequences
1. Dimostra che $x^3 + x$ è strettamente crescente su $\mathbb{R}$.
2. Trova gli intervalli su cui $x^3 - 12x$ cresce e quelli su cui decresce, e i suoi estremi locali.
3. Sia $f'(x) = 2x + 1$ su $\mathbb{R}$ e $f(0) = 3$. Trova $f$.
:::
