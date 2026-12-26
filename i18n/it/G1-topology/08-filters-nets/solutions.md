---
title: Soluzioni
source: content/G1-topology/08-filters-nets/solutions.md
source_hash: "8e835b94"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fil-sequences
1. Sì, al primo ordinale infinito $\omega$. Un intorno di $\omega$ contiene un intervallo $(\beta, \omega]$ con $\beta$ finito, e ogni $n > \beta$ appartiene a questo intorno.
2. Sì. È primo numerabile per l'@exr:sax-well-ordered-1c, quindi è sequenziale per la @prop:fil-first-countable-sequential.
3. In $X$ ogni successione converge a ogni punto, poiché $X$ è l'unico insieme aperto non vuoto. Quindi un insieme sequenzialmente chiuso che contiene un punto $a$ contiene ogni limite della successione costante $a$, cioè ogni punto. Gli insiemi sequenzialmente chiusi sono $\emptyset$ e $X$, che sono gli insiemi chiusi, quindi $X$ è sequenziale.
:::

::: answer chk:fil-nets
1. Sì: due intervalli aperti che contengono $0$ hanno come intersezione un intervallo aperto che contiene $0$, ed è un maggiorante. Non è totalmente ordinato, poiché $(-1, 2)$ e $(-2, 1)$ non sono contenuti l'uno nell'altro.
2. Sì. Per $n_0 \ge 1$ e $t \ge n_0$ vale $\lfloor t \rfloor \ge n_0$. La sottorete non converge, poiché $y_t = \lfloor t \rfloor$ non è limitata.
3. Il punto $x_{d_0}$ appartiene a $X$, e $X$ è un intorno di $x$.
:::

::: answer chk:fil-filters
1. Sì: $[x, x + \varepsilon) \cap [x, x + \delta) = [x, x + \min(\varepsilon, \delta))$. Questi insiemi formano una base di intorni in $x$ nella retta di Sorgenfrey, quindi generano il filtro degli intorni di $x$ in $\mathbb{R}_{\ell}$.
2. No a tutte e due le domande. Per un punto $x$, l'intorno $(x - 1, x + 1)$ non incontra l'elemento $(x + 1, \infty)$ di $\mathcal{F}$. Quindi $x$ non è un punto di accumulazione, e quindi non è un limite.
3. Gli intervalli $[0, \delta)$ con $\delta > 0$. Ognuno appartiene a $f(\mathcal{N}(0))$, poiché $f^{-1}([0, \delta)) = (-\sqrt{\delta}, \sqrt{\delta})$. Un elemento $B$ soddisfa $f^{-1}(B) \supseteq (-\varepsilon, \varepsilon)$ per un certo $\varepsilon$, quindi $B \supseteq [0, \varepsilon^2)$.
:::

::: answer chk:fil-nets-filters
1. Le code sono gli insiemi $[\beta, \omega_1)$ con $\beta < \omega_1$, quindi il filtro delle code è la famiglia degli insiemi $A \subseteq [0, \omega_1]$ che contengono qualche $[\beta, \omega_1)$. Converge a $\omega_1$, poiché un intorno di $\omega_1$ contiene un intervallo $(\gamma, \omega_1] \supseteq [\gamma + 1, \omega_1)$.
2. Da quell'indice in poi le code sono $\{ a \}$, e ogni coda contiene $a$. Quindi il filtro delle code è l'ultrafiltro principale in $a$, la famiglia degli insiemi che contengono $a$.
3. Per esempio $(0, (-1, 1))$, poiché $(-1, 1)$ è un intorno di $0$ contenuto in $(-2, 2)$.
:::

