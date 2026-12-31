---
title: Zeri e poli
source: content/G6-riemann-surfaces/05-divisors-line-bundles/01-divl-examples.md
source_hash: "d4ab4a3a"
translator: agent
reviewed_by: ""
---

Gli esempi di questa sezione sono funzioni e differenziali dei Capitoli da 1 a 3. Per ognuno elenchiamo i punti in cui l'ordine non è $0$, con gli ordini come coefficienti. Quando un punto di $\mathbb{P}^1$ o di un toro è dato da un numero $a$, in un elenco di questo tipo lo scriviamo $[a]$, così che $[1] - [0]$ sia una differenza formale di due punti e non un numero. Il punto $\infty$ non ha bisogno di parentesi.

## Funzioni razionali

Su $\mathbb{P}^1$ la funzione $z$ ha uno zero semplice in $0$ e un polo semplice in $\infty$. Scrivi
$$ \operatorname{div} z = [0] - \infty . $$
Una funzione razionale $f = c \, (z - a_1) \cdots (z - a_m)/((z - b_1) \cdots (z - b_n))$ ridotta ai minimi termini, con $c \neq 0$, ha come zeri gli $a_j$, come poli i $b_k$, e ha ordine $n - m$ in $\infty$ (@prop:rsurf-sphere-functions). Quindi
$$ \operatorname{div} f = [a_1] + \dots + [a_m] - [b_1] - \dots - [b_n] + (n - m) \, \infty . $$ {#eq:divl-rational-divisor}
I coefficienti hanno somma $0$. L'elenco determina $f$ a meno del fattore $c$. Viceversa, ogni elenco di punti con coefficienti interi di somma $0$ proviene da una funzione razionale: moltiplica le potenze di $z - a$ per i punti finiti $a$ dell'elenco, e il coefficiente in $\infty$ è allora quello giusto.

## Funzioni ellittiche

Su un toro $\mathbb{C}/\Lambda$ la funzione $\wp$ ha un polo doppio in $[0]$ e nessun altro polo. Per $c \in \mathbb{C}$ la funzione $\wp - c$ ha due zeri per il @thm:ell-zeros-poles, e poiché $\wp$ è pari, sono $[a]$ e $[-a]$ per un certo $a$. Quindi
$$ \operatorname{div}(\wp - \wp(a)) = [a] + [-a] - 2 [0] , \qquad a \notin \Lambda . $$ {#eq:divl-wp}
Se $2a \in \Lambda$, i due zeri coincidono in un punto, uno zero doppio (@fig:divl-wp-divisor). Esistono tre punti di questo tipo, i semiperiodi. Sono gli zeri di $\wp'$, quindi $\operatorname{div} \wp' = [\frac{\omega_1}{2}] + [\frac{\omega_2}{2}] + [\frac{\omega_1 + \omega_2}{2}] - 3 [0]$.

::: figure fig:divl-wp-divisor {fig=g6-divl-wp-divisor width=0.9}
Il divisore di $\wp - e$ in un parallelogramma di $\Lambda$ con $0$ al centro. Il polo in $0$ è un quadrato, con il numero $-2$, e gli zeri sono punti. (a) Per la maggior parte dei valori di $e$ ci sono due zeri semplici $a$ e $-a$. (b) Per $e = \wp(\frac{\omega_1}{2})$ il semiperiodo $\frac{\omega_1}{2}$ è uno zero doppio. I punti $\frac{\omega_1}{2}$ e $-\frac{\omega_1}{2}$ sui lati opposti sono lo stesso punto del toro.
:::

Qui i coefficienti hanno di nuovo somma $0$, ma questo non basta per una funzione. Nessuna funzione ellittica ha un solo zero semplice e un solo polo semplice (@cor:ell-no-order-one). Nell'@eq:divl-wp gli zeri $a$ e $-a$ hanno inoltre somma $0$ in $\mathbb{C}/\Lambda$. Per la relazione di Abel (@thm:ell-abel) questo vale per ogni funzione ellittica non costante: la somma degli zeri meno la somma dei poli è $0$ in $\mathbb{C}/\Lambda$.

## Una superficie di genere 2

Sia $X$ la superficie compatta $y^2 = x^5 - 1$, con l'unico punto $\infty$ sopra $x = \infty$. Siano $P_\pm = (0, \pm i)$ e $Q_k = (\zeta^k, 0)$ per $k = 0, \dots, 4$, dove $\zeta = e^{2 \pi i/5}$. In $P_\pm$ la funzione $x$ è una carta. In $Q_k$ la funzione $y$ è una carta, e $x - \zeta^k$ ha uno zero doppio lì. In $\infty$ la funzione $v$ dell'@eq:rsurf-second-chart è una carta, e $u = 1/x$ ha uno zero doppio poiché $v^2 = u - u^6$. Quindi $x = 1/u$ ha ordine $-2$ e $y = v/u^3$ ha ordine $1 - 6 = -5$. Questo dà i divisori della @fig:divl-opening:
$$ \operatorname{div} x = P_+ + P_- - 2 \infty , \qquad \operatorname{div} y = Q_0 + Q_1 + Q_2 + Q_3 + Q_4 - 5 \infty . $$ {#eq:divl-xy}
In tutti e due i casi i coefficienti hanno somma $0$, come richiede il @thm:brc-degree: una funzione non costante assume i valori $0$ e $\infty$ lo stesso numero di volte.

Anche i differenziali hanno divisori. Il differenziale $dx$ è $2y \, dy/(5 x^4)$ vicino a $Q_k$, con uno zero semplice. Per l'@eq:sdf-order-df ha ordine $-3$ in $\infty$, e non ha altri zeri né poli. Quindi
$$ \operatorname{div}(dx) = Q_0 + Q_1 + Q_2 + Q_3 + Q_4 - 3 \infty , \qquad \operatorname{div} \Big( \frac{dx}{y} \Big) = 2 \infty . $$ {#eq:divl-dx}
Tutti e due hanno grado $2 = 2g - 2$ come richiede il @thm:sdf-degree, e la loro differenza è $\operatorname{div} y$.

## Le due domande

Su $\mathbb{P}^1$ un elenco di punti con coefficienti di somma $0$ proviene sempre da una funzione. Su un toro compare un'ulteriore condizione. Su $X$ l'elenco $P_+ - \infty$ non proviene da nessuna funzione, poiché una funzione con un solo polo semplice renderebbe $X$ biolomorfa a $\mathbb{P}^1$ (@cor:brc-simple-pole). Quindi la prima domanda è quali elenchi siano divisori di funzioni. La seconda domanda è quanto sia grande lo spazio delle funzioni con al più poli assegnati. Per esempio, su $\mathbb{P}^1$ le funzioni con al più un polo di ordine $2$ in $\infty$ sono i polinomi di grado al più $2$, uno spazio di dimensione $3$. Su $X$ sono le $a + b x$, uno spazio di dimensione $2$, come mostra la Sezione 5.3. Questo capitolo introduce il linguaggio per tutte e due le domande e risponde nel caso della sfera e del toro. Per tutte le superfici compatte, il Capitolo 6 risponde alla seconda domanda a meno di un secondo termine, e il Capitolo 7 risponde alla prima.

::: check chk:divl-examples
1. Scrivi il divisore di $z^2/(z - 1)$ su $\mathbb{P}^1$ e trova una funzione con divisore $2 [i] - [0] - \infty$.
2. Trova il divisore di $1/x$ e di $x^2/y$ su $y^2 = x^5 - 1$.
3. Trova il divisore di $x \, dx/y$ su $y^2 = x^5 - 1$.
:::
