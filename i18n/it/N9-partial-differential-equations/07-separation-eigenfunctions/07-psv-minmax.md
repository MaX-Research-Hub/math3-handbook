---
title: Min-max e confronto
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/07-psv-minmax.md
source_hash: "ecc4a69f"
translator: agent
reviewed_by: ""
---

## La formula di Courant

Il numero $\frac{D(u, u)}{\lVert u \rVert^2}$ è il [[rayleigh-quotient|quoziente di Rayleigh]] di $u \in V(U)$, $u \ne 0$. Il suo minimo è $\lambda_1$ (@sec:psv-general). Gli altri autovalori hanno una formula analoga che non nomina nessuna autofunzione. Sia $U$ limitato, aperto e non vuoto.

::: theorem thm:psv-minmax (Formula min-max di Courant) {lean="none: needs the Dirichlet eigenfunctions of a bounded open set, which Mathlib does not have"}
Per ogni $k \ge 1$
$$ \lambda_k = \min_{\dim E = k} \ \max_{u \in E, \, u \ne 0} \frac{D(u, u)}{\lVert u \rVert^2} , $$ {#eq:psv-minmax}
dove $E$ varia tra i sottospazi di $V(U)$ di dimensione $k$. Il minimo è raggiunto per lo spazio generato da $\varphi_1, \dots, \varphi_k$.
:::

::: proof
Sia $T$ la restrizione allo spazio di Hilbert $V(U)$ dell'operatore $G$ nell'@eq:psv-green-operator, quindi $D(Tu, v) = \langle u, v \rangle$. È autoaggiunto rispetto a $D$. È compatto: una successione limitata in $V(U)$ ha una sottosuccessione convergente in $L^2(U)$ per il Passo 2 della dimostrazione del @thm:psv-eigenfunctions, e $G$ è limitato da $L^2(U)$ a $V(U)$. I suoi autovettori sono le funzioni $\lambda_k^{-1/2} \varphi_k$ con autovalori $\frac{1}{\lambda_k}$, e sono completi in $V(U)$ per il Passo 4 della stessa dimostrazione. Quindi l'autovalore positivo numero $k$ di $T$ è $\frac{1}{\lambda_k}$, con le ripetizioni. Il quoziente di Rayleigh di $T$ su $V(U)$ è
$$ R_T(u) = \frac{D(Tu, u)}{D(u, u)} = \frac{\lVert u \rVert^2}{D(u, u)} . $$
Per il @thm:cst-min-max, $\frac{1}{\lambda_k}$ è il massimo, al variare di tutti gli $E$ di dimensione $k$, di $\min_E R_T$, ed è raggiunto per lo spazio generato dai primi $k$ autovettori. Prendi i reciproci di questi numeri positivi. Allora il massimo e il minimo si scambiano di posto.
:::

Sia $N(\lambda)$, o $N_U(\lambda)$, il numero dei $\lambda_k$ che sono minori o uguali a $\lambda$, con le ripetizioni. Il teorema dice che $N(\lambda)$ è la massima dimensione di un sottospazio di $V(U)$ sul quale $D(u, u) \le \lambda \lVert u \rVert^2$.

## Insiemi più grandi hanno toni più bassi

::: corollary cor:psv-monotone (Monotonia rispetto al dominio) {lean="none: needs the min-max formula for the Dirichlet eigenvalues, which Mathlib does not have"}
Siano $U$ e $U'$ limitati, aperti e non vuoti.

1. Se $U \subseteq U'$, allora $\lambda_k(U') \le \lambda_k(U)$ per ogni $k$.
2. Se $U_1, \dots, U_p$ sono sottoinsiemi aperti e disgiunti di $U$, allora $N_U(\lambda) \ge N_{U_1}(\lambda) + \dots + N_{U_p}(\lambda)$ per ogni $\lambda$.
:::

Questa è la **monotonia rispetto al dominio**. Il motivo è che una funzione in $V(U)$, prolungata con $0$, è una funzione in $V(U')$ con gli stessi integrali. Quindi un insieme più grande ha più spazi $E$ tra cui scegliere. L'@exr:psv-monotone chiede i dettagli. Mostra anche che l'enunciato è falso per bordi isolati.

La @fig:psv-monotone mostra l'ordine per un quadrato tra due dischi. I primi autovalori sono $4 j_{0,1}^2 = 23.13$ per il disco piccolo, $2\pi^2 = 19.74$ per il quadrato e $2 j_{0,1}^2 = 11.57$ per il disco grande.

::: figure fig:psv-monotone {fig=n9-psv-monotone width=0.9}
(a) Il quadrato unitario tra il suo disco inscritto di raggio $\frac12$ e il suo disco circoscritto di raggio $\frac{1}{\sqrt2}$. (b) I primi quattro autovalori dei tre insiemi, dall'alto in basso per il disco inscritto, il quadrato e il disco circoscritto. In ogni posizione $k$ l'insieme più grande ha il valore più basso.
:::

## Maggioranti da funzioni test

Ogni $u \in V(U)$ dà $\lambda_1 \le \frac{D(u, u)}{\lVert u \rVert^2}$. Una buona approssimazione dà una buona maggiorazione.

::: example ex:psv-trial (Il tamburo senza funzioni di Bessel)
Sul disco unitario sia $u = 1 - r^2$. Appartiene a $V(B)$ per la @prop:psv-classical. Allora $|\nabla u|^2 = 4r^2$, quindi
$$ D(u, u) = 2\pi \int_0^1 4 r^3 \, dr = 2\pi , \qquad \lVert u \rVert^2 = 2\pi \int_0^1 (1 - r^2)^2 \, r \, dr = \frac\pi3 . $$
Quindi $\lambda_1 \le 6$. Il valore esatto è $j_{0,1}^2 = 5.7832$, meno del $4$ per cento più basso. L'errore nella funzione è maggiore dell'errore nell'autovalore. Per $u = \varphi_1 + \delta \varphi_k$ con $\delta$ piccolo il quoziente è $\lambda_1 + \frac{\delta^2}{1 + \delta^2} (\lambda_k - \lambda_1)$, quindi l'errore è dell'ordine di $\delta^2$.
:::

::: check chk:psv-minmax
1. La regione a forma di L della @fig:psv-general è compresa tra un quadrato di lato $2$ e un rettangolo $(0, 2) \times (0, 1)$. Quali stime per $\lambda_1$ ottieni?
2. Perché l'@eq:psv-minmax è falsa se «min» e «max» vengono scambiati?
3. Una funzione test può dare una minorazione per $\lambda_1$?
:::