::: answer chk:fil-ultrafilters
1. No. Considera $\mathcal{U}$ come il filtro degli insiemi $B \subseteq \mathbb{R}$ con $B \cap \mathbb{N} \in \mathcal{U}$, l'immagine di $\mathcal{U}$ tramite l'inclusione. Un punto $x$ ha un intorno $N$ con $N \cap \mathbb{N}$ finito, e un ultrafiltro non principale non contiene nessun insieme finito. Quindi $N \notin \mathcal{U}$. L'enunciato 3 non vale, come deve essere, poiché $\mathbb{R}$ non è compatto.
2. Quelli principali. In uno spazio discreto $\{ x \}$ è un intorno di $x$, quindi $\mathcal{U} \to x$ esattamente quando $\{ x \} \in \mathcal{U}$, cioè quando $\mathcal{U}$ è l'ultrafiltro principale in $x$.
3. Il punto $x$ appartiene alla chiusura del quadrato scelto $Q$, e la chiusura ha diametro $\sqrt{2} \cdot 2^{-k}$. Quindi ogni punto di $Q$ dista da $x$ al massimo $\sqrt{2} \cdot 2^{-k} < r$.
:::

## Esercizi

::: solution exr:fil-directed-which
1. Sì, come ogni insieme totalmente ordinato.
2. No. Gli insiemi $\{ 1, 2 \}$ e $\{ 3 \}$ non hanno un maggiorante con al massimo due elementi.
3. No. Gli insiemi $(0, 1)$ e $(2, 3)$ non hanno un insieme aperto non vuoto contenuto in tutti e due.
4. Sì. La relazione è riflessiva e transitiva, e $x$ o $y$, a seconda di quale ha valore assoluto maggiore, è un maggiorante di tutti e due. Non è antisimmetrica, poiché $1 \le -1$ e $-1 \le 1$.
:::

::: solution exr:fil-tails
1. Gli insiemi che contengono $\{ 1/m : m \ge n \}$ per qualche $n$. Converge a $0$.
2. Il filtro principale $\langle \{ 5 \} \rangle$ degli insiemi che contengono $5$. Converge a $5$.
3. Ogni coda è $\{ 0, 1 \}$, quindi il filtro è $\langle \{ 0, 1 \} \rangle$. Non converge: l'intorno $(-\tfrac12, \tfrac12)$ di $0$ non contiene $\{ 0, 1 \}$, per $1$ vale lo stesso con $(\tfrac12, \tfrac32)$, e gli altri punti hanno intorni che non contengono né $0$ né $1$. I punti $0$ e $1$ sono i suoi punti di accumulazione.
:::

::: solution exr:fil-finite-nbhd
L'insieme aperto più piccolo che contiene $a$ è $\{ a \}$, quello che contiene $b$ è $\{ a, b \}$, e quello che contiene $c$ è $X$. Quindi $\mathcal{N}(a) = \langle \{ a \} \rangle$, $\mathcal{N}(b) = \langle \{ a, b \} \rangle$ e $\mathcal{N}(c) = \langle X \rangle = \{ X \}$. L'ultrafiltro principale in $a$ è $\langle \{ a \} \rangle$. Contiene tutti e tre i filtri, quindi converge ad $a$, a $b$ e a $c$. Questo va d'accordo con il @thm:fil-closure-filters, poiché $X$ non è uno spazio di Hausdorff.
:::

::: solution exr:fil-open-nets
Sia $U$ aperto e $x_d \to x \in U$. Allora $U$ è un intorno di $x$, quindi la rete è definitivamente in $U$. Viceversa, supponi che $U$ non sia aperto. Allora qualche $x \in U$ non ha un intorno contenuto in $U$, quindi ogni $N \in \mathcal{N}(x)$ contiene un punto $x_N \notin U$. Come nella dimostrazione del @thm:fil-closure-nets, $x_N \to x$, e la rete non è mai in $U$.

Sia $f \colon X \to Y$ un'applicazione che conserva i limiti delle reti, e sia $V$ aperto in $Y$. Se $x_d \to x \in f^{-1}(V)$, allora $f(x_d) \to f(x) \in V$, quindi $f(x_d)$ è definitivamente in $V$, e $x_d$ è definitivamente in $f^{-1}(V)$. Quindi $f^{-1}(V)$ è aperto, e $f$ è continua.
:::

