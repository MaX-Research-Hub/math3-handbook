---
title: Immersioni di sottospazi
source: content/C5-data-analysis/10-random-projections/05-jll-subspace.md
source_hash: "b2ebc8bd"
translator: agent
reviewed_by: ""
---

Il lemma conserva un numero finito di distanze, ma i residui $Xb - y$ dei minimi quadrati riempiono un sottospazio. In questa sezione e nella successiva, $n$ è il numero di righe di una matrice alta, $V$ è un sottospazio di $\mathbb{R}^n$ di dimensione $d$ e una matrice aleatoria $S$ è di tipo $m \times n$.

## La definizione

::: definition def:jll-subspace-embedding (Immersione di sottospazio)
Sia $V$ un sottospazio di $\mathbb{R}^n$ e $0 < \varepsilon < 1$. Una matrice $S$ di tipo $m \times n$ è un'**immersione di sottospazio** di precisione $\varepsilon$ per $V$ quando
$$ (1 - \varepsilon) \lVert v \rVert^2 \le \lVert S v \rVert^2 \le (1 + \varepsilon) \lVert v \rVert^2 \quad \text{per ogni } v \in V . $$ {#eq:jll-embedding}
:::

::: lean def:jll-subspace-embedding
:::

Siano le colonne di una matrice $U$ di tipo $n \times d$ una base ortonormale di $V$. Ogni $v \in V$ è $Uc$ con $\lVert v \rVert = \lVert c \rVert$, quindi l'@eq:jll-embedding riguarda i quozienti di Rayleigh di $U^{\mathsf T} S^{\mathsf T} S U$. Per il @thm:rayleigh, questo vale esattamente quando i valori singolari di $SU$ appartengono a $[\sqrt{1 - \varepsilon}, \sqrt{1 + \varepsilon}]$, oppure quando
$$ \lVert U^{\mathsf T} S^{\mathsf T} S U - I \rVert \le \varepsilon . $$ {#eq:jll-embedding-norm}

Il lemma non si applica direttamente, poiché $V$ ha infiniti vettori. Per linearità basta conservare i vettori unitari di $V$, che formano una sfera, e un insieme finito approssima la sfera.

## Reti della sfera

Sia $S^{d-1}$ la sfera unitaria di $\mathbb{R}^d$. Per $\rho > 0$, un insieme $T \subseteq S^{d-1}$ è una $\rho$-rete quando ogni $y \in S^{d-1}$ si trova a distanza minore di $\rho$ da un certo $t \in T$ (@def:cpt-epsilon-net).

::: theorem thm:jll-net (Reti della sfera)
Sia $d \ge 1$ e $\rho > 0$. La sfera $S^{d-1}$ ammette una $\rho$-rete $T \subseteq S^{d-1}$ con al più $(1 + 2/\rho)^d$ punti.
:::

::: proof
Diciamo che $T \subseteq S^{d-1}$ è separato quando $\lVert t - t' \rVert \ge \rho$ per ogni $t, t' \in T$ distinti. Allora le palle aperte $B(t, \rho/2)$ con $t \in T$ sono disgiunte, per la disuguaglianza triangolare, e sono contenute in $B(0, 1 + \rho/2)$. Una palla di raggio $r$ ha volume $c_d r^d$, e
$$ \lvert T \rvert \, c_d \Big( \frac{\rho}{2} \Big)^d \le c_d \Big( 1 + \frac{\rho}{2} \Big)^d , \qquad \text{quindi} \qquad \lvert T \rvert \le \Big( 1 + \frac{2}{\rho} \Big)^d . $$
Aggiungi i punti della sfera uno alla volta finché l'insieme resta separato. Per la stima precedente il processo termina, con un insieme separato $T$ al quale non si può aggiungere alcun punto. Allora ogni $y \in S^{d-1}$ soddisfa $\lVert y - t \rVert < \rho$ per un certo $t \in T$, quindi $T$ è una $\rho$-rete.
:::

::: lean thm:jll-net
:::

La @fig:jll-net mostra una rete della circonferenza.

::: figure fig:jll-net {fig=c5-jll-net width=0.9}
Una rete della circonferenza unitaria $S^1$ per $\rho = 0.5$: dodici punti equidistanti, il massimo numero per cui due vicini distano ancora almeno 0.5. Nel primo riquadro: i dischi di raggio 0.5 centrati nei punti coprono la circonferenza. Nel secondo riquadro: i dischi di raggio 0.25 non si sovrappongono e sono contenuti nel disco di raggio 1.25 (linea tratteggiata), come nella dimostrazione del @thm:jll-net.
:::

Per $d = 2$ e $\rho = \frac12$ il teorema ammette $5^2 = 25$ punti, e la rete della @fig:jll-net ne ha 12. L'argomento del volume spreca spazio, ma la dimostrazione successiva ha bisogno solo della forma $C^d$.

Una rete controlla la norma di una matrice simmetrica.

::: lemma lem:jll-net-norm (La norma su una rete)
Sia $A$ una matrice simmetrica $d \times d$ e sia $T$ una $\frac14$-rete di $S^{d-1}$. Allora
$$ \lVert A \rVert \le 2 \max_{t \in T} \lvert t^{\mathsf T} A t \rvert . $$
:::

::: proof
Per il @thm:rayleigh, $\lVert A \rVert = \lvert y^{\mathsf T} A y \rvert$ per un certo vettore unitario $y$. Scegli $t \in T$ con $\lVert y - t \rVert < \frac14$. Allora
$$ y^{\mathsf T} A y - t^{\mathsf T} A t = (y - t)^{\mathsf T} A y + t^{\mathsf T} A (y - t) , $$
e ogni termine ha valore assoluto al più $\lVert y - t \rVert \, \lVert A \rVert \le \frac14 \lVert A \rVert$. Quindi $\lVert A \rVert = \lvert y^{\mathsf T} A y \rvert \le \lvert t^{\mathsf T} A t \rvert + \frac12 \lVert A \rVert$, da cui la tesi.
:::

::: lean lem:jll-net-norm
:::

## Le matrici casuali immergono i sottospazi

::: theorem thm:jll-subspace (Immersioni di sottospazi gaussiani) {lean="none: the proof applies the chi-squared tail bound thm:jll-chi-squared at each point of a net, and Mathlib has no chi-squared law"}
Sia $V$ un sottospazio di $\mathbb{R}^n$ di dimensione $d$, siano $0 < \varepsilon < 1$ e $0 < \delta < 1$ e sia
$$ m \ge \frac{24}{\varepsilon^2} \Big( d \ln 9 + \ln \frac{2}{\delta} \Big) . $$ {#eq:jll-subspace-rows}
Sia $G$ una matrice $m \times n$ a elementi normali standard indipendenti e sia $S = G/\sqrt{m}$. Allora con probabilità almeno $1 - \delta$, $S$ è un'immersione di sottospazio di precisione $\varepsilon$ per $V$.
:::

::: proof
Sia $U$ come sopra e $A = U^{\mathsf T} S^{\mathsf T} S U - I$, una matrice simmetrica $d \times d$. Per l'@eq:jll-embedding-norm dobbiamo mostrare $\lVert A \rVert \le \varepsilon$. Scegli una $\frac14$-rete $T$ di $S^{d-1}$ con al più $9^d$ punti (@thm:jll-net con $\rho = \frac14$).

Per $t \in T$, il vettore $Ut$ è un vettore unitario di $\mathbb{R}^n$, e $t^{\mathsf T} A t = \lVert S U t \rVert^2 - 1 = Q/m - 1$, dove $Q = \lVert G U t \rVert^2 \sim \chi^2(m)$ per l'@eq:jll-chi. Applica il @thm:jll-chi-squared con $\varepsilon/2$ al posto di $\varepsilon$. Poiché $\varepsilon < 1$,
$$ \frac{(\varepsilon/2)^2}{2} - \frac{(\varepsilon/2)^3}{3} = \frac{\varepsilon^2}{8} - \frac{\varepsilon^3}{24} \ge \frac{\varepsilon^2}{8} - \frac{\varepsilon^2}{24} = \frac{\varepsilon^2}{12} , $$
quindi $P(\lvert t^{\mathsf T} A t \rvert \ge \varepsilon/2) \le 2 e^{-m \varepsilon^2 / 24}$. Per la disuguaglianza di Boole su $T$,
$$ P\Big( \max_{t \in T} \lvert t^{\mathsf T} A t \rvert \ge \frac{\varepsilon}{2} \Big) \le 2 \cdot 9^d e^{-m \varepsilon^2/24} \le \delta , $$
dove l'ultimo passo è l'@eq:jll-subspace-rows. Fuori da questo evento, il @lem:jll-net-norm dà $\lVert A \rVert < 2 \cdot \varepsilon/2 = \varepsilon$.
:::

Questa è la dimostrazione del lemma con i $9^d$ punti di una rete al posto degli $n$ punti dei dati. Quindi $m$ cresce come $d / \varepsilon^2$ e non dipende da $n$. La dimostrazione usa solo la stima della coda @eq:jll-one-vector, quindi anche le matrici di segni immergono sottospazi con lo stesso numero di righe.

## I vini

I dati di P. Cortez e altri contengono 1599 vini rossi del Portogallo, con 11 misure per ogni vino e la sua qualità, un voto da 0 a 10 [@cortez2009]. La matrice $[\mathbf{1} \ X \ y]$ ha 13 colonne ed è di rango massimo, quindi il suo spazio delle colonne $V$ ha dimensione $d = 13$.

Per $\varepsilon = 0.5$ e $\delta = 0.1$, l'@eq:jll-subspace-rows richiede $m = 3030$ righe, più delle 1599 righe dei dati. La @fig:jll-subspace mostra che cosa fa una matrice gaussiana.

::: figure fig:jll-subspace {fig=c5-jll-subspace width=1}
I 13 valori singolari di $SU$ in funzione di $m$ per i vini, dove $S$ è formato dalle prime $m$ righe di una matrice gaussiana (seme 17), divise per $\sqrt{m}$. Le linee spesse sono il valore singolare massimo e quello minimo, e le curve tratteggiate sono $1 \pm \sqrt{13/m}$ dal teorema di Gordon. Il massimo si avvicina alla curva superiore per $m = 20$ e $m = 120$, e il minimo scende sotto la curva inferiore per $m = 780$. Il teorema riguarda le medie.
:::

Per $m = 200$ i valori singolari sono compresi tra 0.784 e 1.216, quindi $\varepsilon = 0.479$, il maggiore tra $1 - 0.784^2$ e $1.216^2 - 1$. Per $m = 800$ sono compresi tra 0.873 e 1.087, e $\varepsilon = 0.238$.

La matrice $GU$ di tipo $m \times d$ ha elementi normali standard indipendenti. Per $m \ge d$, il teorema di Gordon afferma che il suo valore singolare minimo atteso è almeno $\sqrt{m} - \sqrt{d}$ e quello massimo atteso è al più $\sqrt{m} + \sqrt{d}$ [@vershynin2018]. Quindi un $m$ vicino a $4d/\varepsilon^2$ è sufficiente in media, e le costanti 24 e $\ln 9$ sono il prezzo della rete e della disuguaglianza di Boole.

::: check chk:jll-subspace
1. Perché basta verificare l'@eq:jll-embedding per i vettori unitari di $V$?
2. Che cos'è una $\rho$-rete di $S^0 = \{-1, 1\}$, e quale stima dà il @thm:jll-net per $d = 1$?
3. Sia $U$ a colonne ortonormali e sia $G$ a elementi normali standard indipendenti. Perché gli elementi di $GU$ sono normali standard indipendenti?
:::
