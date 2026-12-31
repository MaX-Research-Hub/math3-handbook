---
title: La fgm determina la legge
source: content/P1-probability/09-generating-functions-and-transforms/05-gf-uniqueness.md
source_hash: "ec0c6f19"
translator: agent
reviewed_by: ""
---

Una fgp fissa la legge di un conteggio, perché i suoi coefficienti sono le probabilità (@prop:gf-pgf-properties). Per una fgm non ci sono coefficienti da cui leggere le probabilità. La serie del @thm:mgf-moments dà solo i momenti. Eppure la fgm fissa la legge, se è finita in un intorno di 0.

::: theorem thm:mgf-uniqueness (Unicità della fgm)
Sia $h > 0$ e siano $X$ e $Y$ variabili aleatorie con $M_X(t) = M_Y(t) < \infty$ per ogni $t$ in $(-h, h)$. Allora $X$ e $Y$ hanno la stessa legge: $F_X = F_Y$.
:::

::: lean thm:mgf-uniqueness
:::

La dimostrazione richiede analisi complessa o la trasformata di Fourier, e si trova nel Capitolo 6 di P3. Per i conteggi segue dalla @prop:gf-pgf-properties: poni $s = e^t$, e le fgp coincidono sull'intervallo $(e^{-h}, e^h)$, che contiene $[e^{-h}, 1]$. Per variabili generali usiamo il teorema senza dimostrarlo in questo libro, e lo diciamo ogni volta.

Il teorema trasforma il @thm:mgf-sum-independent in un modo per trovare la legge di una somma. Calcola il prodotto delle fgm e riconosci il risultato in una tabella.

::: example ex:gf-mgf-uniqueness-apps (Esempio: somme di variabili esponenziali)
Siano $X_1, \ldots, X_r$ indipendenti con legge $\operatorname{Exp}(\lambda)$. La fgm della somma è $(\lambda / (\lambda - t))^r$ per $t < \lambda$, che è la fgm di $\operatorname{Gamma}(r, \lambda)$. Per il @thm:mgf-uniqueness, $X_1 + \cdots + X_r \sim \operatorname{Gamma}(r, \lambda)$. Allo stesso modo la somma di variabili indipendenti $\operatorname{Gamma}(\alpha, \lambda)$ e $\operatorname{Gamma}(\beta, \lambda)$ ha legge $\operatorname{Gamma}(\alpha + \beta, \lambda)$.
:::

L'@exr:gf-normal-sum usa lo stesso metodo con la @prop:mgf-normal, e mostra che una somma di variabili normali indipendenti è normale.

## I momenti non determinano la legge

Il @thm:mgf-moments e il @thm:mgf-uniqueness insieme dicono: se la fgm è finita in un intorno di 0, allora i momenti fissano la fgm, e la fgm fissa la legge. La condizione è necessaria. Esistono due leggi con gli stessi momenti di ogni ordine e densità diverse.

::: example ex:gf-lognormal (Esempio: due distribuzioni con gli stessi momenti)
Sia $Z \sim \mathcal{N}(0, 1)$ e $X = e^Z$. Allora $X$ ha densità $f(x) = \frac{1}{x \sqrt{2\pi}} e^{-(\log x)^2 / 2}$ per $x > 0$, per il @thm:density-transform. I suoi momenti sono $\mathbb{E}[X^n] = \mathbb{E}[e^{nZ}] = M_Z(n) = e^{n^2/2}$, tutti finiti. Sia
$$ g(x) = f(x) \big( 1 + \sin(2\pi \log x) \big) , \qquad x > 0 . $$
Allora $g \ge 0$. Dimostriamo che $\int_0^\infty x^n f(x) \sin(2\pi \log x) \, dx = 0$ per ogni $n = 0, 1, 2, \ldots$ Con $n = 0$ questo rende $g$ una densità, e per ogni $n$ dà a $g$ lo stesso momento $n$-esimo di $f$. Sostituisci $x = e^y$:
$$ \int_0^\infty x^n f(x) \sin(2\pi \log x) \, dx = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{ny - y^2/2} \sin(2\pi y) \, dy . $$
Scrivi $ny - y^2/2 = n^2/2 - (y - n)^2/2$ e sostituisci $y = n + u$. Poiché $\sin(2\pi (n + u)) = \sin(2\pi u)$ per un intero $n$, l'integrale vale $\frac{e^{n^2/2}}{\sqrt{2\pi}} \int e^{-u^2/2} \sin(2\pi u) \, du$. La funzione integranda è dispari in $u$, quindi l'integrale è 0.
:::

Le due densità $f$ e $g$ sono diverse, quindi le leggi sono diverse (@fig:gf-mgf-infinite). I momenti $e^{n^2/2}$ crescono così in fretta che la serie $\sum_n \mathbb{E}[X^n] t^n / n!$ diverge per ogni $t > 0$. Infatti $M_X(t) = \infty$ per ogni $t > 0$, perché $e^{tx}$ cresce più velocemente di quanto decresce $f(x)$.

::: figure fig:gf-mgf-infinite {fig=p1-mgf-infinite width=1}
Leggi senza fgm in un intorno di 0. (a) La funzione integranda $e^{tx} f(x)$ per $t = 0.5$. Per la densità normale standard è una gobba che racchiude un'area finita. Per la densità di Cauchy standard cresce senza limite per $x$ grande. (b) La densità log-normale $f$ e la densità $f(x)(1 + \sin(2\pi \log x))$. Hanno gli stessi momenti di ogni ordine.
:::

::: pitfall pit:gf-moments-law (Momenti uguali non implicano leggi uguali)
Due leggi con la stessa media e la stessa varianza sono in genere diverse, e anche momenti uguali di ogni ordine non fissano la legge, come mostra l'@ex:gf-lognormal. Per usare il @thm:mgf-uniqueness, verifica che una fgm sia finita su un intervallo $(-h, h)$. Per variabili limitate questo vale sempre, e i momenti fissano la legge.
:::

::: check chk:gf-uniqueness
1. $X$ e $Y$ sono indipendenti, $X \sim \operatorname{Poisson}(2)$, e $X + Y \sim \operatorname{Poisson}(5)$. Usa le fgm per determinare la legge di $Y$.
2. $X$ ha fgm $e^{2t + 8t^2}$. Indica la legge di $X$.
3. Perché l'@ex:gf-lognormal non contraddice il @thm:mgf-uniqueness?
:::
