---
title: Migliore approssimazione
source: content/N7-functional-analysis/02-hilbert-spaces/01-hilb-examples.md
source_hash: "edd04d54"
translator: agent
reviewed_by: ""
---

L'apertura del capitolo chiedeva il polinomio di secondo grado più vicino a $f(x) = |x|$ su $[-1, 1]$. Questa sezione dà le due risposte e poi raccoglie gli spazi di Hilbert del capitolo.

## Due migliori approssimazioni di secondo grado

La @fig:hilb-opening mostra $f$ con due polinomi di secondo grado. Il primo, $q(x) = x^2 + \frac18$, è il migliore per la norma del sup. Il secondo, $p(x) = \frac{3}{16} + \frac{15}{16} x^2$, è il migliore per la norma di $L^2[-1, 1]$. Il riquadro destro mostra gli errori $f - q$ e $f - p$.

::: example ex:hilb-sup-best (Il migliore nella norma del sup)
Sia $e = f - q$. Su $[0, 1]$ si ha $e(x) = x - x^2 - \frac18$, che cresce da $-\frac18$ in $x = 0$ fino a $\frac18$ in $x = \frac12$, e poi ricade a $-\frac18$ in $x = 1$. Poiché $e$ è pari, $|e| \le \frac18$ su $[-1, 1]$, e $e$ assume i valori $-\frac18, \frac18, -\frac18, \frac18, -\frac18$ in $-1, -\frac12, 0, \frac12, 1$.

Supponi che un polinomio $r$ di grado al più $2$ soddisfi $|f - r| < \frac18$ su $[-1, 1]$. Allora $r - q = (f - q) - (f - r)$ ha il segno di $f - q$ nei cinque punti. Quindi $r - q$ cambia segno quattro volte e ha quattro zeri. Un polinomio di grado al più $2$ con quattro zeri è $0$, ma $r - q$ non è $0$ nei cinque punti. Quindi un $r$ così non esiste, e $\lVert f - q \rVert_\infty = \frac18$ è il minimo errore nella norma del sup.
:::

Il ragionamento non dà un metodo per altre funzioni. La risposta in $L^2$ viene invece da un metodo. Sia $\lVert g \rVert_2 = \big( \int_{-1}^{1} |g|^2 \big)^{1/2}$. Allora $\lVert f - p \rVert_2^2$ è una funzione quadratica dei tre coefficienti di $p$, e il suo minimo si trova risolvendo un sistema lineare. L'@ex:hilb-best-quadratic risolve il sistema e trova
$$ \lVert f - p \rVert_2 = \frac{1}{\sqrt{96}} \approx 0.1021 , \qquad \lVert f - q \rVert_2 = \sqrt{\frac{7}{480}} \approx 0.1208 . $$
L'errore di $p$ nella norma del sup è $\frac{3}{16} = 0.1875$, in $x = 0$. Ogni polinomio vince nella propria norma. Il metodo per $p$ funziona perché la norma di $L^2$ viene dal prodotto scalare $\langle g, h \rangle = \int_{-1}^{1} \overline{g} h$, e il miglior $p$ è la proiezione ortogonale di $f$ sui polinomi di secondo grado.

## Spazi di Hilbert

Uno spazio con prodotto scalare è uno spazio vettoriale con un prodotto scalare, reale come in A1 (@def:inner-product-space) o complesso come in A2 (@def:cip-hermitian-inner-product). La sua norma è $\lVert x \rVert = \langle x, x \rangle^{1/2}$, e vale la disuguaglianza di Cauchy-Schwarz $|\langle x, y \rangle| \le \lVert x \rVert \lVert y \rVert$ (@thm:cip-cauchy-schwarz). Un [[hilbert-space|spazio di Hilbert]] è uno spazio con prodotto scalare completo rispetto a questa norma, come in N6, Sezione 8.7. Gli esempi di questo capitolo sono i seguenti.

1. $\mathbb{K}^n$ con $\langle x, y \rangle = \sum_{k=1}^{n} \overline{x_k} y_k$. È completo, poiché ogni coordinata di una successione di Cauchy è una successione di Cauchy.
2. $\ell^2$, le successioni $x = (x_1, x_2, \ldots)$ di scalari con $\sum |x_k|^2 < \infty$, con $\langle x, y \rangle = \sum_{k \ge 1} \overline{x_k} y_k$. È completo per il @thm:bsp-ellp-complete, la cui dimostrazione vale anche per scalari complessi.
3. $L^2(\mu)$ per una misura $\mu$, con $\langle f, g \rangle = \int \overline{f} g \, d\mu$. È completo per il @thm:lsp-riesz-fischer. Lo spazio $\ell^2$ è il caso della misura di conteggio su $\{1, 2, \ldots\}$.

Non tutti gli spazi con prodotto scalare sono completi. Lo spazio $c_{00}$ delle successioni finite, con il prodotto scalare di $\ell^2$, è denso in $\ell^2$ ma non gli è uguale, quindi non è completo. La @sec:hilb-riesz mostra che cosa non va in uno spazio di questo tipo.

## Uno spazio di funzioni con una derivata

