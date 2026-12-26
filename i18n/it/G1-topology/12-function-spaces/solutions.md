---
title: Soluzioni
source: content/G1-topology/12-function-spaces/solutions.md
source_hash: "d7ada099"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fsp-pointwise
1. Sì, alla funzione $0$: per ogni $x$ i numeri $x/n$ tendono a $0$. Per la @prop:fsp-pointwise-product la successione converge a $0$ in $\mathbb{R}^{\mathbb{R}}$.
2. Sì, a $0$. In $x = 0$ tutti i valori sono $0$. Per $x > 0$ vale $1/n < x$ per $n$ abbastanza grande, e allora $f_n(x) = 0$. I valori $n$ crescono, ma ogni punto ne vede uno solo.
3. Sì. La funzione $f \mapsto f(1) - f(0)$ è continua, poiché ogni proiezione è continua, e l'insieme è la controimmagine dell'insieme chiuso $[0, \infty)$.
:::

::: answer chk:fsp-uniform
1. Non uniformemente: per ogni $n$ il valore in $x = n \pi/2$ è $1$, quindi $\rho(f_n, 0) = 1$. Nella topologia della convergenza compatta sì: su $[-a, a]$ vale $|\sin(x/n)| \le a/n$.
2. No. Sullo spazio compatto $[0, 1]$ questa è la convergenza uniforme, per la @prop:fsp-comparison. Un limite uniforme sarebbe il limite puntuale, che non è continuo, e il @thm:nsp-uniform-limit lo vieta.
3. Prendi $K = \{ 1, 2 \}$ e $\varepsilon = 1$. Se $|g(x)| < 1$ per $x = 1, 2$, allora $|g(1)| < 1$ e $|g(2)| < 3$.
:::

::: answer chk:fsp-compact-open
1. È l'insieme delle funzioni continue con $f(x) > 0$ per ogni $x$. È aperto nella metrica uniforme: $f$ ha un minimo $m > 0$ su $[0, 1]$, e la palla di raggio $\min(m, 1)$ e centro $f$ è contenuta nell'insieme.
2. Un'applicazione manda $K \cup K'$ in $U$ esattamente quando manda $K$ in $U$ e $K'$ in $U$.
3. Sì. La funzione $f \mapsto f(0)$ è continua, poiché $V(\{ 0 \}, U)$ è aperto, e l'insieme è la controimmagine dell'insieme chiuso $\{ 0 \}$.
:::

::: answer chk:fsp-evaluation
1. La funzione $y \mapsto 2 y$.
2. $H(x, t) = (1 - t) x$. Allora $H_0$ è l'identità e $H_1 = 0$.
3. Sì: la funzione $(t, x) \mapsto t x$ è continua, quindi $\gamma$ è continua per la parte 1 del @thm:fsp-exponential-law. Nella metrica uniforme non è un cammino: per $s \ne t$ vale $\rho(\gamma(s), \gamma(t)) = \sup_x \min(|s - t| |x|, 1) = 1$.
:::

::: answer chk:fsp-ascoli
1. Sì: $|f(y) - f(x)| = |y - x|$ per ogni funzione della famiglia, quindi basta $\delta = \varepsilon$. I valori in $x$ appartengono a $[x, x + 1]$, quindi la famiglia è puntualmente limitata, e la sua chiusura è compatta per il @thm:fsp-ascoli.
2. No: i valori in ogni punto riempiono $\mathbb{R}$. La famiglia è equicontinua, quindi la sua chiusura non è compatta solo perché manca la limitatezza.
3. Ogni ricoprimento aperto ha un elemento che contiene il limite. Questo elemento contiene tutti i termini da un certo indice in poi, e un numero finito di altri elementi ricopre i termini rimanenti. Se $X$ è di Hausdorff localmente compatto, il @thm:fsp-ascoli mostra allora che la successione è equicontinua.
:::

::: answer chk:fsp-looking-back
1. Il teorema di Ascoli (@thm:fsp-ascoli) usa il teorema di Tychonoff per il prodotto $\prod_x C_x$. La legge esponenziale (@thm:fsp-exponential-law) usa il lemma del tubo nella parte 1.
2. Il Capitolo 5 ha definito la compattezza locale e ha dimostrato il lemma del tubo. Il Capitolo 11 ha dato le piccole chiusure compatte del @lem:cplt-lch-closures, usate nella dimostrazione del @thm:fsp-evaluation.
:::

