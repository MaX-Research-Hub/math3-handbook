---
title: Oscillazione
source: content/N3-real-analysis/13-lebesgue/02-leb-oscillation.md
source_hash: "36d2d71f"
translator: agent
reviewed_by: ""
---

La continuità in un punto afferma che i valori di $f$ vicino al punto sono vicini tra loro. L'oscillazione misura quanto sono distanti. Trasforma in un numero la domanda sulla continuità, che ammette solo sì o no, e gli insiemi in cui questo numero è grande sono chiusi.

## L'oscillazione in un punto

N1 ha usato la differenza $M - m = \sup \{ |f(y) - f(z)| : y, z \in J \}$ tra l'estremo superiore e l'estremo inferiore di una funzione limitata su un intervallo $J$ (@lem:ri-oscillation). Noi la chiamiamo oscillazione di $f$ su $J$ e scriviamo $\operatorname{osc}(f, J)$. Un intervallo più corto dà un valore minore o uguale.

::: definition def:leb-oscillation (Oscillazione)
Sia $f$ limitata su $[a, b]$ e sia $x \in [a, b]$. Per $\delta > 0$ sia $J_\delta = [a, b] \cap (x - \delta, x + \delta)$. L'**oscillazione** di $f$ in $x$ è
$$ \omega_f(x) = \lim_{\delta \to 0^+} \operatorname{osc}(f, J_\delta) = \inf_{\delta > 0} \operatorname{osc}(f, J_\delta) . $$ {#eq:leb-oscillation}
:::

::: lean def:leb-oscillation
:::

Il limite esiste perché $\operatorname{osc}(f, J_\delta)$ decresce al diminuire di $\delta$ ed è almeno $0$.

::: proposition prop:leb-oscillation-continuity (Oscillazione e continuità)
Una funzione limitata $f$ su $[a, b]$ è continua in $x$ se e solo se $\omega_f(x) = 0$.
:::

::: proof
Sia $f$ continua in $x$ e sia $\varepsilon > 0$. Esiste un $\delta > 0$ tale che $|f(y) - f(x)| < \varepsilon$ per $y \in J_\delta$. Allora $|f(y) - f(z)| < 2 \varepsilon$ per $y, z \in J_\delta$, quindi $\omega_f(x) \le 2 \varepsilon$. Viceversa, se $\omega_f(x) = 0$ e $\varepsilon > 0$, esiste un $\delta$ tale che $\operatorname{osc}(f, J_\delta) < \varepsilon$. Poiché $x \in J_\delta$, ciò dà $|f(y) - f(x)| < \varepsilon$ per ogni $y \in J_\delta$.
:::

::: lean prop:leb-oscillation-continuity
:::

::: example ex:leb-oscillations (Oscillazioni)
1. Sia $f$ con un salto in $x$: i limiti laterali $f(x^-)$ e $f(x^+)$ esistono e sono diversi, e $f(x)$ è compreso tra essi. Allora $\omega_f(x) = |f(x^+) - f(x^-)|$, l'ampiezza del salto.
2. Sia $f(x) = \sin(1/x)$ per $x \ne 0$ e $f(0) = 0$. Ogni intorno di $0$ contiene punti in cui $f = 1$ e punti in cui $f = -1$. Quindi $\omega_f(0) = 2$.
3. La funzione di Thomae $T$ ha $\omega_T(x) = T(x)$ in ogni punto: il limite di $T$ in ogni punto è $0$ (@prop:cont-thomae), quindi i valori vicini a $x$ diversi da $T(x)$ sono vicini a $0$.
4. La funzione di Dirichlet ha oscillazione $1$ in ogni punto.
:::

La @fig:leb-oscillation mostra i primi due casi.

::: figure fig:leb-oscillation {fig=n3-leb-oscillation width=0.9}
(a) Una funzione con un salto di ampiezza $1$ in $x = 1$. Su ogni intervallo $J_\delta$ intorno a $1$, i valori riempiono una banda di altezza vicina a $1$, quindi l'oscillazione in $1$ è $1$. (b) La funzione $\sin(1/x)$ con valore $0$ in $0$. Ogni intorno di $0$ contiene i valori $1$ e $-1$, quindi l'oscillazione in $0$ è $2$.
:::

## Gli insiemi di oscillazione grande

::: proposition prop:leb-oscillation-closed (L'oscillazione grande è una condizione chiusa)
Sia $f$ limitata su $[a, b]$ e sia $\varepsilon > 0$. L'insieme $D_\varepsilon = \{ x \in [a, b] : \omega_f(x) \ge \varepsilon \}$ è chiuso. L'insieme $D$ dei punti in cui $f$ non è continua è l'unione degli insiemi $D_{1/n}$ per $n \ge 1$.
:::

::: proof
Mostriamo che il complementare di $D_\varepsilon$ in $[a, b]$ è aperto in $[a, b]$. Sia $\omega_f(x) < \varepsilon$ e scegliamo $\delta > 0$ con $\operatorname{osc}(f, J_\delta) < \varepsilon$. Sia $x' \in [a, b]$ con $|x' - x| < \delta / 2$. L'intervallo di raggio $\delta/2$ intorno a $x'$ è contenuto nell'intervallo di raggio $\delta$ intorno a $x$. Quindi $\omega_{f}(x') \le \operatorname{osc}(f, J_\delta) < \varepsilon$, e $x' \notin D_\varepsilon$. Dunque $D_\varepsilon$ è chiuso in $[a, b]$, e quindi chiuso in $\mathbb{R}$. Per la @prop:leb-oscillation-continuity, $x \in D$ esattamente quando $\omega_f(x) > 0$, cioè quando $\omega_f(x) \ge 1/n$ per qualche $n$.
:::

Quindi l'insieme dei punti di discontinuità di una funzione limitata è un insieme $F_\sigma$ (@def:baire-f-sigma). Ciò è coerente con il @thm:baire-continuity-points, che mostra che i punti di continuità formano un insieme $G_\delta$. Gli insiemi $D_\varepsilon$ sono chiusi e limitati, quindi compatti. Il criterio di Lebesgue usa questa compattezza.

::: check chk:leb-oscillation
1. Calcola $\omega_f(0)$ per $f(x) = \lfloor x \rfloor$ su $[-1, 1]$ e per $f(x) = x \sin(1/x)$ con $f(0) = 0$.
2. Sia $f$ la funzione indicatrice di $[0, \frac12]$ su $[0, 1]$. Trova gli insiemi $D_\varepsilon$ per $0 < \varepsilon \le 1$.
3. Per la funzione di Thomae su $[0, 1]$, descrivi $D_{1/3}$.
:::
