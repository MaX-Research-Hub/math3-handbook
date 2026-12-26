---
title: Il disco di convergenza
source: content/N5-complex-analysis/02-complex-power-series/02-cps-disc.md
source_hash: "e4c88fb7"
translator: agent
reviewed_by: ""
---

Una [[power-series|serie di potenze]] con centro $c \in \mathbb{C}$ è una serie
$$ \sum_{n=0}^{\infty} a_n (z - c)^n = a_0 + a_1 (z - c) + a_2 (z - c)^2 + \cdots $$ {#eq:cps-power-series}
con coefficienti complessi $a_n$ e una variabile complessa $z$. N1 ha trovato l'insieme in cui converge una serie di potenze reale: un intervallo attorno al centro, con ampiezza data dalla formula di Cauchy e Hadamard (@thm:cauchy-hadamard). Nel piano l'intervallo diventa un disco, e la dimostrazione è la stessa.

## Il teorema di Cauchy e Hadamard

Ricorda che il $\limsup x_n$ di una successione $x_n \ge 0$ è il più grande limite di una sottosuccessione. Se $\rho = \limsup x_n$ è finito, allora per ogni $q > \rho$ si ha $x_n < q$ per ogni $n$ sufficientemente grande, e per ogni $q < \rho$ si ha $x_n > q$ per infiniti valori di $n$ (@prop:limsup-characterization).

::: theorem thm:cps-cauchy-hadamard (Formula di Cauchy-Hadamard)
Sia $\rho = \limsup_{n \to \infty} |a_n|^{1/n}$ e sia $R = 1/\rho$, con $1/0 = \infty$ e $1/\infty = 0$.

1. Se $|z - c| < R$, la serie @eq:cps-power-series converge assolutamente.
2. Se $|z - c| > R$, i termini della serie non tendono a $0$ e la serie diverge.
3. Per ogni $r$ con $0 \le r < R$ la serie converge uniformemente sul disco chiuso $|z - c| \le r$.
:::

::: proof
Prendiamo $c = 0$. Sia $0 \le r < R$ e scegli $s$ con $r < s < R$. Allora $1/s > \rho$, quindi $|a_n|^{1/n} < 1/s$ per ogni $n \ge N$, cioè $|a_n| < s^{-n}$. Per $|z| \le r$ e $n \ge N$ si ottiene
$$ |a_n z^n| \le \left( \frac{r}{s} \right)^n , $$
e $\sum (r/s)^n$ è una serie geometrica convergente. Il criterio di Weierstrass (@prop:cps-m-test), applicato ai termini con $n \ge N$, dà la convergenza assoluta in ogni punto e la convergenza uniforme su $|z| \le r$. Ogni $z$ con $|z| < R$ appartiene a un disco di questo tipo, quindi valgono i punti 1 e 3.

Sia $|z| > R$. Allora $1/|z| < \rho$, quindi $|a_n|^{1/n} > 1/|z|$ per infiniti valori di $n$. Per questi $n$ si ha $|a_n z^n| > 1$. Dunque i termini non tendono a $0$ e la serie diverge.
:::

::: lean thm:cps-cauchy-hadamard
:::

::: definition def:cps-disc-of-convergence (Disco di convergenza)
Il numero $R \in [0, \infty]$ del @thm:cps-cauchy-hadamard è il [[radius-of-convergence|raggio di convergenza]] della serie di potenze @eq:cps-power-series. Il disco aperto $D(c, R) = \{ z : |z - c| < R \}$ è il suo **disco di convergenza**. È tutto il piano se $R = \infty$, ed è vuoto se $R = 0$. La circonferenza $|z - c| = R$ è la circonferenza di convergenza.
:::

::: lean def:cps-disc-of-convergence
:::

Il teorema non dice nulla sui punti della circonferenza di convergenza (@ex:cps-boundary). Quando i rapporti tra i coefficienti convergono, danno il raggio senza bisogno di un estremo superiore. Se $a_n \ne 0$ per $n$ sufficientemente grande e $|a_n/a_{n+1}| \to L$, allora $R = L$, con lo stesso ragionamento (@prop:ps-ratio-radius).

::: example ex:cps-radii (Raggi di convergenza)
1. La serie $\sum z^n/n!$ ha $|a_n/a_{n+1}| = n + 1 \to \infty$, quindi $R = \infty$.
2. La serie $\sum (2i)^n z^n/(n + 1)$ ha $|a_n|^{1/n} = 2/(n + 1)^{1/n} \to 2$, quindi $R = 1/2$.
3. La serie $\sum z^{n^2}$ ha $a_n = 1$ quando $n$ è un quadrato e $a_n = 0$ altrimenti. I rapporti non sono definiti, ma $\limsup |a_n|^{1/n} = 1$, quindi $R = 1$.
:::

## Perché le serie reali si fermano

La funzione $1/(1 + x^2)$ è liscia sulla retta reale, ma la sua serie centrata in $0$ converge solo per $|x| < 1$. La variabile complessa spiega il perché.

::: example ex:cps-disc (Il disco di $1/(1 + z^2)$)
Per $|z| < 1$ la serie geometrica in $-z^2$ dà
$$ \frac{1}{1 + z^2} = \sum_{n=0}^{\infty} (-1)^n z^{2n} = 1 - z^2 + z^4 - \cdots . $$
I coefficienti sono $a_{2n} = (-1)^n$ e $a_{2n+1} = 0$, quindi $\limsup |a_n|^{1/n} = 1$ e il raggio è $1$. La funzione non è limitata vicino a $z = \pm i$, mentre la somma di una serie di potenze è continua sul suo disco (@pit:cps-uniform-open). Dunque il disco non può arrivare a $\pm i$, alla distanza $1$ dal centro.
:::

La @fig:cps-disc mostra questo disco.

::: figure fig:cps-disc {fig=n5-cps-disc width=0.45}
Il disco di convergenza della serie di $1/(1 + z^2)$ centrata in $0$. Il suo raggio è $1$, la distanza da $0$ ai punti $\pm i$ dove la funzione non è definita. La serie reale converge sulla parte $(-1, 1)$ del disco sull'asse reale.
:::

## Sulla circonferenza di convergenza

::: example ex:cps-boundary (Tre serie sulla circonferenza goniometrica)
1. La serie geometrica $\sum z^n$ diverge in ogni punto della circonferenza, poiché i suoi termini hanno modulo $1$.
2. La serie $\sum_{n \ge 1} z^n/n^2$ converge assolutamente e uniformemente sul disco chiuso, per il criterio di Weierstrass con $M_n = 1/n^2$.
3. La serie $\sum_{n \ge 1} z^n/n$ diverge in $z = 1$, dove è la serie armonica. Converge in ogni altro punto della circonferenza.
:::

::: proof
Dimostriamo il punto 3. Sia $|z| = 1$ con $z \ne 1$ e sia $S_k = z + z^2 + \dots + z^k = z(1 - z^k)/(1 - z)$, così che $|S_k| \le 2/|1 - z|$. La sommazione per parti, con $z^k = S_k - S_{k-1}$, dà per $1 \le m < n$
$$ \sum_{k=m}^{n} \frac{z^k}{k} = \frac{S_n}{n} - \frac{S_{m-1}}{m} + \sum_{k=m}^{n-1} S_k \left( \frac{1}{k} - \frac{1}{k + 1} \right) . $$
Le differenze $1/k - 1/(k + 1)$ sono positive e hanno somma $1/m - 1/n$. Dunque il modulo della somma è al più
$$ \frac{2}{|1 - z|} \left( \frac{1}{n} + \frac{1}{m} + \frac{1}{m} - \frac{1}{n} \right) = \frac{4}{m \, |1 - z|} . $$
Questo tende a $0$ al crescere di $m$, e il criterio di Cauchy dà la convergenza.
:::

La stima dà la convergenza uniforme su ogni arco della circonferenza che sta lontano da $1$. La @sec:cps-logarithm mostra che la somma dentro il disco è $-\operatorname{Log}(1 - z)$, e il teorema di Abel (@thm:abel) dà lo stesso valore sulla circonferenza.

La @fig:cps-boundary mostra le somme parziali in tre punti. Ogni nuovo termine ha modulo $1/n$ e ruota secondo l'angolo di $z$. Quindi le somme parziali seguono una spirale che avvolge il limite e gli si avvicina.

::: figure fig:cps-boundary {fig=n5-cps-boundary width=0.65}
Le prime 60 somme parziali di $\sum z^n/n$ in tre punti della circonferenza unitaria, unite in ordine, e i loro limiti $-\operatorname{Log}(1 - z)$ (punti). In $z = -1$ le somme oscillano sull'asse reale intorno a $-\ln 2 = -0.693$. In $z = i$ ruotano intorno a $-0.347 + 0.785i$, e in $z = e^{2\pi i/3}$ intorno a $-0.549 + 0.524i$. In $z = 1$ le somme sono i numeri armonici, che crescono senza limite.
:::

## Stima del raggio

L'estremo superiore dipende solo dalla coda della successione, quindi nessun programma può determinare il raggio a partire da un elenco finito di coefficienti. Può solo stimarlo.

::: algorithm alg:cps-radius (Stima del raggio di convergenza)
1. dati i coefficienti $a_0, a_1, \dots, a_N$
2. per ogni $n$ con $N/2 \le n \le N$ e $a_n \ne 0$, calcola $|a_n|^{-1/n} = \exp(-\ln |a_n| / n)$
3. poni la stima della radice uguale al minimo di questi numeri
4. per ogni $n$ con $N/2 \le n < N$ e $a_n, a_{n+1} \ne 0$, calcola il rapporto $|a_n/a_{n+1}|$
5. poni la stima del rapporto uguale all'ultimo rapporto, e l'ampiezza uguale alla differenza tra il rapporto massimo e il minimo
6. restituisci le due stime e l'ampiezza
:::

Per $a_n = n$ e $N = 100$ la stima della radice è $50^{-1/50} = 0.925$ e la stima del rapporto è $0.99$, contro il raggio $1$.

::: check chk:cps-disc
1. Trova il raggio di convergenza di $\sum_{n \ge 0} \frac{(3 + 4i)^n}{n^2 + 1} z^n$.
2. La serie $\sum a_n z^n$ ha raggio $2$. Qual è il raggio di $\sum a_n z^{2n}$?
3. La serie $\sum_{n \ge 1} z^n/n$ converge in $z = -i$?
:::
