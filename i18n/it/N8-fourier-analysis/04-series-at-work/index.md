---
title: "Le serie di Fourier al lavoro: la disuguaglianza isoperimetrica, l'equidistribuzione di Weyl e l'equazione del calore sulla circonferenza"
source: content/N8-fourier-analysis/04-series-at-work/index.md
source_hash: "7f0e8ae6"
translator: agent
reviewed_by: ""
---

Prendi un filo chiuso di lunghezza $2\pi$ e disponilo su un tavolo a forma di circonferenza, di ellisse o di quadrato (@fig:fwrk-opening). La circonferenza racchiude l'area maggiore. Succede sempre, fra tutte le curve chiuse di data lunghezza, e questo capitolo lo dimostra con le serie di Fourier, con il ragionamento di Hurwitz del 1902.

::: figure fig:fwrk-opening {fig=n8-fwrk-opening width=0.95}
Tre curve chiuse di lunghezza $2\pi$: una circonferenza di raggio $1$, un'ellisse di semiassi $1.29705$ e $0.64852$, e un quadrato di lato $\pi/2$. Le loro aree sono $3.14159$, $2.64260$ e $2.46740$, e i rapporti $4\pi A/L^2$ sono $1$, $0.84117$ e $0.78540$.
:::

Gli stessi strumenti dicono come le parti frazionarie di $\sqrt2, 2\sqrt2, 3\sqrt2, \dots$ riempiono $[0, 1)$ e come il calore si diffonde in un anello. Ogni volta un problema sulle funzioni diventa un problema più facile sui coefficienti.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare la disuguaglianza di Wirtinger $\lVert f \rVert_2 \le \lVert f' \rVert_2$ per funzioni di media $0$, e trovare i casi di uguaglianza;
- dimostrare la disuguaglianza isoperimetrica $4\pi A \le L^2$ per curve di classe $C^1$ con serie di Fourier;
- stabilire con il criterio di Weyl se una successione è equidistribuita modulo $1$, e applicarlo a $n\alpha$ e alle prime cifre di $2^n$;
- risolvere l'equazione del calore sulla circonferenza con le serie di Fourier, e dimostrare che la soluzione tende alla temperatura iniziale;
- usare il nucleo del calore sulla circonferenza come buon nucleo, e dimostrare il principio del massimo;
- leggere l'assenza di derivata da blocchi di coefficienti con il nucleo di de la Vallée Poussin.

## Prerequisiti

Dal Capitolo 1 ti servono i coefficienti $\hat f(n)$, la regola $\widehat{f'}(n) = in \hat f(n)$ (@prop:fser-derivative) e la convoluzione sulla circonferenza (@def:fser-convolution, @thm:fser-convolution). Dal Capitolo 2 ti servono i buoni nuclei (@def:fejr-good-kernel, @thm:fejr-good-kernel), il nucleo di Fejér (@prop:fejr-fejer-formula) e il teorema di Fejér (@thm:fejr-fejer). Da N7, *Analisi funzionale*, o dal Capitolo 3 ti serve l'identità di Parseval (@thm:hilb-parseval, @thm:ltwo-parseval-fejer), e da N7 la completezza del sistema trigonometrico (@thm:hilb-trig-complete). La Sezione 4.3 usa il teorema di Green (@prop:area-line-integral). La Sezione 4.7 usa la funzione di Weierstrass (@def:baire-weierstrass-function).

Come nei Capitoli 1 e 2, una funzione sulla circonferenza $\mathbb{T}$ ha periodo $2\pi$, e $\lVert f \rVert_2^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |f|^2 \, d\theta$. L'identità di Parseval si scrive $\lVert f \rVert_2^2 = \sum_n |\hat f(n)|^2$ per $f \in L^2(\mathbb{T})$.
