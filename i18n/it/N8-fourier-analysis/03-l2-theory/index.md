---
title: "La teoria $L^2$ e l'identità di Parseval"
source: content/N8-fourier-analysis/03-l2-theory/index.md
source_hash: "6a6cd35b"
translator: agent
reviewed_by: ""
---

Come si distribuisce l'energia di un'onda tra le sue armoniche? L'onda triangolare $|\theta|$ ha energia $\frac{1}{2\pi} \int_{-\pi}^{\pi} \theta^2 \, d\theta = \frac{\pi^2}{3}$. La sua media $\frac{\pi}{2}$ ne porta $\frac{\pi^2}{4}$, le armoniche $e^{\pm i\theta}$ portano la maggior parte del resto, e le armoniche superiori ne portano sempre meno. La @fig:ltwo-opening mostra che la somma delle quote è tutta l'energia.

::: figure fig:ltwo-opening {fig=n8-ltwo-opening width=0.95}
(a) Le energie $|\hat f(n)|^2$ dell'onda triangolare per $|n| \le 7$. La barra in $0$ è $\frac{\pi^2}{4} \approx 2.4674$, le barre in $\pm 1$ sono $\frac{4}{\pi^2} \approx 0.4053$, e le altre barre pari sono $0$. (b) L'energia $\sum_{|n| \le N} |\hat f(n)|^2$ di $S_N f$ per $N = 0, \dots, 9$, e l'energia $\frac{\pi^2}{3} \approx 3.2899$ di $f$ (linea tratteggiata).
:::

Il fatto che le energie si sommino così è l'identità di Parseval, che N7 ha dimostrato per ogni sistema ortonormale completo. In questo capitolo la dimostriamo di nuovo a partire dal teorema di Fejér. Poi identifichiamo $L^2(\mathbb{T})$ con lo spazio delle successioni a quadrato sommabile, deduciamo la regolarità e la convergenza assoluta dai coefficienti, estendiamo i coefficienti alle misure e sommiamo le serie $\sum 1/n^{2k}$.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare la completezza del sistema trigonometrico e l'identità di Parseval a partire dalle medie di Fejér, e usarle per sommare serie;
- dimostrare il teorema di Riesz-Fischer per la circonferenza, e passare da una funzione di $L^2(\mathbb{T})$ alla sua successione di coefficienti;
- stabilire per quali $s$ una funzione appartiene allo spazio di Sobolev $H^s(\mathbb{T})$, e dimostrare che la sua serie converge assolutamente quando $s > \frac12$;
- dimostrare il teorema di Bernstein sulla convergenza assoluta per le funzioni di Hölder di esponente $\alpha > \frac12$;
- calcolare i coefficienti di Fourier-Stieltjes di una misura, e dimostrare il teorema di Herglotz sulle successioni definite positive;
- calcolare $\zeta(2k)$ dalla serie di Fourier dei polinomi di Bernoulli.

## Prerequisiti

Dai Capitoli 1 e 2 servono i coefficienti $\hat f(n)$, le somme parziali $S_N f$ e la regola di derivazione (@def:fser-fourier-coefficient, @def:fser-partial-sum, @prop:fser-derivative), e le medie di Fejér con il teorema di Fejér (@def:fejr-cesaro-mean, @thm:fejr-fejer). Da N6 ti servono la completezza di $L^2$ (@thm:lsp-riesz-fischer), le funzioni assolutamente continue (@thm:ldiff-ftc) e il teorema di rappresentazione di Riesz (@thm:rmk-riesz). Da N7 servono la disuguaglianza di Bessel e l'identità di Parseval (@prop:hilb-bessel, @thm:hilb-parseval). La Sezione 3.7 usa i valori di $\zeta$ da N5 (@eq:gz-zeta-even).
