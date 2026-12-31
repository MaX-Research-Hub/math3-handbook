---
title: Il teorema di Glivenko-Cantelli
source: content/P2-statistics/01-descriptive-statistics/05-desc-glivenko.md
source_hash: "dcc9b785"
translator: agent
reviewed_by: ""
---

La distanza tra la funzione di ripartizione empirica e quella vera è
$$ D_n = \sup_{x \in \mathbb{R}} \lvert F_n(x) - F(x) \rvert . $$
La Sezione 13 di P1 ha usato $D_n$ per verificare un generatore di numeri casuali, e la @fig:desc-ecdf-converge mostra come diminuisce. Questa sezione dimostra che $D_n \to 0$ quasi certamente, per ogni $F$. Poi stabilisce la velocità con cui avviene, con una maggiorazione che vale per ogni $n$.

## Il teorema

L'estremo superiore è preso su un numero non numerabile di punti, quindi prima verifichiamo che $D_n$ sia una variabile aleatoria. Sia $F_n$ che $F$ sono continue a destra. Quindi per ogni $x$, $F_n(x) - F(x)$ è il limite di $F_n(q) - F(q)$ quando $q$ decresce verso $x$ tra i razionali. Perciò l'estremo superiore su tutti gli $x$ coincide con l'estremo superiore sui razionali $q$, e un estremo superiore di un numero numerabile di variabili aleatorie è una variabile aleatoria.

::: theorem thm:desc-glivenko-cantelli (Glivenko-Cantelli)
Siano $X_1, X_2, \ldots$ i.i.d. con funzione di ripartizione $F$, e sia $F_n$ la funzione di ripartizione empirica di $X_1, \ldots, X_n$. Allora
$$ \sup_{x \in \mathbb{R}} \lvert F_n(x) - F(x) \rvert \to 0 \quad \text{quasi certamente.} $$
:::

::: lean thm:desc-glivenko-cantelli
:::

L'enunciato è il **teorema di Glivenko-Cantelli**. La dimostrazione richiede un'idea: una funzione di ripartizione non può variare molto tra due punti di una griglia fitta sul suo asse verticale. Perciò basta controllare $F_n$ in un numero finito di punti, e il @thm:desc-ecdf-pointwise lo fa. La @fig:desc-glivenko-grid mostra la griglia.

::: figure fig:desc-glivenko-grid {fig=p2-desc-glivenko-grid width=1}
La griglia della dimostrazione per $k = 5$. I livelli $\frac{j}{5}$ sull'asse verticale danno i punti $t_j = F^{-1}(\frac{j}{5})$ sull'asse orizzontale. Tra $t_{j-1}$ e $t_j$ la curva $F$ cresce di al più $\frac15$. Una funzione a gradini $F_n$ vicina a $F$ nei punti della griglia resta schiacciata dentro le caselle ombreggiate, quindi è vicina a $F$ ovunque. Qui $F_n$ viene da 40 valori simulati, otto in ognuno dei cinque intervalli, e resta dentro le caselle.
:::

::: proof
Fissa un numero intero $k \ge 2$. Sia $t_0 = -\infty$, $t_k = +\infty$ e $t_j = F^{-1}(\frac{j}{k})$ per $1 \le j \le k - 1$, con la funzione quantile di P1. Usiamo le convenzioni $F(-\infty) = F_n(-\infty) = 0$ e $F(+\infty^-) = F_n(+\infty^-) = 1$.

Passo 1: la griglia. Per $1 \le j \le k$, mostriamo che $F(t_{j-1}) \ge \frac{j-1}{k}$ e $F(t_j^-) \le \frac{j}{k}$. La prima disuguaglianza vale perché $F$ è continua a destra, quindi $F(F^{-1}(u)) \ge u$. La seconda vale perché ogni $x < t_j$ ha $F(x) < \frac{j}{k}$, per la definizione di $t_j$ come estremo inferiore. Quindi $F(t_j^-) - F(t_{j-1}) \le \frac1k$.

Passo 2: il confronto. Sia
$$ \varepsilon_n = \max_{0 \le j \le k} \max \Bigl( \lvert F_n(t_j) - F(t_j) \rvert , \; \lvert F_n(t_j^-) - F(t_j^-) \rvert \Bigr) . $$
Prendi un reale $x$ qualsiasi e sia $j$ l'indice con $t_{j-1} \le x < t_j$. Sia $F$ che $F_n$ non decrescono, quindi
$$ F_n(x) \le F_n(t_j^-) \le F(t_j^-) + \varepsilon_n \le F(t_{j-1}) + \tfrac1k + \varepsilon_n \le F(x) + \tfrac1k + \varepsilon_n , $$
$$ F_n(x) \ge F_n(t_{j-1}) \ge F(t_{j-1}) - \varepsilon_n \ge F(t_j^-) - \tfrac1k - \varepsilon_n \ge F(x) - \tfrac1k - \varepsilon_n . $$
Perciò $D_n \le \frac1k + \varepsilon_n$ per ogni $n$ e per ogni esito.

