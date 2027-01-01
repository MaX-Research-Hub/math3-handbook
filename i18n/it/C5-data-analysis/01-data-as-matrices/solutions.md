---
title: Soluzioni
source: content/C5-data-analysis/01-data-as-matrices/solutions.md
source_hash: "e226cd8c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dmx-opening
1. $n = 342$ e $p = 4$. L'elemento $x_{23}$ è la lunghezza della pinna del secondo uccello della matrice, 186 mm.
2. La colonna $j$ di $X_c$ somma a $\sum_i x_{ij} - n \bar{x}_j = 0$, per la definizione di $\bar{x}_j$.
3. In grammi quadrati, g², perché è una media di scarti al quadrato di masse.
:::

::: answer chk:dmx-variables
1. Con le colonne a, b, c, le righe sono $(1, 0, 0)$, $(0, 1, 0)$, $(1, 0, 0)$, $(0, 0, 1)$, $(0, 1, 0)$.
2. Le tre colonne delle isole hanno come somma la colonna dell'intercetta, quindi la matrice del disegno ha colonne dipendenti e $X^{\mathsf T} X$ è singolare (@prop:dmx-one-hot-rank).
3. Numerica se ci si aspetta una tendenza costante nel corso dei mesi; ordinale se conta solo l'ordine; categorica se i mesi fungono da stagioni, poiché dicembre è allora tanto vicino a gennaio quanto a novembre.
:::

::: answer chk:dmx-scaling
1. $(2 - 10)/4 = -2$ e $(16 - 10)/4 = 1.5$.
2. I suoi elementi diagonali sono $s_{jj}/(s_j s_j) = 1$.
3. La riga e la colonna 3 di $S$ sono divise per 10, e $s_{33}$ per 100. $R$ non cambia, per la @prop:dmx-correlation-scaling. La prima direzione principale di $S$ cambia.
:::

::: answer chk:dmx-distances
1. $x - y = (-1, 2, 1)$, quindi la distanza euclidea è $\sqrt 6$ e la distanza di Manhattan è 4. Il coseno è $4/(3\sqrt 5) \approx 0.596$.
2. $\sqrt{2^2/4 + 3^2/9} = \sqrt 2$.
3. $d_{12} = g_1 + g_2 - 2 g_{12} = 2$.
:::

::: answer chk:dmx-missing
1. MNAR: la probabilità di un buco dipende dal reddito mancante.
2. Prima: media 4 e varianza $8/2 = 4$. Dopo aver inserito due valori pari a 4: gli scarti al quadrato sommano ancora a 8, quindi la varianza è $8/4 = 2 = \frac{2}{4} \cdot 4$.
3. Nel caso MAR i buchi dipendono dai valori osservati, quindi le righe complete sovrarappresentano alcuni valori di quelle colonne. In Auto MPG le auto leggere non hanno i cavalli, quindi le auto complete sono in media più pesanti.
:::

::: answer chk:dmx-dimension
1. $\pi/4 \approx 0.785$.
2. $\xi - \xi'$ ha media 0 e varianza $\sigma^2 + \sigma^2$, e la media del suo quadrato è la sua varianza.
3. No. Le coordinate non sono indipendenti e tutte le distanze sono $10 \lvert \xi - \xi' \rvert$, quindi il rapporto si comporta come in dimensione 1.
:::

::: answer chk:dmx-plots
1. $6 \cdot 5/2 = 15$.
2. Ogni asse è scalato al proprio intervallo, quindi il valore $t$ di una colonna diventa $1 - t$ sull'asse successivo. Tutte le linee si incrociano in un punto a metà tra gli assi.
3. Sì. Metti una nuvola vicino a ogni vertice di $\{-1, 1\}^3$, un gruppo ai vertici con $x y z = 1$ e l'altro ai vertici con $x y z = -1$. Ogni piano coordinato mostra entrambi i gruppi in tutti e quattro i vertici del quadrato, e nello spazio ogni vertice di un gruppo è a distanza almeno 2 dall'altro gruppo.
:::