## Esercizi

::: solution exr:fsp-neighbourhoods
Un intorno puntuale è $\{ g : |g(0)| < 1 \}$. Un intorno per la convergenza compatta è $B_{[-1, 1]}(0, 1)$, l'insieme delle funzioni con $|g(x)| < 1$ su $[-1, 1]$. Un intorno uniforme è la palla $\{ g : \rho(g, 0) < 1/2 \}$. La funzione $g(x) = x^2/100$ appartiene ai primi due, poiché $g(0) = 0$ e $|g| \le 1/100$ su $[-1, 1]$. Non appartiene al terzo: $g(x) \ge 1$ per $|x| \ge 10$, quindi $\rho(g, 0) = 1$.
:::

::: solution exr:fsp-powers
Puntualmente sì: $x^n \to 0$ per ogni $x \in [0, 1)$. Nella topologia compatto-aperta sì: un compatto $K \subseteq [0, 1)$ ha un massimo $a < 1$, quindi $\sup_K x^n = a^n \to 0$, e il @thm:fsp-compact-open-metric dà la convergenza a $0$. Nella metrica uniforme no. Un limite uniforme è anche un limite puntuale, quindi sarebbe $0$, ma $\sup_{[0, 1)} x^n = 1$ per ogni $n$. Quindi $\rho(f_n, 0) = 1$.
:::

::: solution exr:fsp-homotopy-plane
Sia $H((\cos s, \sin s), t) = (2 t + \cos s, \sin s)$. È continua, $H_0 = f$ e $H_1 = g$. Ogni $H_t$ è la circonferenza $f$ traslata del vettore $(2 t, 0)$, quindi ogni $H_t$ è iniettiva.
:::

::: solution exr:fsp-pointwise-product
Sia $f_i \to f$ e $x \in X$. Sia $U$ un insieme aperto di $Y$ con $f(x) \in U$. L'insieme $\{ g : g(x) \in U \}$ è un intorno aperto di $f$, quindi per la @def:fil-net-limit contiene $f_i$ per ogni $i$ da un certo indice in poi. Allora $f_i(x) \in U$ per questi $i$, quindi $f_i(x) \to f(x)$.

Viceversa, sia $f_i(x) \to f(x)$ per ogni $x$, e sia $W$ un intorno di $f$. Contiene un insieme della base $\{ g : g(x_k) \in U_k \text{ per } k = 1, \dots, m \}$ che contiene $f$. Per ogni $k$ esiste un indice $i_k$ tale che $f_i(x_k) \in U_k$ per ogni $i \ge i_k$. L'insieme degli indici è diretto, quindi esiste $i_0$ con $i_0 \ge i_k$ per ogni $k$. Per $i \ge i_0$ la funzione $f_i$ appartiene all'insieme della base, quindi $f_i \to f$.
:::

::: solution exr:fsp-discrete
Ogni sottoinsieme di $X$ è aperto, quindi ogni controimmagine è aperta, e ogni funzione è continua. Ogni punto di $X$ è un insieme aperto, quindi un numero finito di punti ricopre un insieme compatto di $X$, e l'insieme è finito. Per $K = \{ x_1, \dots, x_k \}$,
$$ V(K, U) = \{ f : f(x_1) \in U \} \cap \dots \cap \{ f : f(x_k) \in U \} , $$
un'intersezione finita di insiemi della sottobase della topologia prodotto. Viceversa, ogni insieme della sottobase $\{ f : f(x) \in U \}$ della topologia prodotto è $V(\{ x \}, U)$. Quindi ogni sottobase è fatta di aperti dell'altra topologia, e le due topologie sono uguali.
:::

::: solution exr:fsp-convex
Siano $f, g \colon X \to C$ continue, e sia $H(x, t) = (1 - t) f(x) + t g(x)$. Poiché $C$ è convesso, $H(x, t) \in C$. La funzione $H$ è continua, poiché le somme e i prodotti di funzioni continue sono continui. Quindi $H$ è un'omotopia da $f$ a $g$. Per la parte 1 del @thm:fsp-exponential-law la funzione $t \mapsto H_t$ è un cammino in $C(X, C)$ da $f$ a $g$. Quindi $C(X, C)$ è connesso per archi quando $C$ non è vuoto. Questa metà della @prop:fsp-homotopy-paths non richiede condizioni su $X$, quindi il risultato vale per ogni spazio $X$.
:::

