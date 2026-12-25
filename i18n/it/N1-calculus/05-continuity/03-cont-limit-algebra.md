---
title: L'algebra dei limiti
source: content/N1-calculus/05-continuity/03-cont-limit-algebra.md
source_hash: "10f9991a"
translator: agent
reviewed_by: ""
---

A scuola, $\lim_{x \to 2} (x^2 + 3x)$ si calcola come $4 + 6 = 10$, prendendo il limite di ogni pezzo. Con la definizione, una dimostrazione completa richiederebbe un nuovo $\delta$ per ogni nuova formula. Con le regole di questa sezione il lavoro si fa una volta sola. Sono le regole per le successioni del Capitolo 2 (@thm:limit-algebra), trasferite tramite il criterio sequenziale.

::: proposition prop:cont-limit-algebra (Limiti di somme, prodotti e quozienti)
Siano $f$ e $g$ funzioni su $D$, sia $a$ come nella @def:function-limit, e siano $\lim_{x \to a} f(x) = L$ e $\lim_{x \to a} g(x) = M$. Allora:

1. $\lim_{x \to a} \big(f(x) + g(x)\big) = L + M$ e $\lim_{x \to a} c f(x) = cL$ per ogni numero $c$;
2. $\lim_{x \to a} f(x) g(x) = LM$;
3. se $M \ne 0$, allora $\lim_{x \to a} f(x)/g(x) = L/M$, dove $f/g$ è definita sull'insieme dei $x \in D$ con $g(x) \ne 0$.
:::

::: proof
Sia $(x_n)$ una successione in $D$ con $x_n \ne a$ e $x_n \to a$. Per il @thm:sequential-criterion, $f(x_n) \to L$ e $g(x_n) \to M$. Per il @thm:limit-algebra, $f(x_n) + g(x_n) \to L + M$, $c f(x_n) \to cL$ e $f(x_n) g(x_n) \to LM$. Ciò vale per ogni successione di questo tipo, quindi l'altra implicazione del @thm:sequential-criterion dà i punti 1 e 2.

Per il punto 3 verifichiamo prima che il quoziente abbia punti vicini ad $a$. Prendiamo $\varepsilon = |M|/2$ nel limite di $g$: esiste un $\delta_0 > 0$ tale che $|g(x) - M| < |M|/2$, e quindi $|g(x)| > |M|/2 > 0$, per $x \in D$ con $0 < |x - a| < \delta_0$. Quindi $g(x) \ne 0$ in tutti i punti di $D$ vicini ad $a$, e $a$ soddisfa la condizione della @def:function-limit per il dominio di $f/g$. Ora sia $(x_n)$ una successione in questo dominio con $x_n \ne a$ e $x_n \to a$. Allora $g(x_n) \to M \ne 0$, e il @thm:limit-algebra dà $f(x_n)/g(x_n) \to L/M$.
:::

::: lean prop:cont-limit-algebra
:::

Le regole valgono anche per i limiti laterali e per i limiti all'infinito con la stessa dimostrazione, per l'@rem:cont-sequential-variants. Il teorema del confronto si trasferisce nello stesso modo.

::: proposition prop:cont-squeeze (Teorema del confronto per funzioni)
Siano $f$, $g$ e $h$ funzioni su $D$ con $f(x) \le g(x) \le h(x)$ per ogni $x \in D$ vicino ad $a$, $x \ne a$. Se $\lim_{x \to a} f(x) = \lim_{x \to a} h(x) = L$, allora $\lim_{x \to a} g(x) = L$.
:::

::: proof
Per una successione $x_n \to a$ in $D$ con $x_n \ne a$, i termini $x_n$ sono vicini ad $a$ per $n$ abbastanza grande, quindi $f(x_n) \le g(x_n) \le h(x_n)$ per $n$ abbastanza grande. Le due successioni esterne tendono a $L$, e il @thm:squeeze dà $g(x_n) \to L$. Il @thm:sequential-criterion dà allora il limite di $g$.
:::

Allo stesso modo la @prop:limit-preserves-le dà: se $f(x) \le g(x)$ per $x$ vicino ad $a$ ed entrambi i limiti esistono, allora $\lim_{x \to a} f(x) \le \lim_{x \to a} g(x)$.

