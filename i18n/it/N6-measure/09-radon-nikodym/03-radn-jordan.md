---
title: La decomposizione di Jordan
source: content/N6-measure/09-radon-nikodym/03-radn-jordan.md
source_hash: "8cd8dbb1"
translator: agent
reviewed_by: ""
---

Una decomposizione di Hahn $(P, N)$ suddivide $\nu$ in due misure. La prima vede solo $P$, la seconda solo $N$.

::: definition def:radn-mutually-singular (Misure mutuamente singolari)
Due misure $\lambda_1$ e $\lambda_2$ su $\mathcal{A}$ sono **mutuamente singolari** se esiste un insieme $E \in \mathcal{A}$ tale che $\lambda_1(E) = 0$ e $\lambda_2(X \setminus E) = 0$. Scriviamo $\lambda_1 \perp \lambda_2$.
:::

Quindi $\lambda_1$ vive su $X \setminus E$ e $\lambda_2$ vive su $E$. La relazione è simmetrica: l'insieme $X \setminus E$ mostra che $\lambda_2 \perp \lambda_1$. Per esempio $m \perp \delta_0$ su $\mathbb{R}$, con $E = \{0\}$, e quindi anche $\delta_0 \perp m$.

::: theorem thm:radn-jordan (Decomposizione di Jordan)
Sia $\nu$ una misura con segno su $(X, \mathcal{A})$ con una decomposizione di Hahn $(P, N)$. Allora
$$ \nu^+(A) = \nu(A \cap P) , \qquad \nu^-(A) = -\nu(A \cap N) \qquad (A \in \mathcal{A}) $$ {#eq:radn-jordan}
sono misure finite con $\nu = \nu^+ - \nu^-$ e $\nu^+ \perp \nu^-$, e sono l'unica coppia con queste proprietà. Se $\nu = \lambda_1 - \lambda_2$ con $\lambda_1$ e $\lambda_2$ misure finite qualsiasi, allora $\nu^+ \le \lambda_1$ e $\nu^- \le \lambda_2$.
:::

::: proof
L'applicazione $A \mapsto \nu(A \cap P)$ è numerabilmente additiva ed è $\ge 0$ perché $P$ è positivo. Quindi $\nu^+$ è una misura finita, e così $\nu^-$. Poiché $A$ è l'unione disgiunta di $A \cap P$ e $A \cap N$, si ha $\nu(A) = \nu^+(A) - \nu^-(A)$. Inoltre $\nu^+(N) = 0$ e $\nu^-(P) = 0$, quindi $\nu^+ \perp \nu^-$. Se $\nu = \lambda_1 - \lambda_2$, allora
$$ \nu^+(A) = \lambda_1(A \cap P) - \lambda_2(A \cap P) \le \lambda_1(A \cap P) \le \lambda_1(A) , $$
e nello stesso modo $\nu^-(A) \le \lambda_2(A)$. L'@exr:radn-jordan-proof dimostra l'unicità.
:::

La coppia $(\nu^+, \nu^-)$ è la **decomposizione di Jordan di una misura con segno** $\nu$. Per l'unicità nel @thm:radn-hahn, non dipende dalla scelta di $(P, N)$.

::: definition def:radn-total-variation (Variazione totale)
La **misura di variazione totale** di una misura con segno $\nu$ è $|\nu| = \nu^+ + \nu^-$.
:::

Allora $|\nu(A)| \le \nu^+(A) + \nu^-(A) = |\nu|(A)$, e un insieme $A$ è di misura nulla per $\nu$ esattamente quando $|\nu|(A) = 0$. Il numero $|\nu|(X) = \nu(P) - \nu(N)$ è la variazione totale di $\nu$. Quando $\nu$ ha una densità, anche le sue parti hanno densità.

::: proposition prop:radn-density-parts
Sia $f$ integrabile rispetto a $\mu$ e sia $\nu = f \cdot \mu$. Allora $\nu^+ = f^+ \cdot \mu$, $\nu^- = f^- \cdot \mu$ e $|\nu| = |f| \cdot \mu$.
:::

::: proof
Prendi la decomposizione di Hahn $P = \{f \ge 0\}$ e $N = \{f < 0\}$. Allora $\nu^+(A) = \int_{A \cap P} f \, d\mu = \int_A f^+ \, d\mu$ e $\nu^-(A) = -\int_{A \cap N} f \, d\mu = \int_A f^- \, d\mu$. Somma le due espressioni, con $f^+ + f^- = |f|$.
:::

Per la misura della @fig:radn-opening, $\nu^+([0, x]) = \int_0^x f^+ \, dm$ e $\nu^-([0, x]) = \int_0^x f^- \, dm$ sono tracciate nella @fig:radn-jordan. Con lo zero $x_0 \approx 0.551$ della @sec:radn-signed e $\sin \pi x_0 = \sqrt{1 - 1/(4\pi^2)}$, le masse totali sono $\nu^+(X) = 3 \sin \pi x_0 + \frac32 x_0 \approx 3.788$ e $\nu^-(X) = \nu^+(X) - \frac32 \approx 2.288$. Quindi $|\nu|(X) \approx 6.076$.

::: figure fig:radn-jordan {fig=n6-radn-jordan width=0.95}
La decomposizione di Jordan di $\nu = f \cdot m$, con $f(x) = \pi \cos \pi x + \frac12$ su $[0, 3]$. Le curve $x \mapsto \nu^+([0, x])$ e $x \mapsto \nu^-([0, x])$ sono crescenti, e ciascuna è piatta dove l'altra cresce. La loro differenza è $F(x) = \sin \pi x + \frac{x}{2}$(linea tratteggiata), e la loro somma è $x \mapsto |\nu|([0, x])$, che termina in $6.076$.
:::

Le curve della @fig:radn-jordan sono le funzioni crescenti $p$ e $n$ di N3. Il risultato seguente lo afferma per ogni misura con segno su $\mathbb{R}$.

::: proposition prop:radn-distribution-jordan (Le due decomposizioni di Jordan)
Sia $\nu$ una misura con segno su $\mathcal{B}(\mathbb{R})$, $F(x) = \nu((-\infty, x])$ e $a < b$. Allora $F \in BV[a, b]$, e le funzioni $v$, $p$ e $n$ del @thm:bv-jordan sono $v(x) = |\nu|((a, x])$, $p(x) = \nu^+((a, x])$ e $n(x) = \nu^-((a, x])$.
:::

::: proof
Sia $a = t_0 < \dots < t_k = x$ e $I_i = (t_{i-1}, t_i]$. Allora
$$ \sum_{i=1}^{k} |F(t_i) - F(t_{i-1})| = \sum_{i=1}^{k} |\nu(I_i)| \le \sum_{i=1}^{k} |\nu|(I_i) = |\nu|((a, x]) . $$
Quindi $F \in BV[a, b]$ e $v(x) \le |\nu|((a, x])$. Per la disuguaglianza opposta, osserviamo che $F$ è continua a destra per la continuità dall'alto. La dimostrazione della @prop:bv-variation-continuous per il lato destro mostra allora che $v$ è continua a destra, e così $p$ e $n$. Per il @thm:omeas-stieltjes sono le funzioni di ripartizione di misure finite $\mu_p$ e $\mu_n$ su $(a, b]$. Poiché $F(x) - F(a) = p(x) - n(x)$, le misure finite $\nu^+ + \mu_n$ e $\mu_p + \nu^-$ coincidono su ogni intervallo $(s, t] \subseteq (a, b]$. Per il @thm:salg-uniqueness coincidono su tutti gli insiemi di Borel di $(a, b]$. Quindi lì $\nu = \mu_p - \mu_n$. Le restrizioni di $\nu^\pm$ a $(a, b]$ sono la decomposizione di Jordan della restrizione di $\nu$, quindi il @thm:radn-jordan dà $\nu^+ \le \mu_p$ e $\nu^- \le \mu_n$. Dunque $|\nu|((a, x]) \le p(x) + n(x) = v(x)$. Infine $p$ e $n$ si ricavano da $p - n = F - F(a)$ e $p + n = v$.
:::

::: check chk:radn-jordan
1. Trova $\nu^+$, $\nu^-$ e $|\nu|$ per $\nu = \delta_0 - 2\delta_1$.
2. La funzione $\nu \mapsto |\nu|(X)$ è una norma sulle misure con segno su $\mathcal{A}$?
3. Sia $\nu = f \cdot m$ su $[0, 1]$ con $f(x) = 2x - 1$. Trova $|\nu|([0, 1])$.
:::
