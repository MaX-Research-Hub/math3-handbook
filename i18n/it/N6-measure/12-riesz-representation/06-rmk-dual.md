---
title: "Il duale di $C_0(X)$ e la convergenza debole"
source: content/N6-measure/12-riesz-representation/06-rmk-dual.md
source_hash: "d20c92eb"
translator: agent
reviewed_by: ""
---

Una funzione continua $f : X \to \mathbb{R}$ si annulla all'infinito se l'insieme $\{|f| \ge \varepsilon\}$ è compatto per ogni $\varepsilon > 0$. Queste funzioni formano lo spazio $C_0(X)$, munito della norma uniforme $\lVert f \rVert_X$. Su $\mathbb{R}$, $e^{-x^2}$ appartiene a $C_0(\mathbb{R})$ ma non a $C_c(\mathbb{R})$, e la costante $1$ non appartiene a nessuno dei due. Un limite uniforme di funzioni in $C_0(X)$ appartiene a $C_0(X)$: se $\lVert f - g \rVert_X < \varepsilon/2$, allora $\{|f| \ge \varepsilon\}$ è un sottoinsieme chiuso del compatto $\{|g| \ge \varepsilon/2\}$.

$C_c(X)$ è denso in $C_0(X)$. Sia $f \in C_0(X)$ e $\varepsilon > 0$, e prendi $\varphi$ con $\{|f| \ge \varepsilon\} \prec \varphi$. Allora $\varphi f \in C_c(X)$, e $|f - \varphi f| = (1 - \varphi) |f| < \varepsilon$ in ogni punto.

Un funzionale lineare limitato su $C_0(X)$ è un'applicazione lineare $\Lambda$ con $|\Lambda f| \le M \lVert f \rVert_X$ per qualche $M$. Il più piccolo di questi $M$ è la sua norma $\lVert \Lambda \rVert$. Gli integrali rispetto a misure con segno danno applicazioni di questo tipo. Per una misura con segno $\nu$ su $\mathcal{B}(X)$ (@def:radn-signed) con decomposizione di Jordan $\nu = \nu^+ - \nu^-$, poniamo $\int f \, d\nu = \int f \, d\nu^+ - \int f \, d\nu^-$. Chiamiamo $\nu$ una misura di Radon con segno se la sua variazione totale $|\nu| = \nu^+ + \nu^-$ è una misura di Radon.

::: theorem thm:rmk-dual (Il duale di $C_0(X)$)
Per una misura di Radon con segno $\nu$ su $X$, l'applicazione $\Lambda_\nu f = \int f \, d\nu$ è un funzionale lineare limitato su $C_0(X)$ con $\lVert \Lambda_\nu \rVert = |\nu|(X)$. Ogni funzionale lineare limitato su $C_0(X)$ è $\Lambda_\nu$ per una e una sola misura di Radon con segno $\nu$.
:::

Dimostriamo il teorema per i funzionali positivi, cioè quelli con $\Lambda f \ge 0$ per $f \ge 0$. Un funzionale positivo su $C_0(X)$ è limitato, e la sua misura è una misura di Radon finita $\mu$ con $\lVert \Lambda \rVert = \mu(X)$.

::: proof
Sia $\Lambda$ positivo su $C_0(X)$. Supponiamo che $\Lambda f$ non sia limitato sulle funzioni $f \ge 0$ con $\lVert f \rVert_X \le 1$. Allora esistono $f_n$ di questo tipo con $\Lambda f_n \ge 4^n$. La serie $g = \sum_n 2^{-n} f_n$ converge uniformemente, quindi $g \in C_0(X)$, e $g \ge 2^{-n} f_n$ dà $\Lambda g \ge 2^n$ per ogni $n$, il che è falso. Dunque $\Lambda f \le M$ per queste $f$, e $|\Lambda f| \le \Lambda f^+ + \Lambda f^- \le 2M \lVert f \rVert_X$ per ogni $f$.

Su $C_c(X)$ il funzionale è positivo, quindi il @thm:rmk-riesz dà una misura di Radon $\mu$ con $\Lambda f = \int f \, d\mu$ per $f \in C_c(X)$. Allora $\mu(X) = \sup \{\Lambda f : f \prec X\} \le \lVert \Lambda \rVert$. Dunque $\mu$ è finita, e $|\int f \, d\mu| \le \mu(X) \lVert f \rVert_X$ per $f \in C_0(X)$. I due funzionali limitati $\Lambda$ e $f \mapsto \int f \, d\mu$ coincidono sull'insieme denso $C_c(X)$, quindi coincidono su $C_0(X)$, e $\lVert \Lambda \rVert \le \mu(X)$. Un'altra misura di questo tipo rappresenterebbe $\Lambda$ su $C_c(X)$, quindi coinciderebbe con $\mu$ per il @thm:rmk-riesz.
:::

