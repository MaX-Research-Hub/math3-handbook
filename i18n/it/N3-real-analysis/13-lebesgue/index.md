---
title: Misura nulla, criterio di Lebesgue e un primo integrale di Lebesgue
source: content/N3-real-analysis/13-lebesgue/index.md
source_hash: "ff703f25"
translator: agent
reviewed_by: ""
---

Quali funzioni limitate hanno un integrale di Riemann? N1 ha risposto in casi particolari: funzioni continue, funzioni monotone, la funzione di Thomae. La funzione di Dirichlet, che vale $1$ sui razionali e $0$ sugli irrazionali, non ne ha nessuno. La differenza sta nella grandezza dell'insieme in cui la funzione è discontinua. I razionali di $[0, 1]$ formano un insieme infinito e denso, ma si possono coprire con intervalli aperti la cui lunghezza totale è minore di un qualsiasi $\varepsilon > 0$ (@fig:leb-opening). Gli insiemi con questa proprietà hanno misura nulla.

::: figure fig:leb-opening {fig=n3-leb-opening width=0.85}
I primi razionali di $[0, 1]$, elencati come $q_1 = 0$, $q_2 = 1$, $q_3 = \frac12$, $q_4 = \frac13$, $q_5 = \frac23$, $q_6 = \frac14$ e così via, ciascuno con un intervallo aperto di lunghezza $\varepsilon / 2^{k}$ attorno a $q_k$, per $\varepsilon = \frac12$. Gli intervalli coprono tutti i razionali di $[0, 1]$ e la somma delle loro lunghezze è $\varepsilon$.
:::

Henri Lebesgue dimostrò nel 1902 che una funzione limitata su $[a, b]$ è integrabile secondo Riemann esattamente quando il suo insieme di discontinuità ha misura nulla. N1 ha enunciato questo criterio senza dimostrazione (@rem:ri-lebesgue). Questo capitolo lo dimostra con l'oscillazione di una funzione e la compattezza di $[a, b]$. Il criterio decide subito tutti gli esempi di N1. Rivela anche i limiti dell'integrale di Riemann. Esiste un insieme chiuso, senza intervalli al suo interno, la cui funzione indicatrice non ha integrale. Esistono successioni di Cauchy di funzioni a gradini rispetto alla distanza $\int |\varphi - \psi|$ che non hanno limite integrabile secondo Riemann.

La seconda metà del capitolo costruisce un integrale più ampio. Seguiamo il metodo di Frigyes Riesz: successioni crescenti di funzioni a gradini definiscono le funzioni superiori, e le differenze di funzioni superiori sono le funzioni integrabili secondo Lebesgue. L'unica nozione di grandezza che ci serve è quella di misura nulla. Ogni funzione integrabile secondo Riemann è integrabile secondo Lebesgue, con lo stesso integrale. Il capitolo si conclude con i teoremi di convergenza, enunciati, e con uno sguardo a N6.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un insieme di numeri reali ha misura nulla, e dimostrare che un intervallo non ce l'ha;
- calcolare l'oscillazione di una funzione in un punto, e usarla per descrivere i punti di continuità;
- dimostrare il criterio di Lebesgue per l'integrabilità di Riemann, e usarlo per stabilire quali funzioni sono integrabili;
- descrivere un insieme di Cantor grasso, e spiegare perché la sua funzione indicatrice non è integrabile secondo Riemann;
- enunciare proprietà che valgono quasi ovunque, e spiegare perché lo spazio delle funzioni a gradini non è completo rispetto alla distanza $\int |\varphi - \psi|$;
- definire l'integrale di Lebesgue a partire dalle funzioni a gradini con il metodo di Riesz, e dimostrare che estende l'integrale di Riemann.

## Prerequisiti

Da N1 servono le partizioni, le somme superiore e inferiore e l'integrale di Riemann (@def:ri-partition, @def:lower-sum, @def:upper-sum, @def:refinement, @lem:ri-refinement, @def:riemann-integrable), il criterio di Riemann (@thm:riemann-criterion) e l'oscillazione su un pezzo (@lem:ri-oscillation). Servono anche le somme di Riemann con maglia piccola (@thm:riemann-sums-converge), la funzione di Thomae (@prop:cont-thomae) e le discontinuità delle funzioni monotone (@prop:monotone-discontinuities-countable). Dai capitoli precedenti servono il teorema di Heine-Borel (@thm:cpt-heine-borel), il lemma del numero di Lebesgue (@thm:cpt-lebesgue-number) e l'insieme di Cantor (@def:cpt-cantor-set, @thm:cpt-cantor-set). Servono inoltre gli insiemi $F_\sigma$ (@def:baire-f-sigma, @thm:baire-continuity-points) e la distanza $L^1$ su $C[0, 1]$, che non è completa (@prop:cmpl-l1-incomplete).
