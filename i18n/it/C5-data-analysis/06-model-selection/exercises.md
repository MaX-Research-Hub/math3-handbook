---
title: Esercizi
source: content/C5-data-analysis/06-model-selection/exercises.md
source_hash: "3a322632"
translator: agent
reviewed_by: ""
---

::: exercise exr:msel-mean-model {level=1}
Un modello prevede ogni risposta con la media $\bar y$ delle $n$ risposte di addestramento. Dimostra che il suo errore di addestramento è $\frac{n-1}{n} s^2$, dove $s^2$ è la varianza campionaria. Se le risposte sono indipendenti con media $\mu$ e varianza $\tau^2$, dimostra che il suo errore di prova atteso è $\tau^2 (1 + 1/n)$.
:::

::: exercise exr:msel-df-ls {level=1}
Sia $X$ una matrice $n \times p$ di rango $p$, e sia $H = X(X^{\mathsf T} X)^{-1} X^{\mathsf T}$. Dimostra che $\operatorname{tr} H = p$, e quindi che i minimi quadrati con $p$ colonne hanno $p$ gradi di libertà. Qual è l'ottimismo della @prop:msel-smoother-optimism per $p = 3$, $n = 50$ e $\sigma^2 = 20$?
:::

::: exercise exr:msel-left-out {level=1}
Trova la probabilità che una data riga sia esclusa da un campione bootstrap di dimensione $n$. Valutala per $n = 50$, e trova il numero atteso delle 50 auto di addestramento che un loro campione bootstrap esclude.
:::

::: exercise exr:msel-bias-variance-random {level=2}
Dimostra il @thm:msel-bias-variance per un punto casuale. Sia $X^0$ indipendente dai dati di addestramento e da $\varepsilon^0$, e sia $Y^0 = f(X^0) + \varepsilon^0$. Dimostra che l'errore di prova atteso è $\sigma^2 + E\big[b(X^0)^2\big] + E\big[v(X^0)\big]$, dove $b(x)$ e $v(x)$ sono la distorsione e la varianza di $\hat f(x)$. Questa è la media sui 201 punti della @fig:msel-bias-variance quando $X^0$ è uniforme su di essi.
:::

::: exercise exr:msel-knn-weights {level=2}
Estendi la @prop:msel-knn-bias-variance all'adattamento pesato $\hat f(x_0) = \sum_{j \in N_k(x_0)} w_j y_j$ con pesi fissi $w_j \ge 0$ che sommano a 1. Dimostra che la sua varianza è $\sigma^2 \sum_j w_j^2$, e che tra tutti questi pesi la varianza è minima per $w_j = 1/k$.
:::

::: exercise exr:msel-correlated {level=2}
Dimostra la @prop:msel-smoother-optimism quando il rumore ha matrice di covarianza $\Sigma$ al posto di $\sigma^2 I$. Dimostra che $\omega = 2 \operatorname{tr}(S\Sigma)/n$. Cosa si ottiene per righe ripetute, dove due righe condividono lo stesso rumore?
:::

::: exercise exr:msel-distinct-once {level=2}
Questo esercizio estende la @prop:msel-bootstrap-distinct.

1. Dimostra che una data riga compare esattamente una volta in un campione bootstrap di dimensione $n$ con probabilità $(1 - 1/n)^{n-1}$, e che questa tende a $1/e$.
2. Dimostra che $(1 - 1/n)^n$ cresce con $n$, e quindi che la probabilità della @prop:msel-bootstrap-distinct decresce verso 0.632. Usa la disuguaglianza tra media aritmetica e media geometrica per gli $n + 1$ numeri $1, 1 - 1/n, \dots, 1 - 1/n$.
:::

::: exercise exr:msel-gcv-ls {level=2}
Dimostra che per i minimi quadrati con $p$ colonne, $\operatorname{GCV} = \frac{\operatorname{RSS}/n}{(1 - p/n)^2}$. Confrontalo per $p/n$ piccolo con $C_p$ dell'@eq:msel-cp, con $\hat\sigma^2 = \operatorname{RSS}/n$.
:::

