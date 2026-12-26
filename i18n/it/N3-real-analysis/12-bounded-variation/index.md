---
title: Variazione limitata e integrale di Riemann-Stieltjes
source: content/N3-real-analysis/12-bounded-variation/index.md
source_hash: "81dd63cc"
translator: agent
reviewed_by: ""
---

Quanto sale e scende il grafico di una funzione? Per la funzione nella @fig:bv-opening il grafico sale in totale di $3.79$ e scende di $2.29$, quindi percorre $6.08$ nella direzione verticale. Questo numero è la variazione totale della funzione. È finita per le funzioni monotone, per le funzioni lipschitziane e per le loro differenze, ed è infinita per alcune funzioni continue come $x \sin(1/x)$ vicino a $0$.

::: figure fig:bv-opening {fig=n3-bv-opening width=0.85}
La funzione $f(x) = \sin(\pi x) + x/2$ su $[0, 3]$. Sale su due intervalli, di $1.26$ e di $2.53$, e scende su due intervalli, di $1.53$ e di $0.76$. La barra a destra impila le salite e le discese. La loro somma, $6.08$, è la variazione totale di $f$. Le salite meno le discese danno $f(3) - f(0) = 1.5$.
:::

Le funzioni a variazione totale finita sono le funzioni a variazione limitata. Camille Jordan scoprì che sono esattamente le differenze di due funzioni crescenti. Quindi condividono alcune proprietà delle funzioni monotone: hanno limiti unilaterali ovunque e al più una quantità numerabile di salti. Una funzione monotona può comunque essere strana. La funzione di Cantor cresce da $0$ a $1$ ed è continua, ma è costante su intervalli di lunghezza totale $1$.

Nella seconda metà del capitolo si integra rispetto a funzioni di questo tipo. Un integrale di Riemann-Stieltjes $\int f \, d\alpha$ pesa ogni pezzo $[x_{i-1}, x_i]$ di una partizione con l'incremento $\alpha(x_i) - \alpha(x_{i-1})$ invece che con la lunghezza. Una funzione a gradini $\alpha$ trasforma l'integrale in una somma finita, e una $\alpha$ regolare lo trasforma in $\int f \alpha' \, dx$. Somme e integrali diventano quindi due casi di un'unica nozione. L'integrale esiste per $f$ continua e per $\alpha$ a variazione limitata. Soddisfa una formula di integrazione per parti, che contiene la somma per parti di Abel. Il capitolo si conclude con un teorema di Frigyes Riesz: ogni funzionale lineare limitato su $C[a, b]$ è un integrale rispetto a una funzione a variazione limitata.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare la variazione totale di una funzione e stabilire se una funzione ha variazione limitata;
- scrivere una funzione a variazione limitata come differenza di due funzioni crescenti e decomporre una funzione crescente nei suoi salti e in una parte continua;
- descrivere la funzione di Cantor e spiegare perché è continua e crescente ma costante sulla maggior parte di $[0, 1]$;
- calcolare integrali di Riemann-Stieltjes con integratori a gradini e con integratori regolari, e dimostrare che esistono per funzioni continue e integratori a variazione limitata;
- usare l'integrazione per parti per gli integrali di Riemann-Stieltjes, per studiare somme e per dimostrare il secondo teorema del valor medio;
- rappresentare un funzionale lineare positivo su $C[a, b]$ come integrale di Riemann-Stieltjes.

## Prerequisiti

Da N1 servono le partizioni, le somme superiori e inferiori, le somme di Riemann e l'integrale di Riemann (@def:ri-partition, @def:lower-sum, @def:upper-sum, @def:riemann-sum, @def:mesh, @def:riemann-integrable, @thm:riemann-sums-converge, @thm:integral-properties), i limiti unilaterali delle funzioni monotone (@prop:cont-monotone-one-sided, @prop:monotone-discontinuities-countable). Servono inoltre il teorema di Lagrange (@thm:mean-value) e il teorema fondamentale del calcolo (@thm:ftc-second). Dai capitoli precedenti servono la continuità uniforme sugli insiemi compatti (@thm:mcont-heine-cantor), le applicazioni lipschitziane (@def:mcont-lipschitz) e l'insieme di Cantor (@def:cpt-cantor-set). Servono anche lo spazio $C[a, b]$ con la norma del sup (@cor:cmpl-continuous-functions), le applicazioni lineari limitate (@def:nsp-bounded-operator, @def:nsp-operator-norm) e il principio delle contrazioni di Banach (@thm:cmap-banach).
