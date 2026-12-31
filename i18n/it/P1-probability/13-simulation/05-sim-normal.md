---
title: Campioni normali
source: content/P1-probability/13-simulation/05-sim-normal.md
source_hash: "2a6c4129"
translator: agent
reviewed_by: ""
---

La funzione quantile della legge normale non ha una formula esplicita. George Box e Mervin Muller nel 1958 trovarono un metodo esatto che usa due numeri uniformi per ottenere due numeri normali, senza rifiuti [@box1958].

## La trasformazione di Box-Muller

::: theorem thm:box-muller (La trasformazione di Box-Muller)
Siano $U_1$ e $U_2$ indipendenti e uniformi su $(0, 1)$. Sia
$$ R = \sqrt{-2 \ln U_1} , \qquad \Theta = 2\pi U_2 , \qquad Z_1 = R \cos\Theta , \qquad Z_2 = R \sin\Theta . $$
Allora $Z_1$ e $Z_2$ sono indipendenti e ognuno ha distribuzione normale standard.
:::

::: lean thm:box-muller
:::

Lasciamo la dimostrazione all'@exr:sim-box-muller-full. Calcola la densità di $(Z_1, Z_2)$ come nell'@ex:jd-polar-normal, e usa il @thm:jd-change-of-variables del Capitolo 7, la cui dimostrazione si basa su N2. Quel teorema dice che se $T$ è una biiezione regolare tra aperti del piano con inversa regolare $S$, allora $T(X, Y)$ ha densità $f(S(u, v)) \, |J_S(u, v)|$. Qui $f$ è la densità di $(X, Y)$ e $J_S$ è lo jacobiano di $S$.

::: algorithm alg:box-muller (La trasformazione di Box-Muller)
Input: una sorgente di numeri uniformi. Output: due campioni indipendenti di normale standard.

1. Estrai $U_1$ uniforme su $(0, 1]$ e $U_2$ uniforme su $[0, 1)$.
2. Poni $R = \sqrt{-2 \ln U_1}$ e $\Theta = 2\pi U_2$.
3. Restituisci $R \cos\Theta$ e $R \sin\Theta$.
:::

::: lean alg:box-muller
:::

La @fig:box-muller mostra che cosa fa la trasformazione. La striscia $u_1 < e^{-2} \approx 0.135$ finisce all'esterno della circonferenza di raggio 2, e questa è la probabilità $\mathbb{P}(Z_1^2 + Z_2^2 > 4) = e^{-2}$.

::: figure fig:box-muller {fig=p1-box-muller width=1}
La trasformazione di Box-Muller. (a) 1000 punti uniformi nel quadrato unitario, con le rette verticali $u_1 = 0.05, 0.3, 0.8$ e le rette orizzontali $u_2 = 0.125, 0.375, 0.625, 0.875$. (b) Le loro immagini, 1000 coppie di numeri normali standard indipendenti. Le rette verticali diventano circonferenze di raggi $2.45$, $1.55$ e $0.67$, e le rette orizzontali diventano raggi lungo le diagonali.
:::

## Il metodo polare

Calcolare seno e coseno richiede tempo, e George Marsaglia e Thomas Bray nel 1964 trovarono un modo per evitarli [@marsaglia1964].

::: example ex:sim-polar-method (Il metodo polare)
Estrai $V_1$ e $V_2$ uniformi su $(-1, 1)$, indipendenti, finché $S = V_1^2 + V_2^2$ soddisfa $0 < S < 1$. Questo è un rifiuto dal quadrato al disco, con tasso di accettazione $\frac\pi4$. Poi restituisci $Z_i = V_i \sqrt{-2 \ln S / S}$ per $i = 1, 2$. Condizionato all'accettazione, $S$ è uniforme su $(0, 1)$ e l'angolo di $(V_1, V_2)$ è uniforme e indipendente da $S$ (@exr:sim-polar-method). Quindi $V_1 / \sqrt S$ e $V_2 / \sqrt S$ sono il coseno e il seno di un angolo uniforme, e $\sqrt{-2 \ln S}$ è l'$R$ del @thm:box-muller con $U_1 = S$.
:::

## Altre leggi normali

La legge normale standard dà tutte le altre leggi normali con funzioni affini (@thm:normal-affine): $\mu + \sigma Z$ ha legge $\mathcal N(\mu, \sigma^2)$. Le coppie con una data correlazione si ottengono nello stesso modo.

::: example ex:sim-bivariate-normal (Coppie normali correlate)
Siano $Z_1$ e $Z_2$ indipendenti e normali standard, sia $-1 < \rho < 1$, e poni $X = Z_1$ e $Y = \rho Z_1 + \sqrt{1 - \rho^2} \, Z_2$. Allora $\operatorname{Var}(Y) = \rho^2 + (1 - \rho^2) = 1$ per il @thm:variance-of-sum, e $\operatorname{Cov}(X, Y) = \rho$ per la @prop:jd-covariance-rules. Quindi $(X, Y)$ è la coppia normale bidimensionale standard con correlazione $\rho$ della @def:bivariate-normal.
:::

::: pitfall pit:sim-sum-of-twelve (Dodici numeri uniformi non danno un numero normale)
I vecchi programmi costruiscono un campione normale come $U_1 + \dots + U_{12} - 6$. Per il teorema del limite centrale, la sua legge è vicina a $\mathcal N(0, 1)$: la media è 0 e la varianza è $12 \cdot \frac1{12} = 1$. Ma la somma è contenuta in $[-6, 6]$, quindi le code sono sbagliate. La vera probabilità $\mathbb{P}(|Z| > 6)$ è circa $2 \cdot 10^{-9}$, mentre la somma dà 0. Una simulazione di eventi rari con questo generatore dà risposte errate. La trasformazione di Box-Muller è esatta e costa meno.
:::

::: check chk:sim-normal
1. I numeri uniformi sono $u_1 = e^{-2}$ e $u_2 = \frac14$. Calcola la coppia di Box-Muller.
2. Come si ottiene un campione di $\mathcal N(5, 4)$ da un campione di normale standard $Z$?
3. Nel metodo polare, quale frazione delle coppie uniformi viene rifiutata?
:::
