---
title: La misura di Hausdorff
source: content/N6-measure/13-hausdorff/03-haus-measure.md
source_hash: "8906f76b"
translator: agent
reviewed_by: ""
---

Sia $\delta > 0$. Un δ-ricoprimento di un insieme $E \subseteq X$ è una famiglia finita o numerabile di insiemi $U_j$ con $E \subseteq \bigcup_j U_j$ e $\operatorname{diam} U_j \le \delta$ per ogni $j$.

::: definition def:haus-measure (Misura di Hausdorff)
Sia $s \ge 0$ e $E \subseteq X$. Per $\delta > 0$ sia
$$ \mathcal{H}^s_\delta(E) = \inf \Big\{ \sum_j (\operatorname{diam} U_j)^s : \{U_j\} \text{ è un } \delta\text{-ricoprimento di } E \Big\} , $$
dove si considerano solo gli $U_j$ non vuoti, $(\operatorname{diam} U)^0 = 1$ per ogni $U$ non vuoto, e $\inf \varnothing = \infty$. La **misura di Hausdorff** $s$-dimensionale di $E$ è
$$ \mathcal{H}^s(E) = \lim_{\delta \to 0} \mathcal{H}^s_\delta(E) = \sup_{\delta > 0} \mathcal{H}^s_\delta(E) . $$
:::

Un $\delta$ più piccolo ammette meno ricoprimenti, quindi $\mathcal{H}^s_\delta(E)$ cresce al diminuire di $\delta$, e il limite esiste in $[0, \infty]$. Non usiamo nessuna costante davanti alla somma, come in [@falconer2014] e in Mathlib. Alcuni testi moltiplicano per una costante in modo che $\mathcal{H}^n$ sia la misura di Lebesgue su $\mathbb{R}^n$. La @prop:haus-lebesgue-line dà una stima di questa costante; il suo valore esatto richiede la disuguaglianza isodiametrica, che enunciamo senza dimostrazione.

Perché $\delta$ deve tendere a $0$? Un insieme grande può tagliare le anse di una curva, come nella @fig:haus-delta. Gli insiemi piccoli devono seguire ogni ansa, e così le somme crescono verso la lunghezza.

::: figure fig:haus-delta {fig=n6-haus-delta width=0.95}
Il grafico di $g(x) = 0.25 \sin 3x + 0.08 \sin 11x$ su $[0, 3]$, di lunghezza circa $3.737$. A sinistra: la curva divisa in pezzi di diametro al più $\delta = 0.5$, da sinistra a destra, ciascuno il più lungo possibile. A destra: la somma dei diametri di questi pezzi in funzione di $\delta$, da $\delta = 1$ a $\delta = 0.01$. È una maggiorazione per $\mathcal{H}^1_\delta$ della curva. Cresce, con un piccolo calo, da $3.04$ a $3.736$, vicino alla lunghezza (tratteggiata).
:::

::: theorem thm:haus-properties (Le misure di Hausdorff sono misure di Borel)
Sia $X$ uno spazio metrico e $s \ge 0$.

1. Per ogni $\delta > 0$, $\mathcal{H}^s_\delta$ è una misura esterna su $X$, e lo è anche $\mathcal{H}^s$.
2. $\mathcal{H}^s$ è una misura esterna metrica. Quindi è una misura sugli insiemi di Borel di $X$.
3. I valori di $\mathcal{H}^s_\delta$ e $\mathcal{H}^s$ non cambiano se si ammettono solo insiemi chiusi $U_j$.
:::

::: proof
(1) La famiglia vuota ricopre $\varnothing$ e un ricoprimento di $B$ ricopre ogni $A \subseteq B$. Sia $E = \bigcup_i E_i$ e $\varepsilon > 0$. Prendiamo un δ-ricoprimento di ciascun $E_i$ con somma al più $\mathcal{H}^s_\delta(E_i) + \varepsilon 2^{-i}$. Insieme formano un δ-ricoprimento di $E$, quindi $\mathcal{H}^s_\delta(E) \le \sum_i \mathcal{H}^s_\delta(E_i) + \varepsilon \le \sum_i \mathcal{H}^s(E_i) + \varepsilon$. Facciamo tendere a $0$ prima $\varepsilon$ e poi $\delta$.