::: exercise exr:msel-knn-shortcut {level=2}
Supponi che l'adattamento dei k primi vicini nel punto del disegno $x_i$ usi $x_i$ stesso e gli altri $k - 1$ punti più prossimi, senza parità. Dimostra che $S_{ii} = 1/k$ e che $(y_i - \hat y_i)/(1 - S_{ii})$ è uguale a $y_i - m_i$, dove $m_i$ è la media delle risposte negli altri $k - 1$ punti più prossimi. Quindi la scorciatoia dà il residuo leave-one-out dei $k-1$ primi vicini, non dei $k$ primi vicini. Il test `TestLOOShortcut` lo verifica per $k = 5$ su 50 punti simulati.
:::

::: exercise exr:msel-lean {level=2 lean=true}
Dimostra in Lean, con Mathlib, l'identità usata nella dimostrazione del @thm:msel-bias-variance.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.Ring

example (y c m : ℝ) :
    (y - c) ^ 2 = (y - m) ^ 2 + 2 * (y - m) * (m - c) + (m - c) ^ 2 := by
  sorry
```
:::

::: lean exr:msel-lean
:::

::: exercise exr:msel-ridge-cv {level=2 compute=true}
Per la regressione ridge dei 1199 vini di addestramento con i pesi $\lambda = 10^{k/20}$, $k = -40, \dots, 120$, e l'intercetta non penalizzata, calcola tre stime. Sono l'errore con validazione incrociata a 10 blocchi con i blocchi del seme 6, dove ogni blocco standardizza con le proprie righe di addestramento, l'errore leave-one-out con l'@alg:msel-loocv-smoother, e la GCV. Quale peso sceglie ciascuno, con quale $\operatorname{df}(\lambda)$, e quali sono gli errori di prova delle tre scelte?
:::

::: exercise exr:msel-cars-folds {level=2 compute=true}
Ripeti la validazione incrociata a 10 blocchi per i polinomi di grado da 1 a 12 sulle 50 auto di addestramento con i semi dei blocchi da 1 a 10. Quale grado sceglie ciascun seme? Che cosa dice questo sull'avere cinque auto per blocco?
:::

::: exercise exr:msel-stein {level=3}
Sia $y = \mu + \varepsilon$ con $\varepsilon \sim N(0, \sigma^2 I)$, e sia $\hat y = g(y)$, dove ogni $g_i$ è differenziabile con derivate parziali limitate.

1. Dimostra il lemma di Stein nella forma $\operatorname{Cov}(\hat y_i, y_i) = \sigma^2 E\big[\partial g_i / \partial y_i\big]$, per integrazione per parti in $y_i$.
2. Concludi dal @thm:msel-optimism che i gradi di libertà di $g$ sono $E \sum_i \partial g_i / \partial y_i$.
3. Sia $g_i(y) = S_\lambda(y_i)$ la soglia morbida, il lasso con $X = I$. Dimostra che i suoi gradi di libertà sono il numero atteso di coefficienti non nulli. La soglia morbida non è differenziabile in $\pm\lambda$, ma è lipschitziana, e il lemma si estende a essa.
:::

::: exercise exr:msel-cp-sigma {level=3}
Questo esercizio riguarda $\hat\sigma^2$ del @thm:msel-cp-unbiased.

1. Sia il modello più grande con $p$ colonne, e sia $\mathbf f$ nel suo spazio delle colonne. Dimostra che $\hat\sigma^2 = \operatorname{RSS}/(n - p)$ del modello più grande ha media $\sigma^2$, e quindi che il $C_p$ di ogni lisciatore lineare più piccolo è non distorto.
2. Se $\mathbf f$ non appartiene a tale spazio delle colonne, dimostra che $E\hat\sigma^2 > \sigma^2$. In quale direzione sbaglia $C_p$ in tal caso, e favorisce modelli più piccoli o più grandi?
:::

::: exercise exr:msel-sherman-morrison {level=3}
Dimostra il @thm:msel-smoother-loocv con un secondo metodo. Usa la formula di Sherman-Morrison $(A - x x^{\mathsf T})^{-1} = A^{-1} + \frac{A^{-1} x x^{\mathsf T} A^{-1}}{1 - x^{\mathsf T} A^{-1} x}$ per scrivere $\hat b_{-i} = A_{-i}^{-1}(X^{\mathsf T} y - y_i x_i)$ in termini di $\hat b$, e calcola $y_i - x_i^{\mathsf T} \hat b_{-i}$.
:::

::: exercise exr:msel-gcv-rotation {level=3}
Sia $S$ una matrice simmetrica di un lisciatore, con $S = U D U^{\mathsf T}$, $U$ ortogonale. Sia $F$ la matrice di Fourier unitaria $n \times n$, con elementi $F_{jk} = e^{2\pi \mathrm{i} jk/n}/\sqrt n$ per $j, k = 0, \dots, n-1$, e sia $W = F U^{\mathsf T}$.

1. Dimostra che $\tilde S = W S W^{*} = F D F^{*}$ è una matrice circolante, e quindi che tutti i suoi elementi diagonali sono uguali a $\operatorname{tr}(S)/n$.
2. Sia $\tilde y = W y$. Dimostra che $\lVert \tilde y - \tilde S \tilde y \rVert = \lVert y - S y \rVert$.
3. Applica la scorciatoia @eq:msel-loocv-shortcut a $\tilde y$ e $\tilde S$, con $\lvert \cdot \rvert^2$ al posto del quadrato, e dimostra che il risultato è la GCV [@golub1979].
:::

::: exercise exr:msel-aic {level=4 source=akaike1974}
Completa l'abbozzo dopo il @thm:msel-aic, come fece Akaike.

1. Con $\hat\theta - \theta_0 \approx (nI)^{-1} \nabla\ell(\theta_0)$, dimostra che $-2\ell(\theta_0) + 2\ell(\hat\theta) \approx n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$.
2. Dimostra che $T(\hat\theta) - T(\theta_0) \approx n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$, usando che il gradiente di $T$ si annulla in $\theta_0$ e che la sua hessiana è $2nI$.
3. Usa la legge limite della forma a più parametri del @thm:mle-asymptotic-normal nella @sec:mle-asymptotic per dimostrare che entrambe le differenze tendono in legge a $\chi^2_p$. Concludi con l'ipotesi sulle medie del @thm:msel-aic.
4. Quando $g$ non appartiene alla famiglia, dimostra che la penalizzazione diventa $2\operatorname{tr}(J^{-1} K)$, con $J$ l'hessiana media e $K$ la covarianza del punteggio di un'osservazione nel miglior $\theta$.
:::

::: exercise exr:msel-ambroise {level=4 source=ambroise2002}
Ambroise e McLachlan studiarono dati di espressione genica con poche decine di tessuti e migliaia di geni, dove i geni vengono selezionati per un classificatore.

1. Spiega, con la @fig:msel-pitfall, perché l'errore di una regola stimata dopo la selezione su tutti i tessuti può essere vicino a 0 anche per etichette indipendenti dai geni.
2. Proposero due rimedi: la selezione all'interno di ogni blocco della validazione incrociata, e il bootstrap .632+ dell'articolo di Efron e Tibshirani del 1997 [@efron1997], con selezione all'interno di ogni campione bootstrap. Descrivi entrambi come algoritmi, e indica quali righe ogni passo può usare.
3. Dimostra che per dati senza segnale e due classi bilanciate, il tasso di errore atteso di qualsiasi regola su una riga tenuta da parte è 1/2, qualunque cosa la regola faccia con le altre righe.
:::

## Approfondimenti

- Sia la prova sia la validazione incrociata hanno scelto il grado 2 per le auto, e l'AIC ha scelto il grado 7. Quale riferiresti, e cosa diresti degli altri?
- Un articolo riporta un classificatore con un errore di validazione incrociata del 3 per cento su 40 pazienti e 20000 geni. Quali domande porresti prima di crederci?
- La regola di un errore standard preferisce un modello più semplice. È una regola statistica o una questione di gusto?
