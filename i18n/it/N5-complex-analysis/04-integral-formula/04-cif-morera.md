---
title: Il teorema di Morera e i limiti
source: content/N5-complex-analysis/04-integral-formula/04-cif-morera.md
source_hash: "ab33d37d"
translator: agent
reviewed_by: ""
---

Il teorema di Goursat dice che l'integrale di una funzione olomorfa lungo il bordo di ogni triangolo è $0$. Il viceversa vale per le funzioni continue, ed è lo strumento che mostra che i limiti di funzioni olomorfe sono olomorfi.

## Il teorema di Morera

::: theorem thm:cif-morera (Teorema di Morera)
Sia $U$ un insieme aperto e $f \colon U \to \mathbb{C}$ continua. Supponi che $\oint_{\partial T} f(z) \, dz = 0$ per ogni triangolo chiuso $T \subseteq U$. Allora $f$ è olomorfa su $U$.
:::

::: proof
L'olomorfia è una proprietà in ogni punto, quindi basta dimostrarla su ogni disco $D \subseteq U$. Un disco è stellato rispetto al suo centro, quindi per il @cor:cint-primitive-star la funzione $f$ ha una primitiva $F$ su $D$, con $F' = f$. Allora $F$ è olomorfa su $D$, e per il @cor:cif-smooth la sua derivata $f$ è anch'essa olomorfa.
:::

::: lean thm:cif-morera
:::

Questo è il **teorema di Morera**. Insieme al teorema di Goursat dice che una funzione continua è olomorfa esattamente quando i suoi integrali lungo triangoli piccoli si annullano. A differenza della derivabilità complessa, questa condizione riguarda gli integrali, e gli integrali si comportano bene rispetto ai limiti.

::: example ex:cif-morera-line (Una retta non conta)
Sia $f$ continua su un disco $D$ centrato in un punto reale e olomorfa su $D \setminus \mathbb{R}$. Allora $f$ è olomorfa su $D$. Sia $T \subseteq D$ un triangolo chiuso che incontra l'asse reale, e siano $T_\varepsilon^{\pm}$ le parti di $T$ con $\pm \operatorname{Im} z \ge \varepsilon$. Ciascuna parte è un poligono convesso contenuto nell'aperto convesso $D \cap \{ \pm \operatorname{Im} z > 0 \}$, dove $f$ è olomorfa, quindi l'integrale lungo il suo bordo è $0$ per il @thm:cint-cauchy-disc. Per $\varepsilon \to 0$, questi integrali tendono agli integrali lungo i bordi delle parti di $T$ sopra e sotto l'asse, per la continuità uniforme di $f$ su $T$. La loro somma è $\oint_{\partial T} f$, poiché i due percorsi lungo l'asse si cancellano. Così il teorema di Morera si applica. Il Capitolo 8 usa questo fatto per il principio di riflessione.
:::

## Convergenza uniforme locale

La serie geometrica $\sum_n z^n$ converge a $1/(1 - z)$ su $\mathbb{D}$, ma non uniformemente: per ogni $n$ l'errore $|z|^n / |1 - z|$ non è limitato su $\mathbb{D}$. Su ogni disco più piccolo $\bar D(0, \rho)$ con $\rho < 1$ l'errore è al più $\rho^n/(1 - \rho)$, che tende a $0$. La @fig:cif-weierstrass mostra questo sul segmento reale. Una convergenza di questo tipo è quella naturale per le funzioni olomorfe.

::: figure fig:cif-weierstrass {fig=n5-cif-weierstrass width=0.62}
L'errore $x^n/(1 - x)$ della somma parziale $1 + x + \dots + x^{n-1}$ della serie geometrica in $x \in [0, 1)$, per $n = 4$, $8$ e $16$. Sulla parte colorata $[0, 0.8]$ l'errore massimo è $0.8^n/0.2$, che tende a $0$. Vicino a $1$ l'errore non è limitato, per ogni $n$.
:::

::: definition def:cif-locally-uniform (Convergenza uniforme locale)
Sia $U \subseteq \mathbb{C}$ aperto, e siano $f_n$ e $f$ funzioni su $U$. La successione $(f_n)$ ha **convergenza uniforme locale** a $f$ su $U$ se converge uniformemente a $f$ su ogni compatto $K \subseteq U$ (@def:nsp-uniform-convergence). Una serie converge localmente uniformemente quando lo fanno le sue somme parziali.
:::

::: lean def:cif-locally-uniform
:::

Basta verificare la convergenza uniforme su un disco chiuso centrato in ogni punto. Un compatto $K \subseteq U$ è coperto dai dischi aperti centrati nei suoi punti la cui chiusura sta in $U$ e su cui la successione converge uniformemente. Un numero finito di essi copre $K$, e la convergenza uniforme su un numero finito di insiemi è la convergenza uniforme sulla loro unione.

::: theorem thm:cif-weierstrass (Teorema di Weierstrass sui limiti)
Sia $U$ aperto, siano $f_n$ olomorfe su $U$, e sia $f_n \to f$ localmente uniformemente su $U$. Allora $f$ è olomorfa su $U$, e per ogni $k \ge 1$ le derivate $f_n^{(k)}$ convergono localmente uniformemente a $f^{(k)}$ su $U$.
:::

::: proof
Il limite $f$ è continuo su ogni disco chiuso contenuto in $U$, come limite uniforme di funzioni continue (@thm:nsp-uniform-limit), quindi è continuo su $U$. Sia $T \subseteq U$ un triangolo chiuso. Il suo bordo è compatto, quindi $f_n \to f$ uniformemente su di esso, e per la @prop:cint-uniform-limit e il @thm:cint-goursat,
$$ \oint_{\partial T} f(z) \, dz = \lim_{n \to \infty} \oint_{\partial T} f_n(z) \, dz = 0 . $$
Per il @thm:cif-morera, $f$ è olomorfa.

