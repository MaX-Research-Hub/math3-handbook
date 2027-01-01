---
title: Esercizi
source: content/C5-data-analysis/02-linear-models/exercises.md
source_hash: "3076be74"
translator: agent
reviewed_by: ""
---

::: exercise exr:linm-spline-dim {level=1}
Una spline di regressione cubica ha 5 nodi interni. Quanti coefficienti ha? Scrivi la sua base a potenze troncate. Quanti coefficienti ha una spline lineare con gli stessi nodi?
:::

::: exercise exr:linm-huber-value {level=1}
Sia $c = 1.5$ e siano i residui $-4$, $-1$, $0.5$ e $3$. Calcola $\sum_i \rho_c(r_i)$, i valori $\psi_c(r_i)$ e i pesi IRLS $w_i = \min(1, c/\lvert r_i \rvert)$.
:::

::: exercise exr:linm-median-compute {level=1 compute=true}
Sia $y$ la percorrenza delle 392 automobili complete. Trova tutti i punti di minimo di $\sum_i \lvert y_i - q \rvert$ e il minimo, e confrontalo con il valore nella media. Poi trova il punto di minimo di $\sum_i \rho_{0.1}(y_i - q)$ e verifica la condizione del @thm:linm-quantile-minimizer.
:::

::: exercise exr:linm-centring {level=2}
Dimostra il @thm:linm-centring in un secondo modo. Calcola i due autovalori di $X^{\mathsf T} X$ dalla sua traccia e dal suo determinante, e scrivi $\kappa_2(X)$ in forma chiusa. Poi sia $x$ centrato e scalalo per $s > 0$. Dimostra che $\kappa_2([\mathbf{1} \ s x]) = 1$ se e solo se $s = 1/\sqrt{v}$, e verifica i numeri della @sec:linm-computing per il peso in libbre e in 1000 libbre.
:::

::: exercise exr:linm-huber-convex {level=2}
Dimostra la @prop:linm-huber-convex: mostra che $\rho_c' = \psi_c$ è continua e non decrescente, deduci che $\rho_c$ e $F$ sono convesse, e mostra che uno zero del gradiente di $F$ è un punto di minimo.
:::

::: exercise exr:linm-breakdown-median {level=2}
Dimostra la parte 2 del @thm:linm-breakdown. Mostra che se meno di $\lceil n/2 \rceil$ numeri su $n$ vengono sostituiti, la mediana resta compresa tra il minimo e il massimo dei numeri originali. Mostra che $\lceil n/2 \rceil$ numeri sostituiti possono spostarla quanto si vuole. Per $n$ pari la mediana è la media dei due valori centrali.
:::

::: exercise exr:linm-quantile-lp-write {level=2}
Prendi i tre punti $(0, 1)$, $(1, 0)$ e $(2, 4)$ e $\tau = 1/2$. Scrivi il programma @eq:linm-quantile-lp nella forma standard della @def:lpsx-standard-form, con la matrice, il termine noto e il costo. Poi usa il @thm:linm-quantile-lp per trovare la retta mediana dalle tre rette per due punti, e confronta la sua somma dei residui assoluti con quella della retta dei minimi quadrati.
:::

::: exercise exr:linm-irls-general {level=3}
Sia $\rho$ pari e derivabile, con $\rho(0) = 0$, e supponi che $g(u) = \rho(\sqrt u)$ sia concava su $[0, \infty)$ e che $w(r) = \rho'(r)/r$ sia positiva, con un limite finito $w(0)$ in 0. Sia $X$ di rango $p$. Dimostra che un passo di IRLS (@def:linm-irls) non aumenta $\sum_i \rho(y_i - x_i^{\mathsf T} \beta)$. Verifica che la condizione vale per la perdita di Huber, per $\rho(r) = \sqrt{1 + r^2} - 1$ e per $\rho(r) = \log(1 + r^2)$, e trova $w$ in ogni caso.
:::

::: exercise exr:linm-quantile-subgradient {level=3}
Sia $F_\tau$ come nell'@eq:linm-quantile-objective e sia $r = y - X\beta$. Usando i [[subgradient|sottogradienti]] del Capitolo 2 del libro C4, dimostra che $\beta$ minimizza $F_\tau$ se e solo se esistono numeri $a_i \in [0, 1]$ con $a_i = 1$ quando $r_i > 0$ e $a_i = 0$ quando $r_i < 0$ tali che $X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$. Deduci di nuovo @eq:linm-quantile-count quando $X$ ha una colonna di uni.
:::

::: exercise exr:linm-quantile-dual {level=3}
Ricava il duale @eq:linm-quantile-dual della forma standard dell'@eq:linm-quantile-lp dalla @def:lpsx-dual. Mostra che $a = d + (1 - \tau)\mathbf{1}$ soddisfa $0 \le a_i \le 1$ e $X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$. Poi sia $X = \mathbf{1}$ e siano i $y_i$ distinti, con $y_i$ di rango $R_i$ tra loro. Trova un $a_i(\tau)$ ottimo per ogni $\tau$ e mostra che $\int_0^1 a_i(\tau)\, d\tau = (R_i - 1/2)/n$.
:::