(2) Sia $\operatorname{dist}(A, B) > \delta$. Un insieme di diametro al più $\delta$ non può incontrare sia $A$ sia $B$. Quindi ogni δ-ricoprimento di $A \cup B$ si spezza in un δ-ricoprimento di $A$ e uno di $B$, e $\mathcal{H}^s_\delta(A \cup B) \ge \mathcal{H}^s_\delta(A) + \mathcal{H}^s_\delta(B)$. Facciamo tendere $\delta$ a $0$ e applichiamo il @thm:haus-metric-borel.

(3) La chiusura $\overline{U}$ di un insieme ha lo stesso diametro di $U$.
:::

Per $s = 1$ nel piano, $\mathcal{H}^1$ è la misura lineare dell'@exr:omeas-caratheodory-linear. Le misure esterne $\mathcal{H}^s_\delta$ possono non essere additive su insiemi distanti (@exr:haus-delta-not-metric), quindi nel punto (2) il limite è necessario.

::: proposition prop:haus-counting
$\mathcal{H}^0(E)$ è il numero di punti di $E$ se $E$ è finito, e $\infty$ se $E$ è infinito.
:::

::: proof
$\mathcal{H}^0_\delta(E)$ è il minor numero di insiemi di diametro al più $\delta$ che ricoprono $E$. Se $E$ ha $k$ punti e $\delta$ è minore della minima distanza fra due di essi, ciascun insieme di questo tipo contiene al più un punto. Quindi $\mathcal{H}^0_\delta(E) = k$, con i $k$ punti come ricoprimento. Un $E$ infinito ha sottoinsiemi di $k$ punti per ogni $k$, quindi $\mathcal{H}^0(E) \ge k$ per ogni $k$.
:::

Una funzione $f$ da $E \subseteq X$ in uno spazio metrico $Y$ è di Lipschitz con costante $L > 0$ se $d(f(x), f(y)) \le L \, d(x, y)$ per ogni $x, y \in E$. È un'isometria se $d(f(x), f(y)) = d(x, y)$, e una similitudine di rapporto $r > 0$ se $d(f(x), f(y)) = r \, d(x, y)$.

::: proposition prop:haus-lipschitz
Sia $f : E \to Y$ di Lipschitz con costante $L$ e $s \ge 0$. Allora $\mathcal{H}^s(f(E)) \le L^s \, \mathcal{H}^s(E)$. Se $f$ è un'isometria, allora $\mathcal{H}^s(f(E)) = \mathcal{H}^s(E)$.
:::

::: proof
Se $\{U_j\}$ è un δ-ricoprimento di $E$, gli insiemi $f(U_j \cap E)$ formano un $L\delta$-ricoprimento di $f(E)$ con $\operatorname{diam} f(U_j \cap E) \le L \operatorname{diam} U_j$. Quindi $\mathcal{H}^s_{L\delta}(f(E)) \le L^s \sum_j (\operatorname{diam} U_j)^s$, da cui $\mathcal{H}^s_{L\delta}(f(E)) \le L^s \mathcal{H}^s_\delta(E)$. Facendo tendere $\delta$ a $0$ si ottiene la prima disuguaglianza. Un'isometria ha un'inversa $f(E) \to E$ che è anch'essa un'isometria, il che dà la disuguaglianza opposta.
:::

::: proposition prop:haus-scaling
Se $f : E \to Y$ è una similitudine di rapporto $r$, allora $\mathcal{H}^s(f(E)) = r^s \, \mathcal{H}^s(E)$. In particolare $\mathcal{H}^s(rE + x) = r^s \, \mathcal{H}^s(E)$ per $E \subseteq \mathbb{R}^n$, $r > 0$ e $x \in \mathbb{R}^n$.
:::

::: proof
Usiamo la @prop:haus-lipschitz per $f$ con $L = r$, e per la sua inversa con $L = 1/r$.
:::

Confrontiamo ora $\mathcal{H}^n$ con la misura di Lebesgue $m_n$. Sia $\alpha_n = \pi^{n/2}/\Gamma(\frac n2 + 1)$ il volume della palla unitaria in $\mathbb{R}^n$ ($\Gamma$ è la funzione gamma di Eulero), quindi $\alpha_1 = 2$ e $\alpha_2 = \pi$.

::: proposition prop:haus-lebesgue-line
1. Su $\mathbb{R}$, $\mathcal{H}^1(E) = m^*(E)$ per ogni insieme $E$.
2. Su $\mathbb{R}^n$ con la distanza euclidea, $\mathcal{H}^n = \kappa_n m_n$ sugli insiemi di Borel, per una costante $\kappa_n = \mathcal{H}^n((0, 1]^n)$ con $1 \le \kappa_n \le n^{n/2}$.
:::