## Soluzioni

::: solution exr:dmx-encode-three
Con le colonne rosso, verde, blu, le righe di $E$ sono $(1, 0, 0)$, $(0, 1, 0)$, $(0, 0, 1)$, $(0, 1, 0)$, $(1, 0, 0)$, $(1, 0, 0)$. La matrice del disegno richiede l'intercetta e due indicatrici, 3 colonne. $[\mathbf{1} \ E]$ ha rango 3, per la @prop:dmx-one-hot-rank.
:::

::: solution exr:dmx-mahalanobis-2x2
$\det S = 8$ e $S^{-1} = \frac18 \begin{bmatrix} 3 & -2 \\ -2 & 4 \end{bmatrix}$. Allora $x^{\mathsf T} S^{-1} x = \frac18 (12 - 8 + 4) = 1$, quindi $d_M(x, y) = 1$, contro $\lVert x \rVert_2 = \sqrt 5 \approx 2.24$. Gli autovalori di $S$ sono $(7 \pm \sqrt{17})/2$, circa 5.56 e 1.44. Il vettore $x$ è quasi allineato all'autovettore di 5.56, la direzione in cui i dati si disperdono di più, quindi un passo di questa lunghezza non è insolito.
:::

::: solution exr:dmx-rescaled-copy
Le colonne centrate soddisfano $v_c = a u_c$, quindi $s_{uv} = a s_u^2$ e $s_v = \lvert a \rvert s_u$. Allora $r = a s_u^2/(s_u \cdot \lvert a \rvert s_u) = a/\lvert a \rvert$.
:::

::: solution exr:dmx-one-hot-rank
Sia $c_j \ge 1$ il numero di elementi al livello $j$. Allora $E^{\mathsf T} E = \operatorname{diag}(c)$, poiché due colonne diverse di $E$ non hanno mai un 1 nella stessa riga. Questa matrice è invertibile, quindi $E$ ha rango $k$. La matrice di Gram di $[\mathbf{1} \ E]$ è $\begin{bmatrix} n & c^{\mathsf T} \\ c & \operatorname{diag}(c) \end{bmatrix}$, e la sua prima riga è la somma delle altre perché $\sum_j c_j = n$. Quindi ha rango $k$, e una matrice ha lo stesso rango della sua matrice di Gram.

Per due variabili, $\mathbf{1} = E \mathbf{1}$, quindi $[\mathbf{1} \ E \ F]$ e $[E \ F]$ hanno lo stesso rango. Sia $E a + F b = 0$. La riga di un elemento con livelli $(i, j)$ dà $a_i + b_j = 0$. Tutte le coppie si presentano, quindi $a_i = -b_j$ per ogni $i$ e $j$, e $a = \alpha \mathbf{1}$, $b = -\alpha \mathbf{1}$. Il nucleo di $[E \ F]$ ha dimensione 1, quindi il rango è $k + l - 1$.
:::

::: solution exr:dmx-mahalanobis-invariance
Le righe soddisfano $y_i - \bar{y} = A(x_i - \bar{x})$, quindi $S_Y = A S_X A^{\mathsf T} = A L_X L_X^{\mathsf T} A^{\mathsf T}$. Allora
$$ Q Q^{\mathsf T} = L_Y^{-1} A L_X L_X^{\mathsf T} A^{\mathsf T} L_Y^{-\mathsf T} = L_Y^{-1} S_Y L_Y^{-\mathsf T} = I . $$
Per $x, x'$, la differenza delle immagini è $A(x - x')$, e $L_Y^{-1} A (x - x') = Q L_X^{-1}(x - x')$. Per la @prop:dmx-whitening e l'ortogonalità di $Q$,
$$ d_{M,Y}(A x + b, A x' + b) = \lVert Q L_X^{-1}(x - x') \rVert_2 = \lVert L_X^{-1}(x - x') \rVert_2 = d_{M,X}(x, x') . $$
:::