::: solution exr:fil-unique-limit
Sia $x_d \to x$ e $x_d \to y$ con $x \ne y$ in uno spazio di Hausdorff. Prendi gli insiemi aperti disgiunti $U \ni x$ e $V \ni y$. La rete è definitivamente in $U$ e definitivamente in $V$, quindi è definitivamente in $U \cap V = \emptyset$: contraddizione.

In $\mathbb{R}_c$, un intorno $N$ di $0$ e un intorno $M$ di $1$ contengono insiemi aperti con complementare numerabile, quindi $N \cap M$ non è vuoto. Scegli $z_{(N, M)} \in N \cap M$. Come nella dimostrazione del @thm:fil-hausdorff-nets, questa rete indicizzata da $\mathcal{N}(0) \times \mathcal{N}(1)$ converge a $0$ e a $1$.
:::

::: solution exr:fil-image-ultra
L'immagine $f(\mathcal{U})$ è un filtro per l'@eq:fil-image-filter. Sia $B \subseteq Y$. Poiché è un ultrafiltro, $\mathcal{U}$ contiene $f^{-1}(B)$ oppure $X \setminus f^{-1}(B) = f^{-1}(Y \setminus B)$. Quindi $f(\mathcal{U})$ contiene $B$ oppure $Y \setminus B$. Se $\mathcal{U}$ è l'ultrafiltro principale in $a$, allora $B \in f(\mathcal{U})$ esattamente quando $a \in f^{-1}(B)$, cioè quando $f(a) \in B$.
:::

::: solution exr:fil-riemann
1. Sia $m_i$ il punto medio di $[t_{i-1}, t_i]$ e $\Delta_i = t_i - t_{i-1}$. Allora $\sum_i m_i \Delta_i = \sum_i \tfrac12 (t_i^2 - t_{i-1}^2) = \tfrac12$. Quindi $|S(P) - \tfrac12| \le \sum_i |s_i - m_i| \Delta_i \le \sum_i \tfrac12 \Delta_i^2 \le \tfrac12 \max_i \Delta_i \sum_i \Delta_i = \tfrac12 \max_i \Delta_i$.
2. Sia $\varepsilon > 0$, e sia $P_0$ una partizione con tutti i suoi intervalli più corti di $2 \varepsilon$. Una partizione $Q \ge P_0$ contiene tutti i punti di $P_0$, quindi anche i suoi intervalli sono più corti, e $|S(Q) - \tfrac12| < \varepsilon$ per la parte 1.
3. Ogni intervallo contiene punti razionali e irrazionali. Quindi dopo ogni partizione $P$ ci sono due partizioni che contengono i punti di $P$, una con punti scelti razionali e somma $1$, e una con punti scelti irrazionali e somma $0$. Se la rete avesse un limite $L$, allora da un certo $P_1$ in poi tutte le somme disterebbero da $L$ meno di $\tfrac12$, e le due partizioni dopo $P_1$ darebbero $|1 - 0| < 1$.
:::

::: solution exr:fil-cocountable-net
La famiglia $D$ non è vuota, poiché $\emptyset \in D$, e l'unione di due insiemi numerabili è numerabile, quindi $D$ è diretta. Il punto $x_C$ esiste, poiché $[0, 1]$ non è numerabile. Sia $y \in \mathbb{R}$ e sia $U$ un insieme aperto che contiene $y$. Allora $C_0 = \mathbb{R} \setminus U$ è numerabile. Per $C \supseteq C_0$ il punto $x_C$ non appartiene a $C$, quindi non appartiene a $C_0$, e $x_C \in U$. Quindi $x_C \to y$. Con $y = 2$, la rete è una rete in $[0, 1]$ che converge a $2$, e quindi $2 \in \overline{[0, 1]}$ per il @thm:fil-closure-nets.
:::