::: solution exr:fsp-lean
Mathlib dà a $C(X, Y)$ la topologia compatto-aperta. La valutazione è `continuous_eval`, e le due metà della legge esponenziale sono `ContinuousMap.curry` e `ContinuousMap.uncurry`.

```lean
import Mathlib

theorem fsp_eval {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] [LocallyCompactSpace X] :
    Continuous (fun p : C(X, Y) × X => p.1 p.2) :=
  continuous_eval

theorem fsp_curry {X Y Z : Type*} [TopologicalSpace X] [TopologicalSpace Y] [TopologicalSpace Z]
    (f : C(X × Y, Z)) : ∃ g : C(X, C(Y, Z)), ∀ x y, g x y = f (x, y) :=
  ⟨f.curry, fun _ _ => rfl⟩

theorem fsp_uncurry {X Y Z : Type*} [TopologicalSpace X] [TopologicalSpace Y] [TopologicalSpace Z]
    [LocallyCompactSpace Y] (g : C(X, C(Y, Z))) : ∃ f : C(X × Y, Z), ∀ x y, f (x, y) = g x y :=
  ⟨g.uncurry, fun _ _ => rfl⟩

#print axioms fsp_eval
#print axioms fsp_curry
#print axioms fsp_uncurry
```

Le ultime tre righe stampano:

```text
'fsp_eval' depends on axioms: [propext, Classical.choice, Quot.sound]
'fsp_curry' depends on axioms: [propext, Classical.choice, Quot.sound]
'fsp_uncurry' depends on axioms: [propext, Classical.choice, Quot.sound]
```

`LocallyCompactSpace` in Mathlib richiede solo che ogni punto abbia una base di intorni compatti, senza condizione di Hausdorff, quindi queste affermazioni sono un po' più generali del @thm:fsp-evaluation. Le due funzioni `curry` e `uncurry` coincidono con $f$ e $g$ per definizione, quindi `rfl` chiude le uguaglianze. Le dimostrazioni della loro continuità usano `Classical.choice` attraverso i fatti generali sugli insiemi compatti.
:::

::: solution exr:fsp-closure-dense
Sia $h \in \mathbb{R}^{[0, 1]}$, e sia $W$ un intorno di $h$. Contiene un insieme della base determinato da punti $x_1 < \dots < x_k$ e intervalli aperti $U_i \ni h(x_i)$. Sia $g$ la funzione che vale $h(x_1)$ su $[0, x_1]$, $h(x_k)$ su $[x_k, 1]$, ed è lineare su ogni $[x_i, x_{i + 1}]$ con $g(x_i) = h(x_i)$. Allora $g$ è continua e $g(x_i) = h(x_i) \in U_i$, quindi $g \in W$. Ogni intorno di ogni punto incontra $C([0, 1], \mathbb{R})$, quindi questo insieme è denso.
:::

::: solution exr:fsp-eval-rationals
Prima di tutto, un compatto $K \subseteq \mathbb{Q}$ ha interno vuoto. Se $K$ contiene $(a, b) \cap \mathbb{Q}$ con $a < b$, prendi un irrazionale $r \in (a, b)$ e razionali $q_n \in (a, b)$ con $q_n \to r$. Ogni sottosuccessione di $(q_n)$ tende a $r$ in $\mathbb{R}$, quindi non ha limite in $\mathbb{Q}$. Uno spazio metrico compatto è sequenzialmente compatto, e questa è una contraddizione.

Scrivi $0$ anche per la funzione nulla, e supponi che $\operatorname{ev}$ sia continua in $(0, 0)$. Esistono un intorno $W$ della funzione nulla e un aperto $N \ni 0$ in $\mathbb{Q}$ tali che $\operatorname{ev}(W \times N) \subseteq (-1, 1)$. Puoi prendere $W = V(K_1, U_1) \cap \dots \cap V(K_m, U_m)$ con $0 \in U_j$ per ogni $j$. Sia $K = K_1 \cup \dots \cup K_m$, un insieme compatto. Ha interno vuoto, quindi qualche $q \in N$ non appartiene a $K$. Se $K$ è vuoto, poni $g = 2$. Altrimenti $K$ è chiuso, quindi $d(q, K) > 0$. Poni
$$ g(x) = 2 \min \bigl( 1, d(x, K)/d(q, K) \bigr) . $$
Allora $g$ è continua, $g = 0$ su ogni $K_j$, quindi $g \in W$, e $g(q) = 2$. Quindi $\operatorname{ev}(g, q) \notin (-1, 1)$: contraddizione.
:::