::: example ex:cont-limit-algebra (Limiti con le regole)
1. Un polinomio. Da $\lim_{x \to a} x = a$ (prendi $\delta = \varepsilon$) e $\lim_{x \to a} c = c$, la regola del prodotto dà $\lim_{x \to a} x^2 = a^2$, poi $\lim_{x \to a} x^k = a^k$ per ogni $k$ per induzione. La regola della somma dà allora $\lim_{x \to a} p(x) = p(a)$ per ogni polinomio $p$. Per esempio $\lim_{x \to 2} (x^2 + 3x) = 10$.
2. Un quoziente con $0/0$. Per $\lim_{x \to 2} \dfrac{x^3 - 8}{x - 2}$ la regola del quoziente non si applica, perché il denominatore tende a 0. Per $x \ne 2$ possiamo semplificare: $\dfrac{x^3 - 8}{x - 2} = x^2 + 2x + 4$, e il limite di questo polinomio è $4 + 4 + 4 = 12$. La forma semplificata ha gli stessi valori per ogni $x \ne 2$, quindi ha lo stesso limite.
3. Una radice con $0/0$. Per $x > -1$, $x \ne 0$, moltiplichiamo numeratore e denominatore per $\sqrt{1 + x} + 1$:
$$ \frac{\sqrt{1 + x} - 1}{x} = \frac{(1 + x) - 1}{x\left(\sqrt{1 + x} + 1\right)} = \frac{1}{\sqrt{1 + x} + 1} . $$
L'ultima espressione tende a $\tfrac12$, se sappiamo che $\sqrt{1 + x} \to 1$ per $x \to 0$ (@ex:cont-sqrt, più avanti).
4. Un limite all'infinito. Per $x \ne 0$,
$$ \frac{3x^2 + x}{x^2 + 5} = \frac{3 + 1/x}{1 + 5/x^2} , $$
e $1/x \to 0$ per $x \to \infty$. Le regole danno il limite $3/1 = 3$.
5. Un confronto. Con la funzione di Dirichlet $D$ dell'@ex:cont-sequential-no-limit, la funzione $x D(x)$ vale $x$ per $x$ razionale e 0 per $x$ irrazionale. Poiché $-|x| \le x D(x) \le |x|$ e $|x| \to 0$ per $x \to 0$, la @prop:cont-squeeze dà $\lim_{x \to 0} x D(x) = 0$, benché $D$ non abbia limite in 0.
:::

Con un computer il punto 3 dell'esempio appare diverso. Nell'aritmetica `float64`, la formula $(\sqrt{1 + x} - 1)/x$ dà $0.49999987\dots$ per $x = 10^{-6}$, ma per $x = 10^{-12}$ dà $0.50004\dots$, e per $x = 10^{-16}$ dà 0. La causa è la cancellazione: $\sqrt{1 + x}$ e 1 coincidono in quasi tutte le loro cifre, e la sottrazione lascia solo errori di arrotondamento. La forma $1/(\sqrt{1 + x} + 1)$ non contiene sottrazioni e dà $0.5$ con tutta la precisione possibile. Un limite è un enunciato su numeri esatti; l'@exr:cont-cancellation approfondisce la questione.

::: pitfall pit:cont-limit-rules-need-limits
Le regole richiedono che i limiti dei pezzi esistano, e la regola del quoziente richiede $M \ne 0$. Il limite di una somma può esistere quando i pezzi non hanno limiti: con $H$ dell'@ex:cont-no-limit, né $H(x)$ né $1 - H(x)$ hanno un limite in 0, ma la loro somma è 1. Quindi da «$f + g$ ha un limite» non possiamo concludere nulla su $f$ e $g$. Un quoziente in cui numeratore e denominatore tendono entrambi a 0 può avere qualsiasi limite, o nessuno: confronta $x/x$, $x^2/x$ e $x/x^2$ in 0.
:::

::: check chk:cont-limit-algebra
1. Calcola $\lim_{x \to -1} \dfrac{x^2 + 3x + 2}{x + 1}$ e $\lim_{x \to 3} \dfrac{x^2 + 1}{x - 1}$.
2. Calcola $\lim_{x \to \infty} \dfrac{2x^3 - x}{5x^3 + 4x^2}$ e $\lim_{x \to -\infty} \dfrac{x + 1}{x^2 + 1}$.
3. Trova due funzioni $f$ e $g$ senza limite in 0 il cui prodotto $f(x) g(x)$ abbia limite in 0.
:::
