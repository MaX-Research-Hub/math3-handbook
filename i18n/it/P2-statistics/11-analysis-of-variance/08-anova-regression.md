---
title: L'ANOVA come regressione
source: content/P2-statistics/11-analysis-of-variance/08-anova-regression.md
source_hash: "d34a5fcd"
translator: agent
reviewed_by: ""
---

Il modello a una via è un [[linear-regression-model|modello lineare]] del Capitolo 10. Questo modo di vederlo spiega il test $F$ come confronto tra due modelli e tratta disegni che le formule delle sezioni precedenti non coprono.

## Colonne indicatrici

Metti in colonna le $N$ risposte in $\mathbf{Y}$. Per ogni gruppo $i$ sia $\mathbf{x}_i$ la [[indicator-regressor|colonna indicatrice]] con 1 nelle unità del gruppo $i$ e 0 altrove. Il modello $\mathbb{E}\mathbf{Y} = \sum_i \mu_i\mathbf{x}_i$ ha [[design-matrix|matrice del disegno]] $X = [\mathbf{x}_1 \cdots \mathbf{x}_k]$ di rango $k$. Le colonne sono ortogonali con $\mathbf{x}_i^{\mathsf T}\mathbf{x}_i = n_i$, quindi $X^{\mathsf T}X$ è diagonale e la [[least-squares-estimator|stima dei minimi quadrati]] di $\mu_i$ è $\overline{Y}_{i\cdot}$. I [[fitted-value|valori previsti]] sono le medie dei gruppi, la somma dei quadrati dei residui è $\operatorname{SSW}$ e $s^2 = \frac{\operatorname{SSW}}{N - k}$ è la stima della @prop:ols-rss-expectation.

I programmi spesso usano l'intercetta e $k - 1$ indicatori, con un gruppo come riferimento. Lo spazio delle colonne è lo stesso, quindi l'adattamento è lo stesso, ma ogni coefficiente è allora una differenza rispetto al gruppo di riferimento.

::: example ex:anova-lan-coding (I dati di Lan con un gruppo di riferimento)
Prendi A come riferimento: le colonne sono $\mathbf{1}$ e gli indicatori di B, C e D. I coefficienti dei minimi quadrati sono $21$, $4$, $1$ e $5$: la media di A e le differenze di B, C e D rispetto a questa. Ognuno ha errore standard $\sqrt{3 \cdot \frac25} = 1.10$ e le statistiche $t$ sono 3.65, 0.91 e 4.56 con 16 gradi di libertà. Queste sono tre delle sei coppie dell'@ex:anova-lan-pairs, senza correzione.
:::

## Modelli annidati

::: proposition prop:anova-nested-models (Il test F per modelli annidati)
Sia $\mathbf{Y} \sim \mathcal{N}(\boldsymbol\mu, \sigma^2 I_N)$ e siano $V_0 \subset V_1$ sottospazi di $\mathbb{R}^N$ di dimensioni $p_0 < p_1 < N$. Siano $\operatorname{RSS}_0$ e $\operatorname{RSS}_1$ le somme dei quadrati dei residui per i minimi quadrati in $V_0$ e $V_1$. Se $\boldsymbol\mu \in V_0$, allora
$$ F = \frac{(\operatorname{RSS}_0 - \operatorname{RSS}_1)/(p_1 - p_0)}{\operatorname{RSS}_1/(N - p_1)} \sim F(p_1 - p_0, N - p_1) . $$
:::