Il terzo esempio ha una norma che misura la derivata. Sia $H_0^1$ l'insieme delle funzioni $f : [0, 1] \to \mathbb{R}$ assolutamente continue (@def:ldiff-absolutely-continuous), con $f' \in L^2[0, 1]$ e $f(0) = f(1) = 0$. Su $H_0^1$ poni
$$ \langle f, g \rangle = \int_0^1 f'(x) g'(x) \, dx , \qquad \lVert f \rVert = \Big( \int_0^1 f'(x)^2 \, dx \Big)^{1/2} . $$
L'integrale esiste, poiché $f'$ e $g'$ appartengono a $L^2[0, 1]$.

::: example ex:hilb-h01-tent (Due funzioni di $H_0^1$)
Sia $f(x) = x (1 - x)$. Allora $f'(x) = 1 - 2x$ e $\lVert f \rVert^2 = \int_0^1 (1 - 2x)^2 \, dx = \frac13$. Sia $g(x) = \sin \pi x$. Allora $g'(x) = \pi \cos \pi x$, quindi $\lVert g \rVert^2 = \frac{\pi^2}{2}$, e $\langle f, g \rangle = \int_0^1 \pi (1 - 2x) \cos \pi x \, dx = \frac{4}{\pi}$. Questo è vicino a $\lVert f \rVert \lVert g \rVert = \frac{\pi}{\sqrt6} \approx 1.283$, quindi le due funzioni hanno quasi la stessa direzione.
:::

La norma di $H_0^1$ controlla i valori di $f$. Per $f = x(1 - x)$ la disuguaglianza dà $\frac14 = f(\frac12) \le \frac{1}{2 \sqrt3} \approx 0.289$.

::: proposition prop:hilb-h01 (Lo spazio $H_0^1$)
1. La forma $\langle f, g \rangle = \int_0^1 f' g'$ è un prodotto scalare su $H_0^1$.
2. Per ogni $f \in H_0^1$ e $a \in [0, 1]$, $|f(a)| \le \sqrt{a (1 - a)} \, \lVert f \rVert$, e $\int_0^1 f^2 \le \frac16 \lVert f \rVert^2$.
3. $H_0^1$ è completo, quindi è uno spazio di Hilbert reale.
:::

::: proof
Per il @thm:ldiff-ftc, ogni $f \in H_0^1$ soddisfa $f(x) = \int_0^x f'$, poiché $f(0) = 0$.

1. La forma è bilineare e simmetrica, e $\langle f, f \rangle \ge 0$. Se $\langle f, f \rangle = 0$, allora $f' = 0$ quasi ovunque, quindi $f(x) = \int_0^x f' = 0$ per ogni $x$.
2. Abbiamo $f(a) = \int_0^a f'$ e $f(a) = -\int_a^1 f'$. La disuguaglianza di Cauchy-Schwarz in $L^2$ dà $f(a)^2 \le a \int_0^a f'^2$ e $f(a)^2 \le (1 - a) \int_a^1 f'^2$. Per $0 < a < 1$, dividi la prima maggiorazione per $a$ e la seconda per $1 - a$, e somma:
$$ f(a)^2 \Big( \frac1a + \frac{1}{1 - a} \Big) \le \int_0^1 f'^2 , \qquad \text{quindi} \qquad f(a)^2 \le a (1 - a) \lVert f \rVert^2 . $$
Per $a = 0$ e $a = 1$ entrambi i membri sono $0$. Integra la maggiorazione su $a \in [0, 1]$, con $\int_0^1 a (1 - a) \, da = \frac16$.
3. Sia $(f_n)$ una successione di Cauchy in $H_0^1$. Allora $(f_n')$ è una successione di Cauchy in $L^2[0, 1]$ e ha un limite $g$ per il @thm:lsp-riesz-fischer. Poiché $L^2[0, 1] \subseteq L^1[0, 1]$, possiamo porre $f(x) = \int_0^x g$. La disuguaglianza di Cauchy-Schwarz dà $|f_n(x) - f(x)| \le \int_0^1 |f_n' - g| \le \lVert f_n' - g \rVert_2$, quindi $f_n \to f$ uniformemente e $f(1) = \lim f_n(1) = 0$. Per il @thm:ldiff-ftc, $f$ è assolutamente continua con $f' = g$ quasi ovunque. Dunque $f \in H_0^1$ e $\lVert f_n - f \rVert = \lVert f_n' - g \rVert_2 \to 0$.
:::

::: lean prop:hilb-h01
:::

La disuguaglianza puntuale della parte 2 è la migliore possibile: la @sec:hilb-riesz trova, per ogni $a$, una funzione per cui vale l'uguaglianza.

## Da $\mathbb{C}^n$ a dimensione infinita

In $\mathbb{C}^n$ ogni sottospazio è chiuso, ogni funzionale lineare è limitato e ogni elenco ortonormale si completa a una base ortonormale. In dimensione infinita, sottospazi chiusi, funzionali limitati e sistemi ortonormali completi prendono il loro posto, e un vettore diventa la somma di una serie. La Sezione 14.6 di A2 ha promesso questo passaggio. Il teorema spettrale che gli corrisponde arriva nel Capitolo 10.

::: check chk:hilb-examples
1. Calcola $\lVert x \rVert$ in $\ell^2$ per $x = (2^{-k})_{k \ge 1}$, e $\langle x, y \rangle$ per $y = (1, 0, 0, \ldots)$.
2. Calcola $\lVert f \rVert$ in $H_0^1$ per $f(x) = x$ su $[0, \frac12]$ e $f(x) = 1 - x$ su $[\frac12, 1]$. Verifica la disuguaglianza della parte 2 della @prop:hilb-h01 in $a = \frac12$.
3. Perché $f(x) = x$ non appartiene a $H_0^1$?
:::
