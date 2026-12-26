---
title: L'equazione funzionale
source: content/N5-complex-analysis/12-gamma-zeta/07-gz-functional-equation.md
source_hash: "851aeff3"
translator: agent
reviewed_by: ""
---

Riemann prolungò $\zeta$ all'intero piano nella sua memoria del 1859 [@riemann1859]. Diede due dimostrazioni e questa sezione segue la seconda. Usa una funzione theta e l'integrale gamma, e porta all'equazione funzionale, che mette in relazione $\zeta(s)$ con $\zeta(1 - s)$.

## La funzione theta

::: definition def:gz-theta (Funzione theta)
Per $t > 0$ la **funzione theta** è
$$ \theta(t) = \sum_{n = -\infty}^{\infty} e^{-\pi n^2 t} = 1 + 2 \sum_{n = 1}^{\infty} e^{-\pi n^2 t} . $$ {#eq:gz-theta}
:::

::: lean def:gz-theta
:::

La serie converge rapidamente e la stessa serie definisce una funzione olomorfa di $t$ nel semipiano $\operatorname{Re} t > 0$. Jacobi la scrisse nella variabile $\tau = it$, come $\sum e^{\pi i n^2 \tau}$ per $\operatorname{Im} \tau > 0$. Quando $t$ cresce verso $\infty$, $\theta(t) \to 1$. Quando $t$ decresce verso $0^+$ la funzione cresce, e il risultato seguente dice quanto.

::: proposition prop:gz-theta (Trasformazione della funzione theta)
Per ogni $t > 0$,
$$ \theta\Big( \frac1t \Big) = \sqrt t \, \theta(t) . $$ {#eq:gz-theta-transform}
:::

::: lean prop:gz-theta
:::

La dimostrazione usa la formula di sommazione di Poisson dell'analisi di Fourier, che N8 dimostra, e il fatto che la gaussiana $e^{-\pi x^2}$ è la trasformata di Fourier di se stessa. Il secondo fatto è un integrale lungo una curva, e l'@exr:gz-theta-proof ne dà i dettagli. La @fig:gz-theta mostra l'identità.

::: figure fig:gz-theta {fig=n5-gz-theta width=0.5}
La funzione theta $\theta(t)$ per $0.2 \le t \le 3$ (evidenziata), la funzione $\theta(1/t)$ (linea scura) e i punti nei valori $\sqrt t \, \theta(t)$, che stanno sulla seconda curva. Le due curve si incrociano in $t = 1$, dove $\theta(1) = \pi^{1/4}/\Gamma(\frac34) = 1.0864$.
:::

## L'integrale di Riemann e l'equazione funzionale

Per $\operatorname{Re} s > 0$ e $n \ge 1$, la sostituzione $u = \pi n^2 t$ nell'@eq:gz-euler-integral dà
$$ \pi^{-s/2} \, \Gamma\Big( \frac s2 \Big) \, \frac{1}{n^s} = \int_0^\infty e^{-\pi n^2 t} \, t^{s/2 - 1} \, dt . $$
Sia $\psi(t) = \sum_{n \ge 1} e^{-\pi n^2 t} = \frac12 (\theta(t) - 1)$. Per $\operatorname{Re} s > 1$ sommiamo queste identità su $n$. La somma degli integrali dei moduli è finita, quindi la somma e l'integrale si scambiano di posto, e
$$ \Lambda(s) = \pi^{-s/2} \, \Gamma\Big( \frac s2 \Big) \, \zeta(s) = \int_0^\infty \psi(t) \, t^{s/2 - 1} \, dt . $$ {#eq:gz-riemann-integral}
La funzione $\Lambda$ è la funzione zeta completata. L'@eq:gz-theta-transform dà $\psi(1/t) = \sqrt t \, \psi(t) + \frac12 (\sqrt t - 1)$. Poniamo $t = 1/u$ nella parte dell'integrale su $(0, 1)$ e poi usiamo questa relazione. I termini con $\frac12 (\sqrt u - 1)$ danno integrale $\frac{1}{s - 1} - \frac1s$, e così
$$ \Lambda(s) = \frac{1}{s - 1} - \frac{1}{s} + \int_1^\infty \psi(t) \big( t^{s/2} + t^{(1 - s)/2} \big) \frac{dt}{t} . $$ {#eq:gz-lambda}
Per $t \ge 1$ si ha $0 < \psi(t) \le \sum_{n \ge 1} e^{-\pi n t} \le 2 e^{-\pi t}$. Quindi l'ultimo integrale converge per ogni $s$, uniformemente sugli insiemi compatti, ed è una funzione intera di $s$, come nella dimostrazione della @prop:gz-gamma-holomorphic.

::: theorem thm:gz-functional-equation (Equazione funzionale)
La funzione $\Lambda$ si estende a una funzione meromorfa su $\mathbb C$ con poli semplici solo in $0$ e $1$, di residui $-1$ e $1$ rispettivamente, e
$$ \Lambda(s) = \Lambda(1 - s) . $$ {#eq:gz-functional-equation}
La funzione zeta si estende a una funzione meromorfa su $\mathbb C$ il cui unico polo è il polo semplice in $1$. Per ogni $s \ne 0, 1$,
$$ \zeta(1 - s) = 2 \, (2\pi)^{-s} \cos\Big( \frac{\pi s}{2} \Big) \, \Gamma(s) \, \zeta(s) . $$ {#eq:gz-asymmetric}
:::

::: proof
Il secondo membro dell'@eq:gz-lambda è meromorfo su $\mathbb C$ con i poli indicati. Non cambia quando si sostituisce $s$ con $1 - s$. Coincide con $\Lambda$ per $\operatorname{Re} s > 1$, quindi per il teorema d'identità (@thm:cif-identity) sull'insieme connesso $\mathbb C \setminus \{0, 1\}$ è l'unico prolungamento di $\Lambda$.

Inoltre $1/\Gamma$ è intera per il @cor:gz-gamma-no-zeros, quindi $\zeta(s) = \pi^{s/2} \Lambda(s) / \Gamma(\frac s2)$ è meromorfa su $\mathbb C$. In $s = 0$ il polo semplice di $\Lambda$ incontra il polo semplice di $\Gamma(\frac s2)$, quindi qui $\zeta$ è olomorfa. Il suo unico polo è in $1$.

Per l'@eq:gz-asymmetric, scriviamo l'@eq:gz-functional-equation come $\zeta(1 - s) = \pi^{1/2 - s} \, \Gamma(\frac s2) \, \zeta(s) / \Gamma(\frac{1 - s}{2})$. La formula di riflessione, cioè l'@eq:gz-reflection, in $z = \frac{1 - s}{2}$ dà $1/\Gamma(\frac{1 - s}{2}) = \Gamma(\frac{1 + s}{2}) \cos(\frac{\pi s}{2}) / \pi$. Poi il @thm:gz-duplication in $z = \frac s2$ dà $\Gamma(\frac s2) \Gamma(\frac{s + 1}{2}) = 2^{1 - s} \sqrt\pi \, \Gamma(s)$, e i fattori si combinano nell'@eq:gz-asymmetric.
:::

::: lean thm:gz-functional-equation
:::

## I valori nei numeri interi

In $s = 0$ si ha $\Lambda(s) \sim -\frac1s$ e $\Gamma(\frac s2) \sim \frac2s$, quindi $\zeta(0) = -\frac12$. In $s = -2k$ con $k \ge 1$ la funzione $1/\Gamma(\frac s2)$ ha uno zero semplice, e $\Lambda(-2k) = \Lambda(1 + 2k)$ è finita e non nulla. Quindi $\zeta$ ha zeri semplici in $-2, -4, -6$ e in tutti i numeri pari negativi. Sono gli zeri banali. La @fig:gz-zeta-real li mostra.

::: figure fig:gz-zeta-real {fig=n5-gz-zeta-real width=0.82}
(a) La funzione zeta sulla retta reale da $-10$ a $10$, troncata a $-3$ e $4$, con il polo in $1$, $\zeta(0) = -\frac12$ e $\zeta(2) = \frac{\pi^2}{6} = 1.645$. (b) I valori $100 \, \zeta(x)$ per $-10 \le x \le 0$, con gli zeri banali in $-2, -4, -6, -8$ e $-10$. Tra due di essi i valori di massimo e di minimo sono piccoli: $0.0092$ vicino a $-2.72$, $-0.0040$ vicino a $-4.94$, $0.0042$ vicino a $-7.08$ e $-0.0079$ vicino a $-9.17$.
:::

Nei numeri interi pari $2k \ge 2$ i numeri di Bernoulli della @prop:laur-bernoulli danno i valori. Per $|z| < 1$ sviluppiamo ogni termine dell'@eq:res-cot-series in serie geometrica:
$$ \pi \cot \pi z = \frac1z - 2 \sum_{k = 1}^{\infty} \zeta(2k) \, z^{2k - 1} . $$
Confrontiamo i coefficienti con l'@eq:laur-cot in $\pi z$. Questo dà
$$ \zeta(2k) = (-1)^{k + 1} \, \frac{2^{2k - 1} \pi^{2k}}{(2k)!} \, B_{2k} , $$ {#eq:gz-zeta-even}
quindi $\zeta(2) = \frac{\pi^2}{6}$, $\zeta(4) = \frac{\pi^4}{90}$ e $\zeta(6) = \frac{\pi^6}{945}$.

::: proposition prop:gz-zeta-bernoulli (La zeta nei numeri interi negativi)
Per ogni intero $n \ge 0$, con $B_1 = -\frac12$,
$$ \zeta(-n) = (-1)^n \, \frac{B_{n + 1}}{n + 1} . $$
:::

::: proof
Per $n = 0$ entrambi i membri valgono $-\frac12$. Per $n$ pari, $n \ge 2$, entrambi i membri valgono $0$, poiché $B_{n + 1} = 0$ per la @prop:laur-bernoulli. Per $n$ dispari, $n = 2k - 1$, poniamo $s = 2k$ nell'@eq:gz-asymmetric. Poiché $\cos \pi k = (-1)^k$ e $\Gamma(2k) = (2k - 1)!$, l'@eq:gz-zeta-even dà $\zeta(1 - 2k) = -\frac{B_{2k}}{2k}$.
:::

::: lean prop:gz-zeta-bernoulli
:::

## Dove stanno gli altri zeri

Per $\operatorname{Re} s > 1$ si ha $\zeta(s) \ne 0$ per il @thm:gz-euler-product. Per $\operatorname{Re} s < 0$ si ha $\Lambda(s) = \Lambda(1 - s) \ne 0$, poiché $\Gamma$ e $\zeta$ non hanno zeri in $\frac{1 - s}{2}$ e $1 - s$. Quindi gli unici zeri di $\zeta$ in $\operatorname{Re} s < 0$ sono gli zeri banali. Tutti gli altri zeri stanno nella striscia critica $0 \le \operatorname{Re} s \le 1$. Sono gli zeri di $\Lambda$, e si ha $\Lambda(s) = \Lambda(1 - s)$ e $\Lambda(\bar s) = \overline{\Lambda(s)}$. Quindi gli zeri nella striscia sono simmetrici rispetto all'asse reale e rispetto alla retta critica $\operatorname{Re} s = \frac12$.

::: check chk:gz-functional-equation
1. Usa l'@eq:gz-zeta-even e $B_8 = -\frac{1}{30}$ per calcolare $\zeta(8)$.
2. Usa la @prop:gz-zeta-bernoulli per calcolare $\zeta(-7)$.
3. Perché $\Lambda(\frac12 + it)$ è reale per $t$ reale?
:::
