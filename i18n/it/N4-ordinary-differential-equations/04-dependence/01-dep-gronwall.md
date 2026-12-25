---
title: Disuguaglianza di Grönwall
source: content/N4-ordinary-differential-equations/04-dependence/01-dep-gronwall.md
source_hash: "157e4ba2"
translator: agent
reviewed_by: ""
---

In N1 abbiamo dimostrato che una funzione continua $u \ge 0$ con $u(t) \le C + L \int_{a}^t u$ è al massimo $C e^{L(t - a)}$ (@thm:gronwall). Le costanti $C$ e $L$ sono troppo rigide per questo capitolo. La differenza di due soluzioni di equazioni perturbate soddisfa una disuguaglianza con un termine aggiuntivo che cresce con $t$, e la derivata di una soluzione ne soddisfa una con un coefficiente che varia lungo la soluzione. Questa sezione dimostra la forma generale.

## La forma integrale

::: theorem thm:dep-gronwall (Disuguaglianza di Grönwall)
Siano $u$, $\alpha$ e $\beta$ continue su $[a, b]$, con $\beta \ge 0$, e sia
$$ u(t) \le \alpha(t) + \int_a^t \beta(s) u(s) \, ds \qquad \text{for all } t \in [a, b] . $$ {#eq:dep-gronwall-hyp}
Allora
$$ u(t) \le \alpha(t) + \int_a^t \alpha(s) \beta(s) \exp\Big( \int_s^t \beta(r) \, dr \Big) \, ds \qquad \text{for all } t \in [a, b] . $$ {#eq:dep-gronwall-general}
Inoltre, se $\alpha$ è crescente, allora $u(t) \le \alpha(t) \exp\big( \int_a^t \beta(r) \, dr \big)$.
:::

::: proof
Sia $v(t) = \int_a^t \beta(s) u(s) \, ds$ e $B(t) = \int_a^t \beta(r) \, dr$. Per il teorema fondamentale dell'analisi si ha $v' = \beta u$, e per l'@eq:dep-gronwall-hyp e per $\beta \ge 0$,
$$ v'(t) = \beta(t) u(t) \le \beta(t) \alpha(t) + \beta(t) v(t) . $$
Quindi la derivata di $e^{-B(t)} v(t)$ è $e^{-B(t)} \big( v'(t) - \beta(t) v(t) \big) \le e^{-B(t)} \alpha(t) \beta(t)$. Integriamo da $a$ a $t$ e usiamo $v(a) = 0$:
$$ e^{-B(t)} v(t) \le \int_a^t e^{-B(s)} \alpha(s) \beta(s) \, ds . $$
Moltiplichiamo per $e^{B(t)}$. Poiché $B(t) - B(s) = \int_s^t \beta$, si ottiene $v(t) \le \int_a^t \alpha(s) \beta(s) e^{\int_s^t \beta} \, ds$, e da $u \le \alpha + v$ segue @eq:dep-gronwall-general.

Se $\alpha$ è crescente, allora $\alpha(s) \le \alpha(t)$ per $s \le t$, quindi l'integrale nell'@eq:dep-gronwall-general è al massimo
$$ \alpha(t) \int_a^t \beta(s) e^{B(t) - B(s)} \, ds = \alpha(t) \Big[ -e^{B(t) - B(s)} \Big]_{s = a}^{s = t} = \alpha(t) \big( e^{B(t)} - 1 \big) . $$
Allora $u(t) \le \alpha(t) + \alpha(t)(e^{B(t)} - 1) = \alpha(t) e^{B(t)}$.
:::

Chiamiamo il @thm:dep-gronwall e i suoi casi particolari **disuguaglianza di Grönwall**. Il teorema non richiede $u \ge 0$, e $\alpha$ può essere negativa. Con $\alpha = C$ e $\beta = L$ costanti si ritrova la forma di N1: $u(t) \le C e^{L(t - a)}$. La stima è ottimale: $u(t) = C e^{L(t - a)}$ soddisfa l'ipotesi con l'uguaglianza.

La @fig:dep-gronwall mostra una funzione che soddisfa l'ipotesi con $C = L = 1$, insieme al membro di destra dell'ipotesi e alla stima. Il membro di destra $U(t) = 1 + \int_0^t u$ sta tra $u$ ed $e^t$. Questo è l'ordine della dimostrazione: prima $u \le U$, poi $U \le e^t$ per una disuguaglianza differenziale in $U$.

::: figure fig:dep-gronwall {fig=n4-dep-gronwall width=0.55}
La funzione $u(t) = \exp\big( t/2 + \tfrac18 \sin 4t \big)$ su $[0, 2]$, che soddisfa $u' = \tfrac12(1 + \cos 4t) u \le u$ e quindi $u(t) \le 1 + \int_0^t u$. La curva tratteggiata è il membro di destra $U(t) = 1 + \int_0^t u$, e la curva superiore è la stima $e^t$ della disuguaglianza di Grönwall. Per $t = 2$ i tre valori sono circa $3.1$, $4.5$ e $7.4$.
:::

## La forma con tasso ed errore costanti

La differenza di due soluzioni di due equazioni diverse soddisfa un'ipotesi con un termine che cresce linearmente in $t$. La forma seguente la tratta. È quella che Mathlib usa, col nome `gronwallBound`.

::: corollary cor:dep-gronwall-affine (Un tasso e un errore)
Sia $u$ continua su $[a, b]$, siano $C \ge 0$, $L > 0$ e $\varepsilon \ge 0$, e sia
$$ u(t) \le C + \int_a^t \big( L u(s) + \varepsilon \big) \, ds \qquad \text{for all } t \in [a, b] . $$
Allora
$$ u(t) \le C e^{L(t - a)} + \frac{\varepsilon}{L} \big( e^{L(t - a)} - 1 \big) \qquad \text{for all } t \in [a, b] . $$ {#eq:dep-gronwall-affine}
:::

::: proof
Sia $w = u + \varepsilon / L$. Allora
$$ w(t) \le C + \frac{\varepsilon}{L} + L \int_a^t u(s) \, ds + \varepsilon (t - a) = C + \frac{\varepsilon}{L} + L \int_a^t w(s) \, ds . $$
Il @thm:dep-gronwall con la costante $\alpha = C + \varepsilon/L$ e $\beta = L$ dà $w(t) \le (C + \varepsilon/L) e^{L(t - a)}$. Sottraiamo $\varepsilon / L$.
:::

::: lean cor:dep-gronwall-affine
:::

## La forma differenziale

Spesso l'informazione disponibile è una stima sulla derivata. Se $u$ è derivabile e $u' \le \beta u + \gamma$ su $[a, b]$ con $\beta$ e $\gamma$ continue, allora integrando si ottiene $u(t) \le u(a) + \int_a^t \gamma + \int_a^t \beta u$, che è l'@eq:dep-gronwall-hyp. Con $\beta \ge 0$ il teorema si applica. Ma per la forma differenziale il segno di $\beta$ non conta, e la dimostrazione è più breve.

::: proposition prop:dep-gronwall-differential (La forma differenziale)
Sia $u$ derivabile su $[a, b]$ con $u'(t) \le \beta(t) u(t)$, dove $\beta$ è continua di segno qualsiasi. Allora $u(t) \le u(a) \exp\big( \int_a^t \beta \big)$ su $[a, b]$.
:::

::: proof
Con $B(t) = \int_a^t \beta$, la derivata di $e^{-B} u$ è $e^{-B}(u' - \beta u) \le 0$. Quindi $e^{-B(t)} u(t) \le u(a)$.
:::

::: lean prop:dep-gronwall-differential
:::

La forma integrale richiede $\beta \ge 0$. Con $\beta = -1$ e $\alpha = 1$ su $[0, 1]$, la costante $u = \tfrac12$ soddisfa $u(t) \le 1 - \int_0^t u = 1 - t/2$. La conclusione del teorema sarebbe $\tfrac12 \le e^{-t}$, che è falsa per $t = 1$. La forma differenziale non si applica a questa $u$, poiché $u' = 0$ non è al massimo $-u$.

::: example ex:dep-gronwall-norm (La norma di una soluzione di un sistema lineare)
Sia $\mathbf{x}$ soluzione di $\mathbf{x}' = A(t) \mathbf{x}$ su $[a, b]$, dove $A$ è una funzione continua a valori matrici. L'equazione integrale dà
$$ \lVert \mathbf{x}(t) \rVert \le \lVert \mathbf{x}(a) \rVert + \int_a^t \lVert A(s) \rVert \, \lVert \mathbf{x}(s) \rVert \, ds , $$
con la norma operatore $\lVert A(s) \rVert$. Il @thm:dep-gronwall con la costante $\alpha = \lVert \mathbf{x}(a) \rVert$ dà $\lVert \mathbf{x}(t) \rVert \le \lVert \mathbf{x}(a) \rVert \exp \int_a^t \lVert A(s) \rVert \, ds$. Per una matrice costante diventa $\lVert e^{(t - a)A} \mathbf{x}(a) \rVert \le e^{(t - a) \lVert A \rVert} \lVert \mathbf{x}(a) \rVert$, la stima del Capitolo 2.
:::

::: check chk:dep-gronwall
1. Una funzione continua $u$ soddisfa $u(t) \le 2 + \int_0^t 3u(s) \, ds$ su $[0, 1]$. Trova una stima per $u(1)$.
2. Una funzione continua $u$ soddisfa $u(t) \le t + \int_0^t u(s) \, ds$ su $[0, 2]$. Trova una stima per $u(t)$ usando il @cor:dep-gronwall-affine.
3. Perché in generale la stima della disuguaglianza di Grönwall non può essere migliorata?
:::