::: solution exr:fsp-metric-r
Poni $p_n(f, g) = \min(\sup_{|x| \le n} |f(x) - g(x)|, 1)$. Ogni $p_n$ è simmetrica e soddisfa la disuguaglianza triangolare, quindi anche $D$, e $D \le 1$. Se $D(f, g) = 0$, allora $f = g$ su ogni $[-n, n]$, quindi $f = g$. Quindi $D$ è una metrica.

Le topologie coincidono. Sia $0 < \varepsilon < 1$ e $K \subseteq [-n, n]$ compatto. Se $D(f, g) < 2^{-n} \varepsilon$, allora $p_n(f, g) < \varepsilon$, quindi $g \in B_K(f, \varepsilon)$. Quindi ogni insieme $B_K(f, \varepsilon)$ è aperto rispetto a $D$, poiché attorno a ogni suo punto $g$ contiene un insieme $B_K(g, \delta)$. Viceversa, sia $r > 0$ e prendi $N$ con $2^{-N} < r/2$. Se $g \in B_{[-N, N]}(f, r/2)$, allora $p_n(f, g) < r/2$ per $n \le N$, e
$$ D(f, g) < \sum_{n \le N} 2^{-n} \frac{r}{2} + \sum_{n > N} 2^{-n} < \frac{r}{2} + 2^{-N} < r . $$
Quindi ogni palla rispetto a $D$ è aperta per la convergenza compatta. Per il @thm:fsp-compact-open-metric questa è la topologia compatto-aperta.

Sia $(f_k)$ una successione di Cauchy rispetto a $D$. La prima stima mostra che $(f_k)$ è di Cauchy uniformemente su ogni $[-n, n]$. Per la @prop:nsp-uniformly-cauchy converge uniformemente su $[-n, n]$, e i limiti sugli intervalli coincidono. Quindi $f_k \to f$ uniformemente su ogni $[-n, n]$, e $f$ è continua su ogni $(-n, n)$ per il @thm:nsp-uniform-limit. Quindi $f$ è continua, e $D(f_k, f) \to 0$ per la seconda stima.
:::

::: solution exr:fsp-regular
L'insieme $\{ f : f(K) \subseteq F \}$ è chiuso per ogni $K \subseteq X$ e ogni chiuso $F$. Il suo complementare è l'unione, al variare di $x \in K$, degli insiemi aperti $V(\{ x \}, Y \setminus F)$.

Lo spazio $Y$ è regolare, quindi è di Hausdorff, e $C(X, Y)$ è di Hausdorff per la @prop:fsp-hausdorff. Quindi è uno spazio $T_1$, e puoi usare la @prop:sax-regular-nbhd. Sia $f \in W = V(K_1, U_1) \cap \dots \cap V(K_m, U_m)$. Fissa $j$. Ogni $y \in f(K_j)$ ha un aperto $O_y \ni y$ con $\overline{O_y} \subseteq U_j$. Un numero finito di questi insiemi ricopre il compatto $f(K_j)$; sia $O_j$ la loro unione. Allora $\overline{O_j}$ è l'unione delle loro chiusure, quindi $\overline{O_j} \subseteq U_j$. Ora
$$ f \in V(K_j, O_j) \subseteq \{ g : g(K_j) \subseteq \overline{O_j} \} \subseteq V(K_j, U_j) . $$
L'intersezione, al variare di $j$, degli insiemi in mezzo è un insieme chiuso. Contiene l'aperto $\bigcap_j V(K_j, O_j) \ni f$, ed è contenuto in $W$. Quindi $C(X, Y)$ è regolare.
:::