::: solution exr:dmx-gram-distance
$X^{\mathsf T} e_i = x_i$, quindi $(e_i - e_j)^{\mathsf T} X X^{\mathsf T} (e_i - e_j) = \lVert x_i - x_j \rVert_2^2 = d_{ij}$. Sviluppando il primo membro ottieni $g_{ii} + g_{jj} - 2 g_{ij}$.

$J \mathbf{1} = \mathbf{1} - \frac1n \mathbf{1} (\mathbf{1}^{\mathsf T} \mathbf{1}) = 0$, e $J$ è simmetrica, quindi $\mathbf{1}^{\mathsf T} J = 0$. Allora $J g \mathbf{1}^{\mathsf T} J = 0$ e $J \mathbf{1} g^{\mathsf T} J = 0$, quindi $J D J = -2 J G J$. Infine $J X = X - \mathbf{1} \bar{x}^{\mathsf T} = X_c$, quindi $J G J = J X (J X)^{\mathsf T} = X_c X_c^{\mathsf T}$.
:::

::: solution exr:dmx-mean-imputation
Sia $\Delta = \bar{x}_m - c$. La colonna completata ha media $\mu = (m \bar{x}_m + (n - m) c)/n$, quindi $\bar{x}_m - \mu = (n - m)\Delta/n$ e $c - \mu = -m \Delta/n$. I valori osservati danno $\sum_{i \le m}(x_i - \mu)^2 = (m - 1) s_m^2 + m (\bar{x}_m - \mu)^2$. Aggiungendo gli $n - m$ valori inseriti,
$$ (m - 1) s_m^2 + \frac{m (n - m)^2 + (n - m) m^2}{n^2} \Delta^2 = (m - 1) s_m^2 + \frac{m (n - m)}{n} \Delta^2 . $$
Il valore minimo è in $c = \bar{x}_m$, l'imputazione della media.
:::

::: solution exr:dmx-distance-concentration
La dimostrazione del @thm:dmx-distance-concentration limita la probabilità dell'evento sfavorevole con $n_d \tau^2/(d \delta^2)$, che tende a 0 per $n_d/d \to 0$. Se $a \le \xi \le b$, allora $0 \le y_k \le (b - a)^2$, e la disuguaglianza di Hoeffding dà
$$ P\Big( \Big\lvert \frac1d \sum_k y_k - 2\sigma^2 \Big\rvert \ge \delta \Big) \le 2 \exp\Big( -\frac{2 d \delta^2}{(b - a)^4} \Big) . $$
La disuguaglianza di Boole su $n_d$ punti dà $2 \exp(\log n_d - 2 d \delta^2/(b - a)^4)$, che tende a 0 per $\log(n_d)/d \to 0$.
:::

::: solution exr:dmx-whitening
La media dei $w_i$ è $L^{-1}(\frac1n \sum_i x_i - \bar{x}) = 0$. La loro covarianza è
$$ \frac{1}{n - 1} \sum_i L^{-1} (x_i - \bar{x})(x_i - \bar{x})^{\mathsf T} L^{-\mathsf T} = L^{-1} S L^{-\mathsf T} = L^{-1} L L^{\mathsf T} L^{-\mathsf T} = I . $$
Poiché $w_i - w_j = L^{-1}(x_i - x_j)$, ottieni $\lVert w_i - w_j \rVert_2^2 = (x_i - x_j)^{\mathsf T} L^{-\mathsf T} L^{-1} (x_i - x_j) = (x_i - x_j)^{\mathsf T} S^{-1} (x_i - x_j)$. Una matrice ortogonale $Q$ mantiene la media a 0, trasforma la covarianza $I$ in $Q I Q^{\mathsf T} = I$ e preserva le lunghezze.

Sia $P = \Lambda^{-1/2} V^{\mathsf T}$, così che $P S P^{\mathsf T} = \Lambda^{-1/2} \Lambda \Lambda^{-1/2} = I$. Poni $Q = P L$. Allora $Q Q^{\mathsf T} = P L L^{\mathsf T} P^{\mathsf T} = P S P^{\mathsf T} = I$, e $P(x_i - \bar{x}) = Q L^{-1}(x_i - \bar{x}) = Q w_i$.
:::

