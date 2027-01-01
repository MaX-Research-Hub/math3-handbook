---
title: Le regioni dei metodi a più passi
source: content/C1-numerical-analysis/12-stiffness/03-stf-multistep-regions.md
source_hash: "18900f76"
translator: agent
reviewed_by: ""
---

Un metodo lineare a più passi @eq:lmm-method applicato all'equazione di prova @eq:stf-test diventa un'equazione alle differenze lineare. Con $f_{n + j} = \lambda y_{n + j}$ e $z = h \lambda$,
$$ \sum_{j = 0}^{k} (\alpha_j - z \beta_j) \, y_{n + j} = 0 , $$ {#eq:stf-lmm-test}
il cui polinomio caratteristico è il polinomio di stabilità $\rho(\zeta) - z \sigma(\zeta)$. Per il @thm:lmm-difference-equation tutte le sue soluzioni sono limitate esattamente quando questo polinomio soddisfa la condizione sulle radici, che è la definizione di $\mathcal{S}$ nella @def:stf-region. Per $z = 0$ si ha la condizione sulle radici di $\rho$, quindi $0 \in \mathcal{S}$ esattamente quando il metodo è zero-stabile. In tutto questo capitolo supponiamo che $\rho$ e $\sigma$ non abbiano radici comuni; un fattore comune aggiungerebbe soltanto una radice che non dipende da $z$.

Per $z$ piccolo una radice del polinomio di stabilità segue la soluzione esatta. Se il metodo ha ordine $p$, allora $\rho(e^{z}) - z \sigma(e^{z}) = O(z^{p + 1})$ per il @thm:lmm-order-conditions con $h = z$ e $y = e^{t}$. Poiché la radice 1 di $\rho$ è semplice per un metodo consistente e zero-stabile, il teorema della funzione implicita fornisce una radice $\zeta_1(z) = e^{z} + O(z^{p + 1})$, la radice principale. Le altre $k - 1$ radici partono dalle altre radici di $\rho$ e sono le radici parassite. Un metodo a più passi fallisce sui problemi rigidi quando una radice parassita esce dal disco, oppure quando ne esce la radice principale.

## Il luogo di frontiera

Se $z$ appartiene al bordo di $\mathcal{S}$, allora una qualche radice di $\rho - z \sigma$ sta sulla circonferenza goniometrica, diciamo $\zeta = e^{i \theta}$. Allora $\rho(e^{i \theta}) = z \sigma(e^{i \theta})$ e $\sigma(e^{i \theta}) \ne 0$, altrimenti $\rho$ e $\sigma$ avrebbero la radice comune $e^{i \theta}$. Quindi $z$ appartiene alla curva chiusa
$$ \Gamma = \Big\{ \frac{\rho(e^{i \theta})}{\sigma(e^{i \theta})} : 0 \le \theta \le 2 \pi \Big\} , $$ {#eq:stf-locus}
il **luogo di frontiera** del metodo. La curva divide il piano in pezzi connessi e su ogni pezzo il numero di radici dentro il disco non cambia.

::: proposition prop:stf-boundary-locus (Il luogo di frontiera) {lean="none: the proof needs the connected components of the complement of a curve and a count of the roots of a polynomial on each component, and it is long"}
Sia $G$ una componente connessa di $\mathbb{C} \setminus \Gamma$ e sia $z_\infty = \alpha_k/\beta_k$ quando $\beta_k \ne 0$. Allora ogni punto di $G$ diverso da $z_\infty$ appartiene a $\mathcal{S}$, oppure nessun punto di $G$ vi appartiene. Quindi il bordo di $\mathcal{S}$ è contenuto in $\Gamma$.
:::

::: proof
Per $z \in G$ il polinomio $\pi_z(\zeta) = \rho(\zeta) - z \sigma(\zeta)$ non ha radici sulla circonferenza $\lvert \zeta \rvert = 1$, poiché una tale radice porrebbe $z$ su $\Gamma$. Per il principio dell'argomento il numero di radici di $\pi_z$ nel disco aperto, contate con molteplicità, è
$$ N(z) = \frac{1}{2 \pi i} \oint_{\lvert \zeta \rvert = 1} \frac{\rho'(\zeta) - z \sigma'(\zeta)}{\rho(\zeta) - z \sigma(\zeta)} \, d\zeta . $$
La funzione integranda è continua in $z$ e $\zeta$, con $z$ in $G$ e $\zeta$ sulla circonferenza, quindi $N$ è continuo su $G$. Assume valori interi, quindi è costante sull'insieme connesso $G$. Per $z \ne z_\infty$ il polinomio $\pi_z$ ha grado $k$ e, poiché nessuna radice sta sulla circonferenza, $z \in \mathcal{S}$ se e solo se tutte le $k$ radici stanno nel disco aperto, cioè $N(z) = k$. Questo vale per tutti questi $z \in G$ oppure per nessuno.
:::

Quindi la regione si determina in due passi: si disegna $\Gamma$ e poi si verifica un punto in ogni pezzo. Il programma calcola i punti del luogo.

```go file=examples/C1/stiff/stiff.go region=boundary-locus
zs := make([]complex128, n+1)
for m := range zs {
    zeta := cmplx.Exp(complex(0, 2*math.Pi*float64(m)/float64(n)))
    rho, sigma, pw := complex(0, 0), complex(0, 0), complex(1, 0)
    for j := range alpha {
        rho += complex(alpha[j], 0) * pw
        sigma += complex(beta[j], 0) * pw
        pw *= zeta
    }
    zs[m] = rho / sigma
}
return zs
```

La @fig:stf-boundary-locus mostra i passi per il metodo di Adams-Bashforth d'ordine 2, con $\rho(\zeta) = \zeta^{2} - \zeta$ e $\sigma(\zeta) = \frac{1}{2} (3 \zeta - 1)$. Il punto $\zeta = 1$ va in $z = 0$ e $\zeta = -1$ va in $z = 2/(-2) = -1$. Il luogo è una curva chiusa che passa per questi due punti. Per $z = -\frac{1}{2}$, dentro la curva, $\pi_z(\zeta) = \zeta^{2} - \frac{1}{4} \zeta - \frac{1}{4}$ ha le radici $0.640$ e $-0.390$, entrambe nel disco. Quindi $\mathcal{S}$ è l'interno della curva e sull'asse reale è $[-1, 0]$.

::: figure fig:stf-boundary-locus {fig=c1-stf-boundary-locus width=0.95}
Il luogo di frontiera di AB2. (a) La circonferenza goniometrica con i punti $\zeta = e^{i \theta}$ per $\theta = k \pi/3$. (b) Le loro immagini $z = \rho(\zeta)/\sigma(\zeta)$, con le stesse etichette; la curva passa per 0 e $-1$ e l'interno ombreggiato è $\mathcal{S}$.
:::

## Metodi di Adams e BDF

La @fig:stf-adams-regions mostra le regioni dei metodi di Adams del Capitolo 11. I metodi espliciti hanno regioni piccole, che si restringono al crescere dell'ordine: sull'asse reale terminano in $-2$, $-1$, $-\frac{6}{11}$ e $-0.3$ per AB1-AB4. La regione di AB3 arriva persino nel semipiano destro, fino a $\operatorname{Re} z = 0.1$. I metodi impliciti hanno regioni più grandi, che terminano in $-6$, $-3$ e $-1.84$ per AM3-AM5, ma anch'esse sono limitate. AM1 è il metodo di Eulero implicito e AM2 è il metodo dei trapezi, le cui regioni contengono tutto il semipiano sinistro, come dimostra la @sec:stf-a-stability. Quindi i metodi di Adams di ordine 3 o superiore non sono migliori dei metodi di Runge-Kutta espliciti di pari costo sui problemi rigidi.

::: figure fig:stf-adams-regions {fig=c1-stf-adams-regions width=0.95}
(a) Le regioni dei metodi di Adams-Bashforth AB1-AB4, che terminano in $-2$, $-1$, $-\frac{6}{11}$ e $-0.3$ sull'asse reale. (b) Le regioni dei metodi di Adams-Moulton AM3-AM5, che terminano in $-6$, $-3$ e $-1.84$ e arrivano fino a $3.19$, $1.90$ e $1.51$. I due riquadri hanno scale diverse.
:::

Le formule di differenziazione all'indietro si comportano in modo opposto. La loro regione è l'esterno di un insieme limitato, come mostra la @fig:stf-bdf-regions. Per BDF1, che è il metodo di Eulero implicito, l'insieme di instabilità è il disco $\lvert z - 1 \rvert < 1$. Agli ordini più alti l'insieme di instabilità cresce. Sull'asse reale positivo arriva a 2, 4, $6.67$, $10.67$, $17.07$ e $27.73$ per BDF1-BDF6, dove la soluzione esatta cresce e la stabilità non serve comunque. Tutto l'asse reale negativo appartiene a $\mathcal{S}$ per tutti e sei i metodi. Per BDF3-BDF6 l'insieme di instabilità entra nel semipiano sinistro vicino all'asse immaginario, quindi la regione contiene un settore attorno al semiasse reale negativo ma non tutto il semipiano. La @sec:stf-a-stability misura questi settori.

::: figure fig:stf-bdf-regions {fig=c1-stf-bdf-regions width=0.95}
Le regioni di BDF1-BDF6 (ombreggiate), ognuna l'esterno dell'insieme di instabilità in bianco, che arriva a 2, 4, $6.67$, $10.67$, $17.07$ e $27.73$ sull'asse reale positivo. I raggi tratteggiati delimitano il settore più grande $\lvert \arg(-z) \rvert \le \alpha$ contenuto nella regione, con $\alpha = 90°$, $90°$, $86.03°$, $73.35°$, $51.84°$ e $17.84°$. I riquadri hanno scale diverse.
:::

::: check chk:stf-multistep-regions
1. Scrivi il polinomio di stabilità del metodo dei trapezi visto come metodo a più passi e trova la sua radice.
2. Calcola il punto del luogo di frontiera di AB2 per $\theta = \pi/2$.
3. Perché $z = 3$ non appartiene alla regione di BDF2, mentre $z = 5$ vi appartiene?
:::