Un $\Lambda$ qualsiasi si decompone come $\Lambda = \Lambda^+ - \Lambda^-$ con $\Lambda^\pm$ positivi [@folland1999, Lemma 7.16]. Poniamo $\Lambda^+ f = \sup \{\Lambda g : 0 \le g \le f\}$ per $f \ge 0$, poniamo $\Lambda^+ f = \Lambda^+ f^+ - \Lambda^+ f^-$ in generale e poniamo $\Lambda^- = \Lambda^+ - \Lambda$. Le misure $\mu^\pm$ di $\Lambda^\pm$ danno $\nu = \mu^+ - \mu^-$. Infatti l'applicazione $\nu \mapsto \Lambda_\nu$ è un'isometria sui funzionali lineari limitati su $C_0(X)$, quindi $\nu$ è unica [@folland1999, Theorem 7.17].

## Convergenza debole

Il teorema identifica le misure di Radon finite con i funzionali positivi. Possiamo quindi dire che due misure sono vicine quando i loro integrali di funzioni continue sono vicini.

::: definition def:rmk-weak-convergence (Convergenza debole)
Siano $\mu$ e $\mu_1, \mu_2, \dots$ misure di Radon finite su $X$. La successione $\mu_n$ **converge debolmente** a $\mu$ se $\int f \, d\mu_n \to \int f \, d\mu$ per ogni funzione continua limitata $f : X \to \mathbb{R}$.
:::

Se si verifica solo con $f \in C_c(X)$, la convergenza si chiama vaga. La convergenza vaga permette alla massa di fuggire all'infinito: le $\delta_n$ su $\mathbb{R}$ tendono a $0$ vagamente, ma non debolmente (@exr:rmk-dirac-limit). Le somme di Riemann sono integrali rispetto a misure con un numero finito di atomi.

::: proposition prop:rmk-riemann-sums (Somme di Riemann come misure)
Sia $\mu_n = \frac1n (\delta_{1/n} + \delta_{2/n} + \dots + \delta_{n/n})$ su $[0, 1]$. Se $|f(x) - f(y)| \le L |x - y|$ su $[0, 1]$, allora
$$ \Big| \int f \, d\mu_n - \int_0^1 f \, dx \Big| \le \frac{L}{2n} . $$
Le misure $\mu_n$ convergono debolmente alla misura di Lebesgue su $[0, 1]$.
:::

::: proof
La differenza è $\sum_{k=1}^{n} \int_{(k-1)/n}^{k/n} (f(k/n) - f(x)) \, dx$. Ciascun termine ha valore assoluto al più $\int_{(k-1)/n}^{k/n} L (k/n - x) \, dx = L/(2n^2)$, e i termini sono $n$. Ora sia $f$ continua e $\varepsilon > 0$. È uniformemente continua, quindi la funzione $g$ che coincide con $f$ nei punti $j/N$ ed è lineare tra uno e l'altro soddisfa $\lVert f - g \rVert_X < \varepsilon$ per $N$ abbastanza grande. È di Lipschitz con qualche costante $L$, quindi la differenza per $f$ è minore di $2 \varepsilon + L/(2n)$.
:::

::: algorithm alg:rmk-weak (Integrale rispetto alla misura di una somma di Riemann)
1. data una funzione $f$ su $[0, 1]$ e $n \ge 1$
2. poni $s = 0$
3. per $k = 1, \dots, n$
4. | aggiungi $f(k/n)$ a $s$
5. restituisci $s/n$
:::

```go file=examples/N6/riesz/riesz.go region=weak
s := 0.0
for k := 1; k <= n; k++ {
    s += f(float64(k) / float64(n))
}
return s / float64(n)
```

La @fig:rmk-weak mostra le misure e gli errori. Per $f(x) = x^2$, con $L = 2$, l'errore è $\frac1{2n} + \frac1{6n^2}$, circa la metà della stima. Per $f(x) = \sin \pi x$ è vicino a $\pi/(6n^2)$, poiché $f(0) = f(1)$ rende la somma uguale a quella della regola dei trapezi.

::: figure fig:rmk-weak {fig=n6-rmk-weak width=0.95}
A sinistra: le misure $\mu_4$, $\mu_8$ e $\mu_{16}$ della @prop:rmk-riemann-sums, come aste nei punti $k/n$. A destra: gli errori $|\int f \, d\mu_n - \int_0^1 f \, dx|$ per $n = 4, 8, \dots, 1024$ su assi logaritmici, per $x^2$ e $\sin \pi x$, con le linee tratteggiate $\frac1{2n}$ e $\pi/(6n^2)$.
:::

La convergenza debole non implica la convergenza su ogni insieme di Borel. Ciascuna $\mu_n$ è concentrata sui punti razionali, quindi $\mu_n(\mathbb{Q} \cap [0, 1]) = 1$ per ogni $n$, mentre il limite assegna a questo insieme misura $0$.

::: check chk:rmk-dual
1. La funzione $f(x) = 1/(1 + x^2)$ appartiene a $C_0(\mathbb{R})$? E $\sin x$?
2. Sia $\Lambda f = 2 f(0)$ su $C_0(\mathbb{R})$. Trova la sua misura e $\lVert \Lambda \rVert$.
3. Trova il limite debole di $\frac12 (\delta_{-1/n} + \delta_{1/n})$ su $\mathbb{R}$.
:::
