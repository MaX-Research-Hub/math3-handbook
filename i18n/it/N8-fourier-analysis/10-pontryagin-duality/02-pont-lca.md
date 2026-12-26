---
title: Gruppi abeliani localmente compatti
source: content/N8-fourier-analysis/10-pontryagin-duality/02-pont-lca.md
source_hash: "baa00824"
translator: agent
reviewed_by: ""
---

Un [[topological-group|gruppo topologico]] è un gruppo con una topologia per la quale le operazioni di gruppo sono continue (@def:spq-topological-group). Per integrare servono molte funzioni a supporto compatto, quindi chiediamo che lo spazio sia [[locally-compact|localmente compatto]].

::: definition def:pont-lca (Gruppo LCA)
Un **gruppo abeliano localmente compatto**, o gruppo LCA, è un gruppo topologico abeliano la cui topologia è di Hausdorff e localmente compatta.
:::

::: lean def:pont-lca
:::

Scrivi $G$ additivamente, con elemento neutro $0$. La traslata di una funzione $f$ su $G$ di $h \in G$ è $\tau_h f(x) = f(x - h)$.

Il **gruppo della circonferenza** $\mathbb{T}$ è il gruppo $\mathbb{R}/2\pi\mathbb{Z}$ con la topologia quoziente. L'applicazione $\theta \mapsto e^{i\theta}$ lo identifica con il gruppo dei numeri complessi di modulo $1$ con la moltiplicazione, che è il gruppo della circonferenza di A3, *Gruppi*, e di N6, *Misura*. Per i punti di $\mathbb{T}$ usiamo gli angoli. Per i valori di un'onda usiamo il numero complesso, quindi un'applicazione in $\mathbb{T}$ è una funzione a valori di modulo $1$.

::: example ex:pont-groups (Esempi)
1. I gruppi $\mathbb{R}^n$, $\mathbb{T}$ e $\mathbb{Z}$ sono gruppi LCA. Lo è anche ogni gruppo abeliano con la topologia discreta, per esempio uno finito.
2. Se $G$ e $H$ sono gruppi LCA, lo è anche $G \times H$. Un esempio è il toro $\mathbb{T}^m$.
3. Qualsiasi prodotto di gruppi abeliani compatti, come $\mathbb{T}^{\mathbb{N}}$, è un gruppo abeliano compatto per il teorema di Tychonoff (@thm:tych-tychonoff).
4. I gruppi $\mathbb{R}^{\mathbb{N}}$ e $\mathbb{Q}$ con le loro topologie usuali non sono localmente compatti. Con la topologia discreta $\mathbb{Q}$ è un gruppo LCA.
5. Per ogni primo $p$ la teoria dei numeri usa il campo $\mathbb{Q}_p$ dei numeri $p$-adici. Il suo gruppo additivo è un gruppo LCA. Niente di quello che segue dipende da questo esempio.
:::

La @fig:pont-groups mostra i quattro gruppi della Sezione 10.1.

::: figure fig:pont-groups {fig=n8-pont-groups width=0.95}
I gruppi $\mathbb{R}$ e $\mathbb{Z}$ (a sinistra) e $\mathbb{T}$ e $\mathbb{Z}/8\mathbb{Z}$ (a destra), con un intorno di $0$ colorato. In $\mathbb{R}$ e $\mathbb{T}$ è formato dai punti a distanza minore di $\frac12$. Nei gruppi discreti il punto $0$ è aperto.
:::

## La misura di Haar

Per il @thm:rmk-haar ogni gruppo LCA $G$ ha una [[haar-measure|misura di Haar]] $\mu$, una misura di Radon $\mu \ne 0$ tale che $\mu(h + E) = \mu(E)$. Ogni altra misura di Haar è $c\mu$ con $c > 0$. N6 enuncia questo teorema senza dimostrazione [@haar1933; @weil1940], e così facciamo anche noi. Nei nostri esempi la misura è esplicita. Prendiamo la misura di Lebesgue su $\mathbb{R}^n$, la misura $\frac{d\theta}{2\pi}$ su $\mathbb{T}$ e la misura di conteggio su un gruppo discreto, salvo diversa indicazione. Scrivi $dx$ per una misura di Haar fissata di $G$ e $L^p(G)$ per i suoi spazi complessi $L^p$.

Ne seguono tre fatti.

