---
title: Aliasing e accuratezza
source: content/C1-numerical-analysis/05-trigonometric-fft/02-tgi-aliasing.md
source_hash: "cae20389"
translator: agent
reviewed_by: ""
---

Nei vecchi film le ruote di una diligenza a volte sembrano girare lentamente all'indietro, perché tra due fotogrammi una ruota avanza quasi della distanza tra due raggi. I dati campionati mostrano lo stesso effetto. La @fig:tgi-aliasing mostra $\cos x$ e $\cos 9x$, che passano per gli stessi 8 punti.

::: figure fig:tgi-aliasing {fig=c1-tgi-aliasing width=0.95}
Le onde $\cos x$ (in nero) e $\cos 9x$ (in colore) su $[0, 2\pi]$. Negli 8 punti $x_j = 2\pi j/8$ (segnati con pallini) hanno gli stessi valori, poiché $e^{9ix_j} = e^{ix_j}$. I campioni non permettono di distinguere le due onde.
:::

Poiché $9 = 1 + 8$, si ha $e^{9ix_j} = e^{ix_j} \omega^{8j} = e^{ix_j}$. In generale l'onda di frequenza $k + mN$ ha negli $N$ punti gli stessi valori dell'onda di frequenza $k$. Così l'interpolante di $\cos 9x$ su 8 punti è $\cos x$: l'alta frequenza si è travestita da bassa. Questo è l'**alias**, e fa sì che $\tilde{c}_k$ raccolga tutti i coefficienti esatti le cui frequenze sono congruenti a $k$ modulo $N$.

## La formula dell'aliasing