::: proof
Siano $P_0$ e $P_1$ le proiezioni ortogonali su $V_0$ e $V_1$, le [[hat-matrix|matrici cappello]] dei due adattamenti. Poiché $V_0 \subset V_1$, $P_1 - P_0$ è la proiezione ortogonale su $L = V_1 \cap V_0^{\perp}$, di dimensione $p_1 - p_0$. Per il teorema di Pitagora,
$$ \operatorname{RSS}_0 = \lVert(I - P_0)\mathbf{Y}\rVert^2 = \lVert(P_1 - P_0)\mathbf{Y}\rVert^2 + \lVert(I - P_1)\mathbf{Y}\rVert^2 = \lVert(P_1 - P_0)\mathbf{Y}\rVert^2 + \operatorname{RSS}_1 . $$
Sia $\mathbf{Z} = \frac{\mathbf{Y} - \boldsymbol\mu}{\sigma}$. Poiché $\boldsymbol\mu \in V_0 \subset V_1$, tutte e due le proiezioni mandano $\boldsymbol\mu$ in 0, quindi $\operatorname{RSS}_0 - \operatorname{RSS}_1 = \sigma^2\lVert(P_1 - P_0)\mathbf{Z}\rVert^2$ e $\operatorname{RSS}_1 = \sigma^2\lVert(I - P_1)\mathbf{Z}\rVert^2$. Gli spazi $L$ e $V_1^{\perp}$ sono ortogonali. Per il @thm:sdist-projection-chi-squared le due lunghezze al quadrato sono indipendenti, con leggi $\chi^2(p_1 - p_0)$ e $\chi^2(N - p_1)$, e $F$ ha la legge della @def:sdist-f.
:::

::: lean prop:anova-nested-models
:::

Per il modello a una via, $V_1$ è lo spazio generato dagli indicatori e $V_0$ è la retta di $\mathbf{1}$, che è il modello sotto $H_0$. Allora $\operatorname{RSS}_1 = \operatorname{SSW}$, $\operatorname{RSS}_0 = \operatorname{SST}$ e la statistica è l'$F$ del @thm:anova-f-null. La frazione $\frac{\operatorname{SSB}}{\operatorname{SST}}$ è l'$R^2$ della @prop:ols-r2-decomposition: per i dati di Lan, $\frac{85}{133} = 0.64$.

::: example ex:anova-minh-nested (L'interazione come confronto tra modelli)
Per il disegno $2 \times 3$ di Minh, il modello delle medie delle celle ha sei colonne indicatrici e $\operatorname{RSS}_1 = 12$ con $12 - 6 = 6$ gradi di libertà. Il modello additivo $\mu + \alpha_i + \beta_j$ ha matrice del disegno di rango $1 + 1 + 2 = 4$ e $\operatorname{RSS}_0 = 26$. Allora
$$ F = \frac{(26 - 12)/2}{12/6} = 3.5 , $$
l'$F$ dell'interazione dell'@ex:anova-minh. I test Go confrontano tutte e due le somme dei quadrati dei residui con un adattamento di regressione.
:::

Questo confronto non richiede un disegno bilanciato. Con celle di dimensioni diverse, il test di un fattore confronta il modello con il fattore e il modello senza. Il risultato può dipendere da quali altri termini sono presenti in tutti e due i modelli, come avverte il @pit:anova-unbalanced.

## Il ponte verso il Capitolo 12

Ogni test di questo capitolo confronta due modelli lineari annidati con errori normali. Il Capitolo 12 enuncia questo risultato per una qualsiasi ipotesi lineare $C\boldsymbol\beta = 0$. Trova la legge di $F$ quando l'ipotesi è falsa, una legge $F$ non centrale, e dimostra il teorema di Cochran che scompone una somma dei quadrati in parti indipendenti. A quel punto le curve di potenza della @fig:anova-power hanno una formula.

::: check chk:anova-regression
1. Un disegno a una via ha $k = 5$ gruppi e $N = 30$ unità. Trova $p_0$, $p_1$ e i gradi di libertà di $F$.
2. Con un'intercetta e $k - 1$ indicatori, cosa stima il coefficiente del gruppo 2?
3. Due modelli annidati danno $\operatorname{RSS}_0 = 50$ e $\operatorname{RSS}_1 = 40$ con $p_1 - p_0 = 2$ e $N - p_1 = 20$. Calcola $F$.
:::