- Un insieme aperto non vuoto $U$ ha $\mu(U) > 0$. Altrimenti ogni insieme compatto, ricoperto da un numero finito di traslati di $U$, avrebbe misura $0$, e per regolarità $\mu = 0$. Quindi due funzioni continue che coincidono quasi ovunque sono uguali.
- La misura è invariante per $x \mapsto -x$. Infatti $E \mapsto \mu(-E)$ è una misura di Haar, quindi è $c\mu$. Se $K$ è un intorno compatto di $0$, allora $E = K \cup (-K)$ soddisfa $0 < \mu(E) = \mu(-E) = c\mu(E) < \infty$, e quindi $c = 1$.
- Se un punto ha misura positiva, allora $G$ è discreto. Tutti i punti hanno allora la stessa massa, quindi un insieme compatto, che ha misura finita, è finito. Un certo intorno di $0$ è allora uno spazio di Hausdorff finito, e $\{0\}$ è aperto.

Scrivi $C_c(G)$ per le funzioni complesse $f + ig$ con $f, g$ continue a supporto compatto. Sono dense in $L^1(G)$ per il @thm:rmk-cc-dense.

::: lemma lem:pont-translation (La traslazione è continua) {lean="none: Mathlib has no continuity of translation in L1 of a locally compact group"}
1. Sia $f \in C_c(G)$ e $\varepsilon > 0$. Esiste un intorno $U$ di $0$ tale che $|f(x - h) - f(x)| < \varepsilon$ per ogni $x \in G$ e $h \in U$.
2. Sia $f \in L^1(G)$. Allora $h \mapsto \tau_h f$ è un'applicazione continua da $G$ a $L^1(G)$, e $\lVert \tau_h f \rVert_1 = \lVert f \rVert_1$.
:::