::: solution exr:dmx-ball-volume
La fetta della palla unitaria a $(x_1, x_2)$ fissato con $r^2 = x_1^2 + x_2^2 \le 1$ è una palla in $\mathbb{R}^{d-2}$ di raggio $\sqrt{1 - r^2}$, con volume $V_{d-2}(1 - r^2)^{(d-2)/2}$. In coordinate polari,
$$ V_d = V_{d-2} \int_0^{2\pi} \!\! \int_0^1 (1 - r^2)^{(d-2)/2} \, r \, dr \, d\theta = V_{d-2} \cdot 2\pi \cdot \frac1d . $$
La formula dà $V_d / V_{d-2} = \pi \, \Gamma(d/2)/\Gamma(d/2 + 1) = 2\pi/d$, lo stesso rapporto. Vale per $d = 1$, poiché $\pi^{1/2}/\Gamma(3/2) = 2$, e per $d = 2$, poiché $\pi/\Gamma(2) = \pi$. L'induzione a passi di 2 lo dimostra per ogni $d$.

La formula di Stirling dà $\Gamma(d/2 + 1) \ge (d/(2e))^{d/2}$ per $d$ grande, quindi $V_d \le (2\pi e/d)^{d/2} \to 0$ e $V_d/2^d \le (\pi e/(2d))^{d/2} \to 0$. Per la decrescita, sia $f_d = V_d/2^d$. Poiché $\log \Gamma$ è convessa, $\Gamma(x + \frac12) \le \Gamma(x)^{1/2} \Gamma(x + 1)^{1/2} = \Gamma(x + 1) x^{-1/2}$. Con $x = d/2$ questo dà $f_d / f_{d-1} = \frac{\sqrt\pi}{2} \Gamma(\frac{d+1}{2})/\Gamma(\frac d2 + 1) \le \sqrt{\pi/(2d)} < 1$ per $d \ge 2$.
:::

::: solution exr:dmx-star
I triangoli sono di due tipi. Per il centro e due foglie i lati sono 1, 1 e 2, e $2 \le 1 + 1$. Per tre foglie i lati sono 2, 2 e 2. Quindi la disuguaglianza triangolare è soddisfatta.

Supponi che i punti $c, a_1, a_2, a_3$ in $\mathbb{R}^k$ abbiano queste distanze. Allora $\lVert a_1 - a_2 \rVert = 2 = \lVert a_1 - c \rVert + \lVert c - a_2 \rVert$. L'uguaglianza nella disuguaglianza triangolare della norma euclidea vale solo quando $a_1 - c$ e $c - a_2$ puntano nella stessa direzione. Quindi $c$ giace sul segmento da $a_1$ ad $a_2$ a distanza 1 da entrambi, e $c = \frac12(a_1 + a_2)$. Allo stesso modo $c = \frac12(a_1 + a_3)$. Quindi $a_2 = a_3$, contro $\lVert a_2 - a_3 \rVert = 2$.
:::

::: hint exr:dmx-schoenberg
Per una direzione usa l'@exr:dmx-gram-distance. Per l'altra, fattorizza $-\frac12 J D J = Y Y^{\mathsf T}$ con $Y \in \mathbb{R}^{n \times k}$, e dimostra che le righe di $Y$ hanno le distanze al quadrato $d_{ij}$, usando $d_{ii} = 0$.
:::

::: hint exr:dmx-rubin
Scrivi la densità congiunta come $f(X_{\mathrm{obs}}, X_{\mathrm{mis}} \mid \theta) \, g(R \mid X_{\mathrm{obs}}, X_{\mathrm{mis}}, \phi)$ e integra su $X_{\mathrm{mis}}$. Nel caso MAR il fattore $g$ esce dall'integrale. Per MNAR, supponi che un valore manchi esattamente quando supera una soglia.
:::

