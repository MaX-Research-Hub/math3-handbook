---
title: "Collegamento: densità e valori attesi condizionati"
source: content/N6-measure/09-radon-nikodym/08-radn-link-p1.md
source_hash: "17d2b3da"
translator: agent
reviewed_by: ""
---

P1 ha definito una densità tramite un integrale di Riemann e ha dimostrato solo l'unicità del valore atteso condizionato generale. Questa sezione mostra che entrambi sono derivate di misure e dimostra l'esistenza che P1 ha lasciato aperta. Qui $X$ è una variabile casuale su uno spazio di probabilità $(\Omega, \mathcal{F}, \mathbb{P})$, non l'insieme di uno spazio di misura.

## Derivate in probabilità {#sec:radn-probability link=P1}

### Una densità è una derivata

Sia $X$ una variabile casuale su $(\Omega, \mathcal{F}, \mathbb{P})$ con legge $\mu_X(B) = \mathbb{P}(X \in B)$ (@def:distribution). Se $f$ è una densità di $X$ nel senso della @def:density, allora $\mu_X$ e $f \cdot m$ sono misure finite che coincidono su ogni semiretta $(-\infty, x]$, per il @thm:lint-riemann e il @thm:lint-improper. Per il @cor:salg-line sono uguali. Quindi
$$ f = \frac{d\mu_X}{dm} . $$
Questo suggerisce la definizione generale: $X$ ha una densità esattamente quando $\mu_X \ll m$, e in tal caso una densità è qualunque versione di $\frac{d\mu_X}{dm}$. Esiste per il @thm:radn-radon-nikodym. Per la @prop:lint-translation e la @prop:radn-chain-rule, $\mathbb{E}[h(X)] = \int h \, d\mu_X = \int h f \, dm$ per ogni funzione di Borel $h \ge 0$.

::: example ex:radn-square-uniform (Il quadrato di un numero uniforme)
Sia $U$ uniforme su $[0, 1]$ e $X = U^2$. Per $0 \le t \le 1$, $F_X(t) = \mathbb{P}(U \le \sqrt t) = \sqrt t = \int_0^t \frac{ds}{2 \sqrt s}$. Quindi $\frac{d\mu_X}{dm}(t) = \frac{1}{2 \sqrt t}$ su $(0, 1]$, e $0$ altrove. Questa densità non è limitata vicino a $0$. È comunque integrabile, e la @fig:radn-density la mostra come limite dei rapporti $\mu_X(I) / m(I)$.
:::

::: figure fig:radn-density {fig=n6-radn-density width=0.95}
La legge di $X = U^2$ con $U$ uniforme su $[0, 1]$. A sinistra: la funzione di ripartizione $F_X(t) = \sqrt t$. A destra: la densità $\frac{1}{2 \sqrt t}$, con i rapporti $\mu_X(I) / m(I)$ sugli intervalli diadici di lunghezza $2^{-4}$ disegnati a gradini. Il primo gradino ha altezza $4$, e la densità non è limitata vicino a $0$.
:::

Una legge può non avere una densità. Una legge discreta è concentrata su un insieme numerabile, e la misura di Cantor è una legge senza masse puntuali e senza densità. Per la @prop:radn-line-decomposition ogni legge è la somma di una parte assolutamente continua, una parte singolare continua e una parte atomica.

### Il valore atteso condizionato a una variabile casuale

Ora dimostriamo la parte di esistenza del @thm:conditional-expectation-exists. Sia $X$ una variabile casuale e $Y$ integrabile. Per insiemi di Borel $B \subseteq \mathbb{R}$, poni
$$ \nu(B) = \mathbb{E}[Y \, \mathbf{1}_{\{X \in B\}}] . $$
L'applicazione $\lambda(E) = \mathbb{E}[Y \mathbf{1}_E]$ è la misura con segno $Y \cdot \mathbb{P}$ su $\mathcal{F}$ (@ex:radn-signed-kinds), e $\nu(B) = \lambda(\{X \in B\})$. Le controimmagini rispetto a $X$ conservano le unioni disgiunte, quindi $\nu$ è una misura con segno su $\mathcal{B}(\mathbb{R})$. Se $\mu_X(B) = 0$, allora $Y \mathbf{1}_{\{X \in B\}} = 0$ quasi certamente, quindi $\nu(B) = 0$. Quindi $\nu \ll \mu_X$, e $\mu_X$ è finita. Il @thm:radn-radon-nikodym dà una funzione di Borel $g$, integrabile rispetto a $\mu_X$, con $\nu(B) = \int_B g \, d\mu_X$. Per la @prop:lint-translation con $T = X$, $Z = g(X)$ è integrabile e
$$ \int_B g \, d\mu_X = \int (g \mathbf{1}_B) \circ X \, d\mathbb{P} = \mathbb{E}[Z \, \mathbf{1}_{\{X \in B\}}] . $$
Quindi $\mathbb{E}[Y \mathbf{1}_{\{X \in B\}}] = \mathbb{E}[Z \mathbf{1}_{\{X \in B\}}]$ per ogni $B$ di Borel, e $Z$ è un valore atteso condizionato di $Y$ rispetto a $X$ (@def:ce-general).

Gli insiemi $\{X \in B\}$ formano la σ-algebra $\sigma(X) \subseteq \mathcal{F}$ generata da $X$. Quindi $Z$ soddisfa anche l'@eq:radn-conditional per $\mathcal{G} = \sigma(X)$, e $\mathbb{E}[Y \mid X] = \mathbb{E}[Y \mid \sigma(X)]$ quasi certamente. La dimostrazione dà di più: il valore atteso condizionato è una funzione di Borel di $X$, la derivata $\frac{d\nu}{d\mu_X}$ valutata in $X$. La prima formula $\mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y]$ della regola della torre di P1 (@thm:tower-rule) è il caso $\mathcal{G} = \sigma(X)$ e $\mathcal{H} = \{\emptyset, \Omega\}$ della @prop:radn-tower.

::: check chk:radn-link-p1
1. Sia $X$ uniforme su $\{0, 1\}$ e $Y = 2X + 1$. Trova $\nu(B)$ per $B = \{1\}$, e $g = \frac{d\nu}{d\mu_X}$ nei punti $0$ e $1$.
2. Trova la densità di $X = -\ln U$ con $U$ uniforme su $(0, 1)$ come $\frac{d\mu_X}{dm}$.
3. Una variabile casuale con legge $\frac12 \delta_0 + \frac12 \mu_c$ ha una densità?
:::
