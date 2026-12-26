---
title: Una funzione continua senza derivata
source: content/N8-fourier-analysis/04-series-at-work/07-fwrk-nowhere.md
source_hash: "423ee51e"
translator: agent
reviewed_by: ""
---

N3 ha definito la funzione di Weierstrass $W(x) = \sum_{k \ge 0} a^k \cos(b^k \pi x)$, con $0 < a < 1$ e $b > 1$ (@def:baire-weierstrass-function). Lì abbiamo dimostrato, seguendo Weierstrass, che $W$ non ha derivata in nessun punto quando $b$ è un intero dispari e $ab > 1 + \frac{3\pi}{2}$ (@prop:baire-weierstrass-function). N3 ha dimostrato inoltre, con il teorema di Baire, che la maggior parte delle funzioni continue non ha derivata in nessun punto (@thm:baire-nowhere-differentiable). In questa sezione dimostriamo il risultato per ogni intero $b \ge 2$ e ogni $ab > 1$, leggendo i coefficienti di Fourier di $W$ un blocco alla volta.

## Medie ritardate

Le medie di Fejér smorzano ogni coefficiente tranne $\hat f(0)$. Una media ritardata lascia intatti i primi coefficienti.

::: definition def:fwrk-vallee-poussin (Nucleo di de la Vallée Poussin)
Per $N \ge 0$ il **nucleo di de la Vallée Poussin** è $T_N = 2 F_{2N+1} - F_N$, dove $F_N$ è il nucleo di Fejér.
:::

::: lean def:fwrk-vallee-poussin
:::