::: theorem thm:tgi-aliasing (Formula dell'aliasing) {lean="none: Mathlib has Fourier series, but not their link with the discrete coefficients of the samples"}
Sia $f(x) = \sum_{k \in \mathbb{Z}} c_k e^{ikx}$ con $\sum_k \lvert c_k \rvert < \infty$, e siano $\tilde{c}_k$ i coefficienti discreti (@eq:tgi-coefficients) dei campioni su $N$ punti. Allora
$$ \tilde{c}_k = \sum_{m \in \mathbb{Z}} c_{k + mN} . $$ {#eq:tgi-aliasing}
L'interpolante trigonometrico $p$ di $f$ soddisfa
$$ \lVert f - p \rVert_\infty \le 2 \sum_{\lvert k \rvert \ge N/2} \lvert c_k \rvert . $$ {#eq:tgi-alias-bound}
:::

::: proof
La serie converge assolutamente, quindi si può cambiare l'ordine delle somme:
$$ \tilde{c}_k = \frac{1}{N} \sum_{j = 0}^{N - 1} \sum_{l \in \mathbb{Z}} c_l \, \omega^{jl} \omega^{-jk} = \sum_{l \in \mathbb{Z}} c_l \, \frac{1}{N} \sum_{j = 0}^{N - 1} \omega^{j(l - k)} . $$
La somma interna è una somma geometrica. Vale $N$ se $l \equiv k \pmod N$, e altrimenti $(\omega^{N(l - k)} - 1)/(\omega^{l - k} - 1) = 0$. Questo dà l'@eq:tgi-aliasing.

Per la stima, scrivi $f - p$ come serie nelle onde $e^{ilx}$ e segui ogni coefficiente esatto $c_l$. Considera prima $N = 2n + 1$ dispari. Se $\lvert l \rvert \le n$, allora $c_l$ compare in $f$ con l'onda $e^{ilx}$ e in $\tilde{c}_l$ con la stessa onda, e le due si cancellano. Se $\lvert l \rvert > n$, allora $c_l$ compare una volta in $f$ e una volta in $p$, dentro i $\tilde{c}_k$ con $k \equiv l$. Ogni onda ha modulo 1, quindi questi termini aggiungono al più $2 \lvert c_l \rvert$ a $\lvert f(x) - p(x) \rvert$. Per $N = 2n$ pari il ragionamento è lo stesso per $\lvert l \rvert < n$ e $\lvert l \rvert > n$. Un coefficiente con $l \equiv n \pmod N$ compare in $\tilde{c}_n$, e $p$ contiene $\tilde{c}_n \cos nx = \tilde{c}_n \cdot \frac{1}{2}(e^{inx} + e^{-inx})$, di modulo al più $\lvert \tilde{c}_n \rvert$. Quindi di nuovo $c_l$ aggiunge al più $2 \lvert c_l \rvert$. Tutti gli indici che aggiungono qualcosa hanno $\lvert l \rvert \ge N/2$.
:::

Quindi l'interpolante è buono quanto la coda della serie di Fourier, anche se richiede solo campioni e nessun integrale.

La @fig:tgi-coefficients mostra i coefficienti discreti per tre funzioni con $N = 64$. Più la funzione è regolare, più in fretta calano.

::: figure fig:tgi-coefficients {fig=c1-tgi-coefficients width=0.95}
I coefficienti discreti $\lvert \tilde{c}_k \rvert$ per $N = 64$ in funzione di $k = 0, \dots, 32$, in scala logaritmica: $e^{\sin x}$ (in nero), $1/(2 - \cos x)$ (in colore) e $\lvert \sin x \rvert$ (cerchi vuoti, solo $k$ pari). I coefficienti di $e^{\sin x}$ raggiungono il livello di arrotondamento vicino a $10^{-16}$ (linea tratteggiata) per $k = 14$, quelli di $1/(2 - \cos x)$ decrescono del fattore $2 - \sqrt{3} = 0.268$ a ogni passo e quelli di $\lvert \sin x \rvert$ decrescono come $k^{-2}$.
:::

Per $1/(2 - \cos x)$ i coefficienti esatti sono $c_k = (2 - \sqrt{3})^{\lvert k \rvert}/\sqrt{3}$, e per $\lvert \sin x \rvert$ sono $2/(\pi (1 - k^2))$ per $k$ pari. Quelli discreti differiscono da essi per le code sommate nell'@eq:tgi-aliasing.

## Convergenza geometrica

La velocità nella @fig:tgi-coefficients dipende da quanto lontano dall'asse reale la funzione resta analitica. La funzione $1/(2 - \cos z)$ ha i suoi poli più vicini dove $\cos z = 2$, cioè in $z = \pm i a$ con $a = \log(2 + \sqrt{3}) = 1.317$. I suoi coefficienti decrescono come $e^{-a \lvert k \rvert} = (2 - \sqrt{3})^{\lvert k \rvert}$.

::: theorem thm:tgi-geometric (Convergenza geometrica) {lean="none: the proof moves the path of the Fourier integral into the strip of analyticity, which Mathlib does not have for Fourier coefficients"}
Sia $f$ periodica di periodo $2\pi$ su $\mathbb{R}$, e si possa estendere a una funzione analitica nella striscia $\lvert \operatorname{Im} z \rvert < a$ con $\lvert f(z) \rvert \le M$ lì. Allora
$$ \lvert c_k \rvert \le M e^{-a \lvert k \rvert} \qquad (k \in \mathbb{Z}) , $$
e l'interpolante trigonometrico su $N$ punti soddisfa
$$ \lVert f - p \rVert_\infty \le \frac{4M \, e^{-aN/2}}{1 - e^{-a}} . $$ {#eq:tgi-geometric}
:::

::: proof
La stima su $c_k$ si ottiene spostando il cammino di integrazione nell'@eq:cip-fourier-coefficient dall'intervallo reale $[0, 2\pi]$ a una retta parallela nella striscia, per il teorema di Cauchy; i dettagli sono nell'@exr:tgi-strip. A questo punto si usa l'@eq:tgi-alias-bound: le due code $k \ge N/2$ e $k \le -N/2$ danno $\lVert f - p \rVert_\infty \le 4M \sum_{l \ge 0} e^{-a(N/2 + l)}$, che è l'@eq:tgi-geometric.
:::

Quindi per una funzione analitica periodica l'errore cala come $e^{-aN/2}$, cioè si divide per un fattore fisso per ogni coppia di punti aggiunta. La @fig:tgi-convergence confronta questo caso con una funzione che ha punti angolosi.

::: figure fig:tgi-convergence {fig=c1-tgi-convergence width=0.95}
L'errore massimo dell'interpolante trigonometrico su $N$ punti, $N = 4, 6, \dots, 64$, in scala logaritmica. Per $1/(2 - \cos x)$ (in colore) segue la retta tratteggiata $(2 - \sqrt{3})^{N/2} = e^{-aN/2}$ fino al livello di arrotondamento vicino a $10^{-15}$, raggiunto intorno a $N = 52$. Per $\lvert \sin x \rvert$ (in nero), con punti angolosi in $0$ e $\pi$, cala solo come $1/N$.
:::

La presenza di punti angolosi in $\lvert \sin x \rvert$ fa calare $c_k$ come $k^{-2}$, quindi la coda nell'@eq:tgi-alias-bound è dell'ordine di $1/N$.

## La regola dei trapezi per funzioni periodiche

Il coefficiente discreto di ordine zero è la media dei campioni, e $2\pi \tilde{c}_0$ è la [[trapezoidal-rule|regola dei trapezi]] per $\int_0^{2\pi} f \, dx = 2\pi c_0$. Per una funzione periodica i due estremi sono lo stesso punto, e ogni punto ha peso $h = 2\pi/N$. La formula dell'aliasing con $k = 0$ dà subito il suo errore.

::: proposition prop:tgi-trapezoid-periodic (La regola dei trapezi per funzioni periodiche) {lean="none: the proof needs the aliasing formula, which this library has not stated yet"}
Sia $T_N = \frac{2\pi}{N} \sum_{j = 0}^{N - 1} f(x_j)$. Sotto l'ipotesi del @thm:tgi-aliasing,
$$ T_N - \int_0^{2\pi} f(x) \, dx = 2\pi \sum_{m \ne 0} c_{mN} . $$
Sotto l'ipotesi del @thm:tgi-geometric, $\bigl\lvert T_N - \int_0^{2\pi} f \, dx \bigr\rvert \le 4\pi M/(e^{aN} - 1)$.
:::

::: proof
$T_N = 2\pi \tilde{c}_0 = 2\pi \sum_m c_{mN}$ per l'@eq:tgi-aliasing, e il termine $m = 0$ è l'integrale. Con $\lvert c_{mN} \rvert \le M e^{-a \lvert m \rvert N}$ l'errore è al più $4\pi M \sum_{m \ge 1} e^{-amN} = 4\pi M/(e^{aN} - 1)$.
:::

Confronta con il @thm:trapezoidal-error, che dà $O(h^2)$ su un intervallo. Per $\int_0^{2\pi} dx/(2 - \cos x) = 2\pi/\sqrt{3}$ gli errori con $N = 4, 8, 16$ sono $3.8 \cdot 10^{-2}$, $1.9 \cdot 10^{-4}$ e $5.1 \cdot 10^{-9}$, e a $N = 32$ resta solo l'errore di arrotondamento. Il termine in $h^2$ su un intervallo deriva dalle derivate agli estremi, e per una funzione periodica si annulla. Trefethen e Weideman [@trefethen2014] esaminano questo risultato e i suoi molti usi; il Capitolo 6 ci ritorna con la formula di Eulero-Maclaurin.

::: pitfall pit:tgi-not-periodic
La velocità geometrica richiede una funzione periodica insieme alle sue derivate. Se $f$ è regolare su $[0, 2\pi]$ ma $f(0) \ne f(2\pi)$, il suo prolungamento periodico presenta un salto, i coefficienti decrescono solo come $1/k$ e l'interpolante supera i valori di $f$ vicino al salto per ogni $N$. In tal caso usa i punti di Chebyshev come nella @sec:tgi-chebyshev.
:::

::: check chk:tgi-aliasing
1. Con $N = 8$ punti, quali frequenze in $\{-20, \dots, 20\}$ hanno gli stessi campioni di $k = 3$?
2. Usa l'@eq:tgi-aliasing per trovare i coefficienti discreti di $\cos 9x$ su 8 punti.
3. Per $e^{\sin x}$ la regola dei trapezi con $N = 8$ ha errore $1.3 \cdot 10^{-6}$. Quanto vale all'incirca per $N = 12$, se i coefficienti decrescono come $1/(2^{k} k!)$?
:::