Per le derivate, sia $\bar D(a, 2\rho) \subseteq U$, e sia $\varepsilon_n$ il valore massimo di $|f_n - f|$ su quel disco chiuso. Per $|z - a| \le \rho$, il disco chiuso $\bar D(z, \rho)$ sta in $\bar D(a, 2\rho)$. La stima di Cauchy @eq:cif-estimates per $f_n - f$ su $C(z, \rho)$ dà
$$ |f_n'(z) - f'(z)| \le \frac{\varepsilon_n}{\rho} \to 0 . $$
Quindi $f_n' \to f'$ uniformemente su $\bar D(a, \rho)$, e quindi localmente uniformemente su $U$. Applica questo a $f_n'$ al posto di $f_n$ e procedi per induzione su $k$.
:::

::: lean thm:cif-weierstrass
:::

Il teorema non ha un analogo sulla retta reale. Per il teorema di Weierstrass in N3 (@thm:sw-weierstrass), la funzione $|x|$ su $[-1, 1]$ è un limite uniforme di polinomi, e non ha derivata in $0$. I limiti uniformi di funzioni reali derivabili possono non essere derivabili in nessun punto. Per le funzioni olomorfe il limite conserva tutta la struttura.

::: corollary cor:cif-series (Serie di funzioni olomorfe)
Siano $f_n$ olomorfe su $U$, e supponi che ogni punto di $U$ abbia un disco chiuso $\bar D \subseteq U$ con $\sum_n \max_{\bar D} |f_n| < \infty$. Allora $f = \sum_n f_n$ è olomorfa su $U$, e $f^{(k)} = \sum_n f_n^{(k)}$ per ogni $k$.
:::

::: proof
Per il criterio di Weierstrass la serie converge uniformemente su ognuno di questi dischi, quindi localmente uniformemente. Applica il @thm:cif-weierstrass alle somme parziali.
:::

::: lean cor:cif-series
:::

::: example ex:cif-zeta (La funzione zeta)
Per un intero $n \ge 1$ poni $n^{-z} = e^{-z \ln n}$, una funzione intera con $|n^{-z}| = n^{-\operatorname{Re} z}$. Sul semipiano $\operatorname{Re} z \ge \sigma$ con $\sigma > 1$, i termini sono limitati da $n^{-\sigma}$, e $\sum_n n^{-\sigma} < \infty$. Ogni punto del semipiano $\operatorname{Re} z > 1$ ha un disco chiuso contenuto in un semipiano di questo tipo. Quindi per il @cor:cif-series,
$$ \zeta(z) = \sum_{n = 1}^{\infty} \frac{1}{n^z} $$
è olomorfa per $\operatorname{Re} z > 1$, con $\zeta'(z) = -\sum_n (\ln n) \, n^{-z}$. Il Capitolo 12 estende $\zeta$ a $\mathbb{C} \setminus \{1\}$.
:::

## Funzioni definite da integrali

Molte funzioni sono integrali che dipendono da un parametro: le trasformate di Laplace e di Fourier, e la funzione gamma del Capitolo 12. Il teorema di Morera mostra che sono olomorfe rispetto al parametro.

::: proposition prop:cif-integral-holomorphic (Integrali con parametro olomorfo)
Sia $U$ aperto, sia $[\alpha, \beta]$ un intervallo compatto, e sia $\varphi \colon [\alpha, \beta] \times U \to \mathbb{C}$ continua, con $z \mapsto \varphi(t, z)$ olomorfa su $U$ per ogni $t$. Allora
$$ F(z) = \int_\alpha^\beta \varphi(t, z) \, dt $$
è olomorfa su $U$.
:::

::: proof
Su un disco chiuso $\bar D \subseteq U$, la funzione $\varphi$ è uniformemente continua sul compatto $[\alpha, \beta] \times \bar D$ (@thm:mcont-heine-cantor), quindi $F$ è continua su $\bar D$, e quindi su $U$. Sia $T \subseteq U$ un triangolo chiuso. Ciascun lato di $\partial T$ è un segmento $z(s)$, $0 \le s \le 1$, e sul quadrato $[\alpha, \beta] \times [0, 1]$ la funzione $\varphi(t, z(s)) z'(s)$ è continua. Per il teorema di Fubini (@thm:fubini-box), applicato alla parte reale e a quella immaginaria, si può cambiare l'ordine degli integrali:
$$ \oint_{\partial T} F(z) \, dz = \int_\alpha^\beta \oint_{\partial T} \varphi(t, z) \, dz \, dt = 0 , $$
per il @thm:cint-goursat, per ogni $t$. Quindi $F$ è olomorfa per il @thm:cif-morera.
:::

::: lean prop:cif-integral-holomorphic
:::

Per esempio, $F(z) = \int_0^1 e^{tz} \, dt$ è intera. Per $z \neq 0$ vale $(e^z - 1)/z$, quindi questo quoziente si estende a una funzione intera con valore $1$ in $0$.

::: check chk:cif-morera
1. La successione $f_n(z) = z^n$ converge localmente uniformemente su $\mathbb{D}$? Su $\bar{\mathbb{D}}$? Qual è il limite su $\mathbb{D}$?
2. Dimostra che $\sum_{n \ge 1} z^n / n^2$ è olomorfa su $\mathbb{D}$, e scrivi la sua derivata come serie.
3. Sia $f(x) = \sum_{n \ge 1} 2^{-n} \cos(4^n x)$ su $\mathbb{R}$. Perché il @thm:cif-weierstrass non mostra che $f$ è derivabile?
:::