::: exercise exr:linm-bases-same {level=3}
Siano $B_{0,k}, \ldots, B_{K+k,k}$ le B-spline di grado $k$ su una sequenza di nodi con i nodi interni semplici $\xi_1, \ldots, \xi_K$ e gli estremi ripetuti $k + 1$ volte. Prendi come nota l'identità di Marsden [@marsden1970]: per ogni reale $y$ e ogni $x$ in $[a, b]$,
$$ (x - y)^k = \sum_{j} \psi_j(y)\, B_{j,k}(x) , \qquad \psi_j(y) = (t_{j+1} - y) \cdots (t_{j+k} - y) . $$
Dimostra che $1, x, \ldots, x^k$ e ciascun $(x - \xi_m)_+^k$ sono combinazioni delle B-spline. Per il secondo caso, separa la somma nelle B-spline per cui $\psi_j(\xi_m)$ è 0. Deduci che le B-spline sono linearmente indipendenti.
:::

::: exercise exr:linm-koenker {level=4 source=koenker1978}
Sia $\hat\beta(\tau; y, X)$ un punto di minimo di $F_\tau$. Mostra che i punti di minimo possono essere scelti in modo che:
1. $\hat\beta(\tau; \lambda y, X) = \lambda \hat\beta(\tau; y, X)$ per $\lambda > 0$;
2. $\hat\beta(\tau; -y, X) = -\hat\beta(1 - \tau; y, X)$;
3. $\hat\beta(\tau; y + X\gamma, X) = \hat\beta(\tau; y, X) + \gamma$ per ogni $\gamma \in \mathbb{R}^p$;
4. $\hat\beta(\tau; y, XA) = A^{-1} \hat\beta(\tau; y, X)$ per ogni matrice invertibile $p \times p$ $A$.

Poi supponi che $y_i = x_i^{\mathsf T} \beta + e_i$ con errori che non dipendono da $x_i$. Spiega perché le rette dei quantili di regressione della popolazione per diversi $\tau$ sono allora parallele, e cosa dicono le rette della @fig:linm-quantile su questo modello per le automobili.
:::

::: exercise exr:linm-huber {level=4 source=huber1964}
Siano $0 < \varepsilon < 1$ e $c > 0$ che soddisfano $\varepsilon/(1 - \varepsilon) = 2\varphi(c)/c - 2\Phi(-c)$, dove $\varphi$ e $\Phi$ sono la densità e la funzione di ripartizione normale standard. Sia $f_0(x) = (1 - \varepsilon)(2\pi)^{-1/2} e^{-\rho_c(x)}$. Mostra che $f_0$ è una densità e che $f_0 = (1 - \varepsilon)\varphi + \varepsilon h$ per una densità $h$. Mostra che lo stimatore di massima verosimiglianza di una locazione $\mu$ per la densità $f_0(x - \mu)$ è lo stimatore di Huber con soglia $c$. Calcola $\varepsilon$ per $c = 1.345$. Huber dimostrò che questa $f_0$ è il membro meno favorevole della famiglia normale contaminata.
:::

::: exercise exr:linm-poly-table {level=2 compute=true}
Calcola la RSS e le colonne del numero di condizionamento trasformato della tabella della @sec:linm-basis. Poi calcola i numeri di condizionamento grezzi in doppia precisione. Da quale grado in poi i tuoi valori divergono dalla tabella, e perché?
:::

::: exercise exr:linm-lean {level=2 lean=true}
In Lean con Mathlib, sia `K` un sottospazio di uno spazio interno reale `E` con una proiezione ortogonale. Enuncia e dimostra che per ogni `y` il residuo `y - K.starProjection y` appartiene a `Kᗮ` ed è ortogonale a ogni `w ∈ K`, il fatto della @sec:linm-opening. Trova il lemma di Mathlib che lo fornisce.
:::

::: lean exr:linm-lean
:::

::: exercise exr:linm-log-log {level=2 compute=true}
Adatta $\log y$ per minimi quadrati in $\log w$ e $\log \text{hp}$, con $w$ il peso in libbre, e solo in $\log w$. Riporta i coefficienti e $R^2$. Di che percentuale varia la percorrenza quando il peso aumenta dell'1 per cento?
:::

::: exercise exr:linm-model-year {level=2 compute=true}
Aggiungi l'anno del modello all'adattamento della percorrenza sul peso in 1000 libbre e sulla potenza in cavalli. Riporta i coefficienti e $R^2$, poi elimina la potenza e adatta di nuovo. Di quanto è migliorata la percorrenza a parità di peso per anno? Perché questo differisce dalla variazione della percorrenza media dal 1970 al 1982?
:::

::: exercise exr:linm-quantile-fuel-use {level=3 compute=true}
Adatta i quantili di regressione del consumo $100/y$ rispetto al peso in 1000 libbre per $\tau = 0.1$, $0.5$ e $0.9$. Riporta le rette, il numero di automobili sotto ciascuna e la distanza tra le rette 0.9 e 0.1 a 2000 e 5000 libbre. Confronta con la @fig:linm-quantile e spiega il cambiamento.
:::

## Approfondimenti

1. Il polinomio di grado 10 ha un $R^2$ più alto della spline cubica. Quale riporteresti, e perché?
2. Un collega elimina le cinque automobili con le distanze di Cook più grandi e rifà l'adattamento. Quando è una scelta onesta, e quando no?
3. Lo stimatore di Huber rinuncia al 5 per cento di efficienza nel modello normale. Quando è un buon prezzo?
4. Una rivista automobilistica vuole dire quali automobili sono «cattive per il loro peso». Dovrebbe usare la retta dei minimi quadrati, la retta di Huber o il quantile di regressione 0.1?
5. L'origine di un'automobile derivava dal suo nome, poiché il file non spiega i suoi codici. Quanto dovrebbe fidarsi un lettore di un risultato che dipende da un passaggio del genere?