::: proof
1. Sia $A = \operatorname{supp} f$ e sia $W$ un intorno compatto di $0$. Per $h \in W$ la differenza è nulla tranne che per $x$ nell'insieme compatto $A' = A \cup (A + W)$. L'insieme delle coppie $(x, h)$ con $|f(x - h) - f(x)| < \varepsilon$ è aperto e contiene $A' \times \{0\}$. Per il lemma del tubo (@thm:tcpt-tube) contiene $A' \times U$ per un intorno $U \subseteq W$ di $0$.
2. Le norme coincidono poiché la misura è invariante. Se $f \in C_c(G)$, la parte 1 dà $\lVert \tau_h f - f \rVert_1 \le \varepsilon \mu(A')$ per $h \in U$. Per una $f$ qualsiasi esiste $g \in C_c(G)$ con $\lVert f - g \rVert_1 < \varepsilon$, e allora $\lVert \tau_h f - f \rVert_1 \le 2\varepsilon + \lVert \tau_h g - g \rVert_1$. La continuità in un $h_0$ segue da $\lVert \tau_h f - \tau_{h_0} f \rVert_1 = \lVert \tau_{h - h_0} f - f \rVert_1$.
:::

## Convoluzione

Su $\mathbb{R}^n$ la convoluzione di due funzioni integrabili è definita per il teorema di Fubini (@thm:fub-fubini). Questo teorema richiede misure σ-finite, e questa ipotesi non vale per esempio su $\mathbb{R}$ con la topologia discreta. Cominciamo quindi con $C_c(G)$, dove l'integrale è un limite di somme finite, ed estendiamo per densità.

::: lemma lem:pont-sums (Convoluzione come limite di somme) {lean="none: Mathlib has no approximation of a convolution by sums on a locally compact group"}
Siano $f, g \in C_c(G)$. Allora $(f * g)(x) = \int_G f(x - y) g(y) \, dy$ definisce una funzione $f * g \in C_c(G)$. Per ogni $\varepsilon > 0$ e per ogni intorno $V$ di $0$ esistono punti $y_1, \dots, y_m$ e funzioni $h_1, \dots, h_m \in C_c(G)$ con $h_j \ge 0$, $\operatorname{supp} h_j \subseteq y_j + V$ e $\sum_j h_j = 1$ su $\operatorname{supp} g$, tali che
$$ \Big\lVert f * g - \sum_{j=1}^m c_j \, \tau_{y_j} f \Big\rVert_1 \le \varepsilon , \qquad c_j = \int_G g h_j \, dy . $$ {#eq:pont-sums}
:::

::: proof
Siano $A$ e $B$ i supporti di $f$ e $g$, e sia $\delta > 0$. Prendi $U$ dalla parte 1 del @lem:pont-translation per $f$ e $\delta$. Allora $|f(x - h - y) - f(x - y)| < \delta$ per $h \in U$, quindi $f * g$ è continua. È nulla fuori dall'insieme compatto $A + B$. Sia $W$ un intorno compatto di $0$ contenuto in $U \cap V$. Un numero finito degli interni di $y + W$, con $y \in B$, ricopre $B$, e la @prop:rmk-partition-unity dà funzioni $h_j$ con somma $1$ su $B$ e supporto in $y_j + W$. Per $y \in y_j + W$ vale $|f(x - y) - f(x - y_j)| < \delta$. Perciò
$$ \Big| (f * g)(x) - \sum_j c_j f(x - y_j) \Big| \le \sum_j \int_G |f(x - y) - f(x - y_j)| \, |g(y)| \, h_j(y) \, dy \le \delta \lVert g \rVert_1 $$
per ogni $x$. Entrambe le funzioni nel primo membro sono nulle fuori da $A + B$, poiché $y_j \in B$. Quindi la norma nell'@eq:pont-sums è al più $\delta \lVert g \rVert_1 \, \mu(A + B)$, e basta scegliere $\delta$ piccolo.
:::

::: proposition prop:pont-l1-algebra (L'algebra $L^1(G)$) {lean="none: Mathlib has no convolution algebra L1 of a locally compact group"}
1. Per $f, g \in C_c(G)$ vale $f * g = g * f$ e $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$. Il prodotto si estende in un unico modo a un prodotto continuo su $L^1(G)$, e $L^1(G)$ è allora un'[[banach-algebra|algebra di Banach]] commutativa.
2. Se $f \in L^1(G)$ e $g \in C_c(G)$, allora $f * g$ è la funzione continua $x \mapsto \int_G f(y) g(x - y) \, dy$.
3. L'algebra $L^1(G)$ ha un'unità se e solo se $G$ è discreto.
:::

::: proof
1. La sostituzione $y \mapsto x - y$ dà $f * g = g * f$. Nell'@eq:pont-sums vale $\sum_j |c_j| \le \int |g| \sum_j h_j = \lVert g \rVert_1$, quindi $\lVert f * g \rVert_1 \le \varepsilon + \lVert g \rVert_1 \lVert f \rVert_1$ per ogni $\varepsilon$. Un'applicazione bilineare limitata sul sottospazio denso $C_c(G)$ si estende a $L^1(G)$, e la maggiorazione e la commutatività passano al limite. Siano $f, g, k \in C_c(G)$. La dimostrazione del @lem:pont-sums dà punti $z_l$ e numeri $d_l$ che servono sia per $(f * g) * k$ sia per $g * k$. Poiché $f * \tau_z g = \tau_z (f * g)$, sia $(f * g) * k$ sia $f * (g * k)$ sono limiti delle somme $\sum_l d_l \tau_{z_l} (f * g)$. Quindi il prodotto è associativo.
2. Sia $f_n \in C_c(G)$ con $f_n \to f$ in $L^1(G)$. Le funzioni $f_n * g$ convergono in $L^1(G)$ a $f * g$. Convergono uniformemente all'integrale nell'enunciato, con un errore di al più $\lVert f_n - f \rVert_1 \sup |g|$. Quindi i due limiti coincidono.
3. Se $G$ è discreto con massa $m$ in ogni punto, allora $\frac1m$ in $0$ e $0$ altrove è un'unità. Supponi ora che $G$ non sia discreto e che $u$ sia un'unità. I punti hanno misura $0$, quindi per regolarità esiste un aperto $V \ni 0$ con $\int_V |u| < 1$. Per il @thm:rmk-urysohn-lch esiste una funzione continua $g$ con $g(0) = 1$, $0 \le g \le 1$ e supporto compatto in $V \cap (-V)$. Per la parte 2, $u * g = g$ ovunque, ma $|(u * g)(0)| = \big| \int u(y) g(-y) \, dy \big| \le \int_V |u| < 1$, e questa è una contraddizione.
:::

Quando $G$ ha una base numerabile, il teorema di Fubini si applica, e $f * g$ è dato dall'integrale per quasi ogni $x$, come in N6. Su $\mathbb{T}$ la misura $\frac{d\theta}{2\pi}$ dà la convoluzione del Capitolo 1. Su $\mathbb{Z}/N\mathbb{Z}$ con la misura di conteggio $f * g$ è una somma, quindi è $N$ volte la convoluzione della @def:fagr-convolution, che è una media.

::: check chk:pont-lca
1. Quali tra i gruppi $\mathbb{Z}$, $\mathbb{T}^2$, $\mathbb{R} \times \mathbb{Z}/2\mathbb{Z}$ sono compatti e quali sono discreti?
2. Qual è l'unità di $L^1(\mathbb{Z}/N\mathbb{Z})$ quando ogni punto ha massa $\frac1N$?
3. Calcola $f * f$ su $\mathbb{R}$ per $f = 1$ su $[0, 1]$ e $0$ altrove.
:::