::: solution exr:fil-universal-sequence
Sia $(x_n)$ universale. Se la successione assume un valore $a$ per infiniti $n$, allora non è definitivamente in $X \setminus \{ a \}$, quindi è definitivamente in $\{ a \}$, e da un certo indice in poi è costante. Altrimenti assume ogni valore solo un numero finito di volte, e puoi scegliere indici $n_1 < n_2 < \dots$ i cui valori sono tutti distinti. Sia $A = \{ x_{n_1}, x_{n_3}, x_{n_5}, \dots \}$. La successione è in $A$ per ogni $n_{2k+1}$, quindi non è definitivamente in $X \setminus A$. È fuori da $A$ per ogni $n_{2k}$, poiché i valori sono distinti, quindi non è definitivamente in $A$. Questo contraddice l'universalità.
:::

::: solution exr:fil-lean
In Mathlib il limite di una successione è `Tendsto u atTop (𝓝 a)`, e `f ≤ 𝓟 s` significa che $s \in \mathcal{U}$.

```lean
import Mathlib

open Filter Topology

example {X : Type*} [TopologicalSpace X] [T2Space X] (u : ℕ → X) (a b : X)
    (ha : Tendsto u atTop (𝓝 a)) (hb : Tendsto u atTop (𝓝 b)) : a = b :=
  tendsto_nhds_unique ha hb

example {X : Type*} [TopologicalSpace X] (s : Set X)
    (h : ∀ f : Ultrafilter X, (f : Filter X) ≤ 𝓟 s → ∃ x ∈ s, (f : Filter X) ≤ 𝓝 x) :
    IsCompact s :=
  isCompact_iff_ultrafilter_le_nhds.mpr h
```
:::

::: solution exr:fil-nets-filters-proof
1. Sia $(x_{\varphi(e)})_{e \in E}$ una sottorete di $(x_d)_{d \in D}$, e sia $T_d$ una coda della rete. Qualche $e_0$ soddisfa $\varphi(e) \ge d$ per $e \ge e_0$, quindi la coda della sottorete in $e_0$ è contenuta in $T_d$. Quindi ogni insieme che contiene una coda della rete contiene una coda della sottorete.

2. Ogni coda $T_d$ della rete appartiene a $\mathcal{G}$. Siano $(d_1, A_1)$ e $(d_2, A_2)$ in $E$, e sia $d_3$ un maggiorante di $d_1$ e $d_2$. L'insieme $A_1 \cap A_2 \cap T_{d_3}$ appartiene a $\mathcal{G}$, quindi non è vuoto, e dà un $d \ge d_3$ con $x_d \in A_1 \cap A_2$. Allora $(d, A_1 \cap A_2)$ è un maggiorante in $E$. Per $d_0 \in D$ la coppia $(d_0, X)$ appartiene a $E$, e ogni coppia che viene dopo ha il primo elemento dopo $d_0$. Quindi $y$ è una sottorete.