::: solution exr:dmx-compute-shares
Carica i pinguini da `examples/C5/dataset` e mantieni i 342 uccelli completi. Chiama `Shares` e `FirstDirection` di `examples/C5/describe` sulla covarianza di ciascuna versione dei dati. Le versioni sono $X$, $X$ con la colonna della massa divisa per 1000, e l'output di `Standardize`. Il test `TestFirstDirections` verifica i numeri seguenti.

| dati | quote in percentuale | prima direzione |
| --- | --- | --- |
| grezzi | 99.989, 0.008, 0.0025, 0.0004 | $(0.004, -0.001, 0.015, 1.000)$ |
| massa in kg | 91.97, 6.94, 1.02, 0.07 | $(0.265, -0.078, 0.960, 0.048)$ |
| standardizzati | 68.84, 19.31, 9.13, 2.71 | $(0.455, -0.400, 0.576, 0.548)$ |

In grammi la massa ha la varianza di gran lunga maggiore, e la prima direzione è l'asse della massa. In chilogrammi la pinna ha la varianza maggiore, 197.7 mm², e prende il suo posto. Dopo la standardizzazione tutte le variabili contano, e la prima direzione è la dimensione dell'uccello.
:::

::: solution exr:dmx-lean
Per matrici reali il trasposto coniugato $X^{\mathsf H}$ coincide con il trasposto, e `simpa` esegue questa riscrittura. Il lemma richiede i numeri reali come anello ordinato con involuzione, e il secondo import fornisce questa istanza.

```lean
import Mathlib.LinearAlgebra.Matrix.PosDef
import Mathlib.Algebra.Order.Star.Real

open Matrix

example {n p : ℕ} (X : Matrix (Fin n) (Fin p) ℝ) : (Xᵀ * X).PosSemidef := by
  simpa using Matrix.posSemidef_conjTranspose_mul_self X
```
:::

::: solution exr:dmx-iris-correlation
La correlazione più alta è tra la lunghezza del petalo e la larghezza del petalo, 0.963, seguita dalla lunghezza del sepalo e la lunghezza del petalo, 0.872. All'interno delle specie la correlazione del petalo è 0.332 per setosa, 0.787 per versicolor e 0.322 per virginica. Gran parte della correlazione complessiva deriva dalle differenze tra le specie: fiori piccoli di setosa contro fiori grandi di virginica.
:::

::: solution exr:dmx-penguin-mahalanobis
Gli uccelli più lontani sono questi.

| specie | uccelli | $d_M$ massimo | becco, profondità, pinna, massa |
| --- | --- | --- | --- |
| Adelie | 151 | 3.92 | 34.6, 21.1, 198, 4400 |
| Chinstrap | 68 | 5.06 | 58.0, 17.8, 181, 3700 |
| Gentoo | 123 | 4.16 | 44.4, 17.3, 219, 5250 |

L'uccello Chinstrap ha il becco più lungo della sua specie, 58.0 mm, e una pinna di 181 mm, vicino al più corto. Nella sua specie queste due colonne hanno correlazione 0.47, quindi la coppia è rara, anche se nessuno dei due valori sia impossibile. Solo le note in campo potrebbero dire se si tratta di un errore, e la distanza di Mahalanobis ci indica quale uccello controllare.
:::

::: solution exr:dmx-digits-ratio
Tre campioni casuali per ogni $d$ danno queste mediane.

| $d$ | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- |
| rapporto mediano | 5.06 a 5.09 | 4.49 a 4.51 | 4.03 a 4.08 | 3.70 a 3.73 |

Il più piccolo $d$ è 10. In questo senso le immagini delle cifre hanno la dispersione delle distanze di circa 10 coordinate indipendenti, non 64. I loro pixel sono fortemente dipendenti, e le immagini giacciono vicino a un insieme di dimensione bassa. Quindi i primi vicini funzionano ancora su di esse. Con 64 coordinate indipendenti la mediana è vicina a 1.61, e il rapporto tende a 1 come prevede il @thm:dmx-distance-concentration.
:::