Per la parte 2 della @prop:fejr-fejer-formula, i coefficienti di $T_N$ sono
$$ \hat T_N(n) = \begin{cases} 1 & |n| \le N + 1 , \\ 2 - \frac{|n|}{N + 1} & N + 1 \le |n| \le 2N + 2 , \\ 0 & |n| \ge 2N + 2 . \end{cases} $$ {#eq:fwrk-vallee-poussin}
Quindi $T_N * f = 2 \sigma_{2N+1} f - \sigma_N f$, che è la media delle somme parziali $S_k f$ per $N + 1 \le k \le 2N + 1$. Questa media inizia in ritardo, da cui il nome di media ritardata. Nell'@exr:fejr-vallee-poussin abbiamo mostrato che $(T_N)$ è una successione di buoni nuclei con la costante $A = 3$, benché $T_N$ assuma valori negativi. La @fig:fwrk-vallee-poussin confronta $T_5$ con $F_5$ e con il nucleo di Dirichlet $D_5$.

::: figure fig:fwrk-vallee-poussin {fig=n8-fwrk-vallee-poussin panels=2 width=1.0}
(a)~I nuclei $T_5$ (linea continua), $F_5$ (linea tratteggiata) e $D_5$ (linea punteggiata) su $[-\pi, \pi]$, con i picchi $T_5(0) = 18$, $F_5(0) = 6$ e $D_5(0) = 11$. (b)~I loro coefficienti in funzione di $n$. Quelli di $T_5$ valgono $1$ per $|n| \le 6$ e calano linearmente a $0$ per $|n| = 12$.
:::

La stima successiva dice che le medie ritardate vedono la derivata di $f$ in un punto, a meno di un fattore $\log N$.

::: proposition prop:fwrk-vallee-poussin (Medie ritardate in un punto di derivabilità) {lean="none: Mathlib has no de la Vallée Poussin kernel"}
Sia $f$ continua su $\mathbb{T}$ e derivabile in $\theta_0$. Esiste una costante $C$ tale che per ogni $N \ge 0$
$$ |(T_N * f)(\theta_0) - f(\theta_0)| \le C \, \frac{\log(N + 2)}{N + 1} , \qquad |(T_N * f)'(\theta_0)| \le C \log(N + 2) . $$
:::

::: proof
I rapporti incrementali $(f(\theta_0 - t) - f(\theta_0))/t$ hanno un limite per $t \to 0$, quindi sono limitati per $0 < |t| \le \delta$, per un $\delta > 0$. Per $\delta \le |t| \le \pi$ sono al più $2 \max |f| / \delta$. Quindi esiste $K$ tale che $|f(\theta_0 - t) - f(\theta_0)| \le K |t|$ per $|t| \le \pi$.

La prima stima. Per la proprietà 1 della @def:fejr-good-kernel applicata a $T_N$,
$$ (T_N * f)(\theta_0) - f(\theta_0) = \frac{1}{2\pi} \int_{-\pi}^{\pi} T_N(t) \big( f(\theta_0 - t) - f(\theta_0) \big) \, dt , $$
quindi il suo valore assoluto è al più $K$ volte $\frac{1}{2\pi} \int |t| \, |T_N(t)| \, dt \le 2 m_{2N+1} + m_N$, dove $m_M = \frac{1}{2\pi} \int_{-\pi}^{\pi} |t| F_M(t) \, dt$. Spezza in $|t| = \frac{1}{M + 1}$ e usa la parte 4 della @prop:fejr-fejer-formula, $F_M \le M + 1$ e $F_M(t) \le \pi^2/((M + 1) t^2)$:
$$ m_M \le \frac{1}{\pi} \Big( \int_0^{1/(M+1)} (M + 1) t \, dt + \int_{1/(M+1)}^{\pi} \frac{\pi^2}{(M + 1) t} \, dt \Big) = \frac{1}{\pi (M + 1)} \Big( \frac12 + \pi^2 \log\big( \pi (M + 1) \big) \Big) . $$
Con $M = N$ e $M = 2N + 1$ si ottiene la prima stima.

La seconda stima. Il nucleo $T_N$ è un polinomio trigonometrico, quindi puoi derivare $(T_N * f)(\theta) = \frac{1}{2\pi} \int T_N(\theta - \varphi) f(\varphi) \, d\varphi$ sotto il segno di integrale. Poiché $T_N'$ ha periodo $2\pi$, il suo integrale è $0$, e
$$ (T_N * f)'(\theta_0) = \frac{1}{2\pi} \int_{-\pi}^{\pi} T_N'(t) \big( f(\theta_0 - t) - f(\theta_0) \big) \, dt . $$
Quindi $|(T_N * f)'(\theta_0)| \le K (2 p_{2N+1} + p_N)$, dove $p_M = \frac{1}{2\pi} \int_{-\pi}^{\pi} |t| \, |F_M'(t)| \, dt$. Per la parte 2 della @prop:fejr-fejer-formula, $|F_M'| \le \sum_{|n| \le M} |n| = M (M + 1)$. Derivando la parte 3 della @prop:fejr-fejer-formula, con $s = \sin\frac t2$ e $S = \sin\frac{(M + 1) t}{2}$,
$$ F_M'(t) = \frac{S \cos\frac{(M+1)t}{2}}{s^2} - \frac{S^2 \cos\frac t2}{(M + 1) s^3} , \qquad |F_M'(t)| \le \frac{1}{s^2} + \frac{1}{(M + 1) |s|^3} . $$
Per $|t| \le \pi$ si ha $|s| \ge |t|/\pi$, e per $|t| \ge \frac{1}{M + 1}$ vale inoltre $\frac{1}{(M + 1)|t|} \le 1$. Quindi $|F_M'(t)| \le (\pi^2 + \pi^3)/t^2 \le 2\pi^3/t^2$. Spezzando in $|t| = \frac{1}{M+1}$ come prima,
$$ p_M \le \frac{1}{\pi} \Big( \int_0^{1/(M+1)} M (M + 1) t \, dt + \int_{1/(M+1)}^{\pi} \frac{2\pi^3}{t} \, dt \Big) \le \frac{1}{2\pi} + 2\pi^2 \log\big( \pi (M + 1) \big) . $$
Con $M = N$ e $M = 2N + 1$ si ottiene la seconda stima.
:::

## Il teorema

Poni $g(\theta) = W(\theta/\pi) = \sum_{k \ge 0} a^k \cos(b^k \theta)$. Quando $b$ è intero, $g$ ha periodo $2\pi$, e $W$ ha derivata in $x$ esattamente quando $g$ ne ha una in $\pi x$.

::: theorem thm:fwrk-nowhere (Funzioni non derivabili in nessun punto) {lean="none: Mathlib has no Weierstrass function and no proof that it is nowhere differentiable"}
Sia $0 < a < 1$, sia $b \ge 2$ un intero e sia $ab > 1$. Allora la funzione di Weierstrass $W$ non ha derivata finita in nessun punto.
:::

::: proof
Supponi che $g$ abbia una derivata in $\theta_0$. Sia $s_n = \sum_{k=0}^{n} a^k \cos(b^k \theta)$ la somma parziale della serie di $g$. Per $n \ge 0$ prendi $N = b^n - 1$. Per l'@eq:fwrk-vallee-poussin, $\hat T_N(m) = 1$ per $|m| \le b^n$ e $\hat T_N(m) = 0$ per $|m| \ge 2b^n$. Poiché $T_N * e^{im\theta} = \hat T_N(m) e^{im\theta}$ e $\hat T_N$ è pari, $T_N * \cos(m \theta) = \hat T_N(m) \cos(m\theta)$. La serie di $g$ converge uniformemente, quindi puoi fare la convoluzione termine per termine. Per $k \le n$ la frequenza $b^k$ è al più $b^n$, mentre per $k \ge n + 1$ è almeno $b^{n+1} \ge 2 b^n$. Quindi
$$ T_{b^n - 1} * g = s_n . $$
Ora la @prop:fwrk-vallee-poussin con $N + 1 = b^n$ dà una costante $C$ tale che
$$ |s_n(\theta_0) - g(\theta_0)| \le C \, \frac{\log(b^n + 1)}{b^n} , \qquad |s_n'(\theta_0)| \le C \log(b^n + 1) . $$
Poiché $\log(b^n + 1) \le n \log(2b)$ per $n \ge 1$, esiste una costante $C_1$ tale che $|s_n(\theta_0) - g(\theta_0)| \le C_1 n b^{-n}$ e $|s_n'(\theta_0)| \le C_1 n$ per ogni $n \ge 1$. La differenza di due somme parziali consecutive è un singolo termine:
$$ a^n \cos(b^n \theta_0) = s_n(\theta_0) - s_{n-1}(\theta_0) , \qquad -(ab)^n \sin(b^n \theta_0) = s_n'(\theta_0) - s_{n-1}'(\theta_0) . $$
Per $n \ge 2$ la prima dà $a^n |\cos(b^n \theta_0)| \le C_1 (n + b(n - 1)) b^{-n}$, quindi $|\cos(b^n \theta_0)| \le C_1 (1 + b) n (ab)^{-n}$. La seconda dà $|\sin(b^n \theta_0)| \le 2 C_1 n (ab)^{-n}$. Poiché $ab > 1$, entrambi tendono a $0$ per $n \to \infty$, e questo contraddice $\cos^2 + \sin^2 = 1$.
:::

La dimostrazione usa solo la forma dei coefficienti: sono diversi da zero solo alle frequenze $b^k$, ben distanziate, e $T_{b^n - 1}$ taglia la serie tra due di esse. Il metodo segue Stein e Shakarchi [@steinshakarchi2003a, Capitolo 4]. L'esempio $\sum 2^{-k} \cos(3^k \pi x)$ di N3, con $ab = \frac32$, rientra nel teorema. La @fig:fwrk-weierstrass lo mostra con due ingrandimenti.

::: figure fig:fwrk-weierstrass {fig=n8-fwrk-weierstrass panels=3 width=1.0}
La funzione di Weierstrass $W(x) = \sum_{k \ge 0} 2^{-k} \cos(3^k \pi x)$, sommata fino a $k = 14$. (a)~Su $[-1, 1]$. (b)~Sul rettangolo di ampiezza $\frac29$ intorno a $x = 0.3$ indicato in (a). (c)~Sul rettangolo di ampiezza $\frac{2}{81}$ indicato in (b). Le altezze delle tre viste sono $4.00$, $1.52$ e $0.43$. Ogni ingrandimento di fattore $9$ riduce l'altezza di meno di $4$, e il grafico resta ugualmente irregolare.
:::

Con $ab = 1$ la stima $n (ab)^{-n} = n$ non tende più a $0$, e il fattore $\log N$ della @prop:fwrk-vallee-poussin toglie al teorema questo caso. Hardy dimostrò nel 1916 che $W$ non ha derivata finita in nessun punto per ogni reale $b > 1$ con $ab \ge 1$, con un ragionamento più fine [@hardy1916].

::: check chk:fwrk-nowhere
1. Calcola $\hat T_2(n)$ per ogni $n$, e controlla che $T_2(0) = 2 F_5(0) - F_2(0)$.
2. Nella dimostrazione del @thm:fwrk-nowhere, quali coefficienti moltiplica $T_{b^n - 1}$ per un numero strettamente compreso tra $0$ e $1$, e perché non è un problema?
3. Quando $ab < 1$, dove non vale la dimostrazione del @thm:fwrk-nowhere, e che cosa dice N3 in quel caso?
:::