::: proof
(1) Un insieme $U \subseteq \mathbb{R}$ è contenuto in un intervallo di lunghezza $\operatorname{diam} U$, quindi $m^*(U) \le \operatorname{diam} U$. Per ogni δ-ricoprimento di $E$, $m^*(E) \le \sum_j m^*(U_j) \le \sum_j \operatorname{diam} U_j$, quindi $m^*(E) \le \mathcal{H}^1_\delta(E)$. Viceversa, prendiamo intervalli aperti $I_k$ che ricoprono $E$ con $\sum_k \ell(I_k) \le m^*(E) + \varepsilon$ (@eq:omeas-outer). Dividiamo ogni $I_k$ in un numero finito di intervalli di lunghezza al più $\delta$. Formano un δ-ricoprimento con la stessa somma, quindi $\mathcal{H}^1_\delta(E) \le m^*(E) + \varepsilon$.

(2) Le traslazioni sono isometrie, quindi $\mathcal{H}^n$ è una misura di Borel invariante per traslazioni per il @thm:haus-properties e la @prop:haus-lipschitz. Sia $Q = (0, 1]^n$. Dividiamo $Q$ in $k^n$ cubi di lato $1/k$ e diametro $\sqrt n/k$. Questo dà $\mathcal{H}^n_{\sqrt n/k}(Q) \le k^n (\sqrt n/k)^n = n^{n/2}$, quindi $\kappa_n \le n^{n/2}$. Un insieme $U$ di diametro $d$ è contenuto in un cubo chiuso di lato $d$, quindi $m_n^*(U) \le d^n$. Per ogni ricoprimento di $Q$, $1 = m_n(Q) \le \sum_j (\operatorname{diam} U_j)^n$, quindi $\kappa_n \ge 1$. Ora il @thm:omeas-translation-unique dà $\mathcal{H}^n = \kappa_n m_n$.
:::

La costante esatta è $\kappa_n = 2^n/\alpha_n$, quindi $\kappa_1 = 1$ e $\kappa_2 = 4/\pi \approx 1.273$. Enunciamo questo fatto senza dimostrazione. Una metà segue dalla disuguaglianza isodiametrica, che enunciamo anch'essa senza dimostrazione [@mattila1995, Capitolo 4]: un insieme di Borel $U \subseteq \mathbb{R}^n$ soddisfa $m_n(U) \le \alpha_n (\operatorname{diam} U/2)^n$, il volume di una palla con lo stesso diametro. Per un ricoprimento con insiemi chiusi $U_j$ si ottiene $\sum_j (\operatorname{diam} U_j)^n \ge \frac{2^n}{\alpha_n} \sum_j m_n(U_j)$, quindi $\kappa_n \ge 2^n/\alpha_n$. L'altra metà richiede un teorema di ricoprimento del tipo dimostrato nel Capitolo 10. I testi che vogliono $\mathcal{H}^n = m_n$ su $\mathbb{R}^n$ moltiplicano la @def:haus-measure per $\alpha_n/2^n$, come fa [@mattila1995].

La costante dipende dalla distanza. Con $d_\infty(x, y) = \max_i |x_i - y_i|$ su $\mathbb{R}^n$, un insieme di diametro $t$ è comunque contenuto in un cubo di lato $t$, e un cubo di lato $1/k$ ha diametro $1/k$. La dimostrazione del punto (2) dà allora $1 \le \kappa_n \le 1$, quindi $\mathcal{H}^n = m_n$ esattamente. È il caso che Mathlib dimostra (vedi le note).

::: example ex:haus-segment
Un segmento $S$ di lunghezza $\ell$ in $\mathbb{R}^n$ è l'immagine di $[0, \ell]$ tramite un'isometria. Per la @prop:haus-lipschitz e la @prop:haus-lebesgue-line, $\mathcal{H}^1(S) = m([0, \ell]) = \ell$.
:::

::: check chk:haus-measure
1. Calcola $\mathcal{H}^0(\{0, \frac12, 1\})$ e $\mathcal{H}^1(\{0, \frac12, 1\})$.
2. Calcola $\mathcal{H}^1$ del bordo del quadrato unitario in $\mathbb{R}^2$.
3. Con la distanza euclidea, calcola $\mathcal{H}^2$ del disco unitario, usando $\kappa_2 = 4/\pi$.
:::