::: solution exr:fsp-ascoli-sin
La famiglia non è equicontinua in $0$. Sia $N$ un intorno di $0$, e prendi $y \in N$ con $y > 0$. Per $t = \pi/(2 y)$ vale $|f_t(y) - f_t(0)| = 1$. Quindi nessun $N$ va bene per $\varepsilon = 1/2$. Per il @thm:fsp-ascoli la chiusura della famiglia non è compatta.

La funzione $(t, x) \mapsto \sin(t x)$ è continua su $[-1, 1] \times \mathbb{R}$. Per la parte 1 del @thm:fsp-exponential-law la funzione $t \mapsto f_t$ da $[-1, 1]$ a $C(\mathbb{R}, \mathbb{R})$ è continua. Quindi la sua immagine $\{ f_t : |t| \le 1 \}$ è compatta per il @thm:tcpt-image.
:::

::: solution exr:fsp-fox-paper
Fox prende uno spazio $X$, uno spazio $Y$ e l'insieme $F$ delle funzioni continue $X \to Y$. Una funzione $h \colon X \times T \to Y$ continua in $x$ dà una funzione $h^* \colon T \to F$. Fox chiede una topologia su $F$ per cui $h^*$ sia continua esattamente quando $h$ è continua, per tutti gli spazi $T$ [@fox1945]. Per $T = [0, 1]$, $h$ è un'omotopia e $h^*$ è un cammino in $F$, quindi con una topologia così le omotopie sono la stessa cosa dei cammini. Questa è la @prop:fsp-homotopy-paths.

Fox osserva che la topologia compatto-aperta ha questa proprietà quando $X$ è localmente compatto. Questo è il @thm:fsp-exponential-law con i fattori nell'ordine opposto. Fox mostra anche che per uno spazio metrico separabile $X$ una topologia così esiste solo quando $X$ è localmente compatto. Quindi la parte 2 del nostro teorema ha davvero bisogno, in generale, della condizione su $Y$.
:::

::: solution exr:fsp-arens-paper
Sia $\tau$ una topologia su $C(X, Y)$ per la quale $\operatorname{ev}$ è continua. Dimostra che ogni $V(K, U)$ è aperto rispetto a $\tau$. Sia $f \in V(K, U)$. Per ogni $x \in K$, $\operatorname{ev}(f, x) = f(x) \in U$. Per la continuità di $\operatorname{ev}$ esistono un insieme $\tau$-aperto $W_x \ni f$ e un insieme aperto $N_x \ni x$ tali che $g(y) \in U$ per ogni $g \in W_x$ e $y \in N_x$. Questo è il lemma del tubo per l'insieme compatto $\{ f \} \times K$. Un numero finito di insiemi $N_{x_1}, \dots, N_{x_m}$ ricopre $K$. Sia $W = W_{x_1} \cap \dots \cap W_{x_m}$, un insieme $\tau$-aperto che contiene $f$. Per $g \in W$ e $y \in K$, scegli $i$ tale che $y \in N_{x_i}$; allora $g(y) \in U$. Quindi $W \subseteq V(K, U)$ e $V(K, U)$ è $\tau$-aperto.

Quindi $\tau$ è più fine della topologia compatto-aperta, senza condizioni su $X$. Per un $X$ di Hausdorff localmente compatto anche con la topologia compatto-aperta $\operatorname{ev}$ è continua (@thm:fsp-evaluation). Quindi è la topologia più grossolana con questa proprietà [@arens1946].
:::

::: solution exr:fsp-ascoli-paper
Ascoli studia una famiglia di curve $y = f(x)$ su un intervallo chiuso $[a, b]$ [@ascoli1884]. La sua condizione chiede che per ogni $\varepsilon > 0$ esista un $\delta > 0$ tale che $|f(x) - f(x')| < \varepsilon$ ogni volta che $|x - x'| < \delta$, con lo stesso $\delta$ per tutte le curve della famiglia. Con le parole di oggi, la famiglia è uniformemente equicontinua (@def:asc-uniformly-equicontinuous). Sull'intervallo compatto questo equivale all'equicontinuità in ogni punto (@thm:asc-uniform-equicontinuity), quindi con le parole di questo capitolo la famiglia è equicontinua. Se anche i valori sono limitati, il teorema di Ascoli dà una sottosuccessione uniformemente convergente, e Arzelà dimostrò il viceversa [@arzela1895].
:::