Passo 3: il limite. Il numero $\varepsilon_n$ è il massimo tra al più $2k + 2$ distanze, ognuna in un punto fissato. Per il @thm:desc-ecdf-pointwise ogni distanza tende a 0 su un evento di probabilità 1. Sull'intersezione $A_k$ di questi eventi, in numero finito, $\varepsilon_n \to 0$, quindi $\limsup_n D_n \le \frac1k$. L'evento $A = \bigcap_{k \ge 2} A_k$ è un'intersezione numerabile di eventi di probabilità 1, quindi $\mathbb{P}(A) = 1$. Su $A$ si ha $\limsup_n D_n \le \frac1k$ per ogni $k$, quindi $D_n \to 0$.
:::

La dimostrazione non usa nessuna proprietà di $F$ oltre a quelle di ogni funzione di ripartizione. Quando $F$ è continua, i punti della griglia soddisfano esattamente $F(t_j) = \frac{j}{k}$, e i limiti a sinistra non servono; un esercizio chiede questa dimostrazione più breve. I salti di una legge discreta sono il motivo del Passo 1.

## Con che velocità: la disuguaglianza di DKW

La dimostrazione non dà una velocità. La @prop:desc-ecdf-moments dice che in un punto l'errore è dell'ordine di $\frac{1}{\sqrt n}$. Una maggiorazione per l'estremo superiore arrivò nel 1956 da Aryeh Dvoretzky, Jack Kiefer e Jacob Wolfowitz, con una costante ignota [@dvoretzky1956]. Pascal Massart trovò la costante ottimale nel 1990 [@massart1990].

::: theorem thm:desc-dkw (La disuguaglianza di Dvoretzky, Kiefer e Wolfowitz) {lean="none: Mathlib has no inequality of Dvoretzky, Kiefer and Wolfowitz and no empirical process; the proof is long"}
Siano $X_1, \ldots, X_n$ un campione i.i.d. da una funzione di ripartizione qualsiasi $F$. Per ogni $\varepsilon > 0$,
$$ \mathbb{P}\Bigl( \sup_{x \in \mathbb{R}} \lvert F_n(x) - F(x) \rvert > \varepsilon \Bigr) \le 2 e^{-2 n \varepsilon^2} . $$
:::

La maggiorazione dà una banda attorno a $F_n$ che contiene tutta $F$ con una probabilità scelta. Sia $0 < \alpha < 1$ e risolvi $2e^{-2n\varepsilon^2} = \alpha$:
$$ \varepsilon_{n, \alpha} = \sqrt{ \frac{\ln(2 / \alpha)}{2n} } . $$
Allora l'evento $F_n(x) - \varepsilon_{n,\alpha} \le F(x) \le F_n(x) + \varepsilon_{n,\alpha}$ per tutti gli $x$ contemporaneamente ha probabilità almeno $1 - \alpha$. La banda è una banda di confidenza per $F$, nel linguaggio del Capitolo 5. Non richiede alcuna ipotesi su $F$.

::: example ex:desc-dkw-band (Una banda da 100 valori)
Per $n = 100$ e $\alpha = 0.05$, $\varepsilon = \sqrt{\ln 40 / 200} = 0.136$. La @fig:desc-dkw-band disegna la banda per un campione simulato di 100 tempi di attesa con $F(x) = 1 - e^{-x}$. La vera $F$ resta dentro. Il pacchetto genera 20000 campioni di questo tipo, e nel 4.8% di essi $F$ esce dalla banda da qualche parte, vicino alla soglia del 5%.
:::

::: figure fig:desc-dkw-band {fig=p2-desc-dkw-band width=1}
La funzione di ripartizione empirica di 100 tempi di attesa simulati con tasso 1, e la banda $F_n \pm 0.136$, tagliata a 0 e 1. La funzione di ripartizione vera $1 - e^{-x}$, tratteggiata, resta dentro la banda.
:::

La funzione `BandMisses` del pacchetto esegue il conteggio. Il suo ciclo usa il generatore `Quantile` e la distanza `Distance` del pacchetto `ecdf` di P1, con `eps` pari alla semiampiezza $\varepsilon_{n,\alpha}$:

```go file=examples/P2/describe/describe.go region=dkw
for range trials {
    xs := ecdf.Quantile(rng, n, ecdf.ExpQuantile) // a fresh sample
    if ecdf.Distance(xs, ecdf.ExpCDF) > eps {     // F leaves the band
        miss++
    }
}
```

::: check chk:desc-glivenko
1. Calcola la semiampiezza della banda di DKW per $\alpha = 0.1$ con $n = 50$ e con $n = 5000$.
2. Quanto deve essere grande $n$ perché la banda abbia semiampiezza 0.05 con $\alpha = 0.01$?
3. Nella dimostrazione, perché servono i valori $F_n(t_j^-)$ nei punti della griglia, e non solo $F_n(t_j)$?
:::