La coda di $y$ in $(d, A)$ è contenuta in $A$, poiché una coppia che viene dopo, $(d', A')$, ha $x_{d'} \in A' \subseteq A$. Contiene $A \cap T_d$, poiché per $d' \ge d$ con $x_{d'} \in A$ la coppia $(d', A)$ appartiene a $E$ e viene dopo $(d, A)$. Ogni $A \in \mathcal{G}$ incontra $T_d$ per ogni $d$, quindi qualche $(d, A)$ appartiene a $E$, e $A$ contiene una coda di $y$. Ogni coda di $y$ contiene un insieme $A \cap T_d$ di $\mathcal{G}$. Quindi il filtro delle code di $y$ è $\mathcal{G}$.
:::

::: solution exr:fil-compact-proof
Sia $\mathcal{C}$ una famiglia non vuota di insiemi chiusi con la proprietà dell'intersezione finita. Le intersezioni finite dei suoi elementi non sono vuote, e l'intersezione di due intersezioni finite è ancora un'intersezione finita. Quindi formano una base di filtro. Sia $\mathcal{U}$ un ultrafiltro che contiene il filtro generato (@thm:club-ultrafilter-exists). Per l'enunciato 3, $\mathcal{U} \to x$ per qualche $x$, quindi $x$ è un punto di accumulazione di $\mathcal{U}$. Ogni $C \in \mathcal{C}$ appartiene a $\mathcal{U}$, quindi $x \in \overline{C} = C$. Quindi $x \in \bigcap \mathcal{C}$, e $X$ è compatto per il @thm:tcpt-fip. (La famiglia vuota ha intersezione $X$, che è vuota solo quando $X = \emptyset$, e lo spazio vuoto è compatto.)
:::

::: solution exr:fil-universal-subnet
Sia $\mathcal{F}$ il filtro delle code di una rete. Per il @thm:club-ultrafilter-exists qualche ultrafiltro $\mathcal{U}$ contiene $\mathcal{F}$. Per la parte 2 dell'@exr:fil-nets-filters-proof la rete ha una sottorete con filtro delle code $\mathcal{U}$, e questa sottorete è universale.

Sia $X$ compatto. Il filtro delle code di una rete universale è un ultrafiltro, quindi converge per il @thm:fil-compact-ultrafilters, e così anche la rete, per la parte 1 del @thm:fil-nets-filters. Viceversa, supponi che ogni rete universale converga, e sia $\mathcal{U}$ un ultrafiltro. La rete di $\mathcal{U}$ ha come filtro delle code $\mathcal{U}$, quindi è universale, e converge. Per la parte 3 del @thm:fil-nets-filters, $\mathcal{U}$ converge, e $X$ è compatto per il @thm:fil-compact-ultrafilters.
:::

::: solution exr:fil-arens
1. Gli insiemi $\emptyset$ e $X$ soddisfano tutte e due le condizioni. Un'unione di insiemi che le soddisfano le soddisfa ancora, perché ogni condizione parte da un punto, e il punto sta in uno degli insiemi. Se $U$ e $V$ le soddisfano e $a_n \in U \cap V$, allora $U$ e $V$ contengono $a_{n, m}$ per ogni $m$ abbastanza grande, e così $U \cap V$. Lo stesso vale per $\infty$ e i punti $a_n$.

2. Un intorno aperto di $\infty$ contiene qualche $a_n$, quindi contiene qualche $a_{n, m}$, e $\infty \in \overline{A}$. Sia $(s_k)$ una successione in $A$. Se infiniti termini appartengono a una colonna $\{ a_{n, m} : m \ge 1 \}$, allora l'insieme $U$ di tutti i punti fuori da questa colonna e diversi da $a_n$ è aperto, contiene $\infty$ e non incontra questi termini. Altrimenti ogni colonna contiene solo un numero finito di termini, e l'insieme $U$ di tutti i punti che non sono termini è aperto e contiene $\infty$. In tutti e due i casi la successione non è definitivamente in $U$.

3. Sia $F$ sequenzialmente chiuso. Ogni $a_{n, m}$ è isolato. Se $a_n \notin F$, allora $F$ contiene solo un numero finito di $a_{n, m}$, altrimenti questi punti formerebbero una successione che converge ad $a_n$. Quindi $\{ a_n \} \cup \{ a_{n, m} : m \ge k \}$ non incontra $F$ per $k$ abbastanza grande, ed è aperto. Se $\infty \notin F$, allora $F$ contiene solo un numero finito di $a_n$, poiché una successione di punti distinti $a_n$ converge a $\infty$. Prendi $n_0$ maggiore dei loro indici. L'insieme di $\infty$, degli $a_n$ con $n \ge n_0$, e degli $a_{n, m}$ con $n \ge n_0$ che non appartengono a $F$ è aperto, e non incontra $F$. Quindi $X \setminus F$ è un intorno di ognuno dei suoi punti, e $F$ è chiuso.

4. Se $X$ fosse primo numerabile, allora per il @thm:sax-sequence-lemma una successione di $A$ convergerebbe a $\infty$, contro la parte 2.
:::

::: solution exr:fil-product-convergence
1. Ogni $p_i$ è continua, quindi $x_d \to x$ implica $p_i(x_d) \to p_i(x)$ per il @thm:fil-continuity-nets. Viceversa, un intorno di $x$ contiene un aperto della base $\prod_i U_i$ con $U_i = X_i$ per $i$ fuori da un insieme finito $K$. Per ogni $k \in K$ esiste un $d_k$ con $p_k(x_d) \in U_k$ per $d \ge d_k$. Un maggiorante comune $d_0$ dei $d_k$, che sono in numero finito, dà $x_d \in \prod_i U_i$ per $d \ge d_0$.
2. Un verso è la parte 2 del @thm:fil-closure-filters. Viceversa, con l'aperto della base di prima, ogni $U_k$ appartiene a $\mathcal{N}(p_k(x)) \subseteq p_k(\mathcal{F})$, quindi $p_k^{-1}(U_k) \in \mathcal{F}$, e $\prod_i U_i = \bigcap_{k \in K} p_k^{-1}(U_k)$ appartiene a $\mathcal{F}$. Ogni intorno di $x$ contiene un insieme di questo tipo, quindi $\mathcal{N}(x) \subseteq \mathcal{F}$.
:::

::: solution exr:fil-moore-smith
Moore e Smith prendono un insieme di indici con una relazione transitiva in cui due indici hanno sempre un indice comune che viene dopo. Questa è la @def:fil-directed-set senza la proprietà riflessiva, che la teoria dei limiti non usa.

Per il criterio di Cauchy, sia $x_d \to L$. Per $\varepsilon > 0$ esiste un $d_0$ con $|x_d - L| < \varepsilon / 2$ per $d \ge d_0$, e allora $|x_d - x_e| < \varepsilon$ per $d, e \ge d_0$. Viceversa, scegli $d_1 \le d_2 \le \dots$ tali che $|x_d - x_e| < 1/k$ per $d, e \ge d_k$; come $d_{k+1}$ prendi un maggiorante di $d_k$ e di un indice che va bene per $1/(k + 1)$. La successione $x_{d_k}$ è una successione di Cauchy, quindi ha un limite $L$, poiché $\mathbb{R}$ è completo. Per $d \ge d_k$ e $j \ge k$, $d$ e $d_j$ vengono tutti e due dopo $d_k$, quindi $|x_d - x_{d_j}| < 1/k$. Per $j \to \infty$ trovi $|x_d - L| \le 1/k$ per $d \ge d_k$, e $x_d \to L$.
:::

::: solution exr:fil-cartan
Il filtro di Cartan è una famiglia di insiemi non vuoti che con un elemento contiene ogni insieme più grande, e con due elementi la loro intersezione. Questa è la @def:club-filter. Un filtro converge a $x$ quando ogni intorno di $x$ gli appartiene, come nella @def:fil-filter-limit.

Sia $X$ compatto e $f \colon X \to Y$ continua, e sia $Z = f(X)$. Sia $\mathcal{V}$ un ultrafiltro su $Z$. Gli insiemi $f^{-1}(B)$ con $B \in \mathcal{V}$ non sono vuoti, poiché $f$ è suriettiva su $Z$, e l'intersezione di due è ancora di questa forma. Quindi formano una base di filtro su $X$, e un ultrafiltro $\mathcal{U}$ contiene il filtro generato. Per il @thm:fil-compact-ultrafilters, $\mathcal{U} \to x$ per qualche $x$. Allora $f(\mathcal{U}) \to f(x)$ per la parte 2 del @thm:fil-closure-filters, usata per $f$ come applicazione in $Z$. Per ogni $B \in \mathcal{V}$ vale $f^{-1}(B) \in \mathcal{U}$, quindi $\mathcal{V} \subseteq f(\mathcal{U})$. Tutti e due sono ultrafiltri (@prop:fil-image-ultrafilter), e un ultrafiltro è un filtro massimale, quindi $\mathcal{V} = f(\mathcal{U})$ converge a $f(x)$. Quindi ogni ultrafiltro su $Z$ converge, e $Z$ è compatto.
:::
