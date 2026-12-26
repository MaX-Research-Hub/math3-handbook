---
title: Soluzioni
source: content/G1-topology/07-urysohn-tietze/solutions.md
source_hash: "7e155212"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ury-metric
1. Qui $g(x) = |x|/(|x| + |x - 1|)$. Su $[0, 1]$ questa vale $x$. Per $x < 0$ è $-x/(1 - 2x) < \tfrac12$, e per $x > 1$ è $x/(2x - 1) > \tfrac12$. Quindi $U_r = \{ x < 0 : -x < r(1 - 2x) \} \cup [0, r)$. Per $r < \tfrac12$ la condizione $-x(1 - 2r) < r$ dà $U_r = (-r/(1 - 2r), r)$, e $U_{1/2} = (-\infty, \tfrac12)$. Per $\tfrac12 < r < 1$ i punti $x > 1$ con $x < r(2x - 1)$ sono quelli con $x > r/(2r - 1)$, quindi $U_r = (-\infty, r) \cup (r/(2r - 1), \infty)$, e $U_1 = \mathbb{R} \setminus \{ 1 \}$.
2. Un punto $x < 1$ appartiene a $U_r$ esattamente quando $r > x$, quindi $f(x) = \max(x, 0)$ per $x < 1$, e $f(x) = 1$ per $x \ge 1$. La condizione di chiusura $\overline{U_r} = (-\infty, r] \subseteq U_s$ vale per $r < s$.
3. Il punto $s$ garantisce $x \notin U_s$. Il punto $r$ serve perché l'insieme aperto $X \setminus \overline{U_r}$ contenga $x$: la condizione $\overline{U_r} \subseteq U_s$ trasforma $x \notin U_s$ in $x \notin \overline{U_r}$. Con un solo punto sapremmo soltanto che $x \notin U_s$, e il complementare di $U_s$ può non essere aperto.
:::

::: answer chk:ury-lemma
1. Gli insiemi $U_{1/4}$ e $U_{3/4}$, con $\overline{U_0} \subseteq U_{1/4} \subseteq \overline{U_{1/4}} \subseteq U_{1/2}$ e $\overline{U_{1/2}} \subseteq U_{3/4} \subseteq \overline{U_{3/4}} \subseteq U_1$.
2. Prendi $U_r = [0, \tfrac54 + \tfrac34 r)$. Allora $U_0 = [0, \tfrac54)$ contiene $A$, $U_1 = [0, 2) = X \setminus B$, e $\overline{U_r} = [0, \tfrac54 + \tfrac34 r]$ è contenuto in $U_s$ per $r < s$. Definiscono $f = 0$ su $[0, \tfrac54]$, $f(x) = (4x - 5)/3$ su $[\tfrac54, 2]$ e $f = 1$ su $[2, 3]$.
3. Ogni $U_{k+1}$ contiene la chiusura di $U_k$, quindi quando $U_k$ non è tutta la griglia ha almeno un pixel in più di $U_k$. I $2^n$ passi da $U_0$ a $U_{2^n}$ richiedono almeno $2^n$ pixel tra $A$ e $B$, e una griglia finita ne ha solo un numero finito.
:::

::: answer chk:ury-tietze
1. La funzione $F = 1$ su $(-\infty, 0]$, $F(x) = 1 - 2x$ su $[0, 1]$ e $F = -1$ su $[1, \infty)$.
2. Nel passo: gli insiemi $A_-$ e $A_+$ sono chiusi in $A$, e devono essere chiusi in $X$ per poter usare il @thm:ury-urysohn.
3. Su $A$ l'errore $|f - S_N|$ è al massimo $(\tfrac23)^N$, e può non essere $0$. La somma $F$ è il limite di $S_N$, e su $A$ gli errori tendono a $0$, quindi lì $F = f$.
:::

::: answer chk:ury-partitions
1. L'insieme dove la funzione non è $0$ è $(0, \pi)$, quindi il supporto è $[0, \pi]$.
2. Gli insiemi $W_1, \dots, W_n$ ricoprono $X$, quindi un punto $x$ appartiene a qualche $W_i$. Lì $\psi_i(x) = 1$, e gli altri termini sono almeno $0$.
3. L'applicazione quoziente è iniettiva su ogni copia di $\mathbb{R}$ ed è aperta, quindi è un omeomorfismo di ogni copia su un insieme aperto, e questi due insiemi ricoprono la retta con due origini.
:::

::: answer chk:ury-completely-regular
1. Per usare il @thm:ury-urysohn su $\{ x \}$ e $F$, l'insieme $\{ x \}$ deve essere chiuso.
2. No. Non è regolare per l'@ex:sax-k-line, e uno spazio completamente regolare è regolare per la @prop:ury-hierarchy.
3. L'insieme $\{ y \}$ è chiuso e non contiene $x$, quindi esiste una funzione continua $f \colon X \to [0, 1]$ con $f(x) = 0$ e $f(y) = 1$. La coordinata $f$ di $e(x)$ è $0$, e quella di $e(y)$ è $1$.
:::

## Esercizi

::: solution exr:ury-metric-formula
Le distanze sono $d(x, A) = \max(x, 0)$, e $d(x, B) = 2 - x$ per $x \le 2$, $0$ su $[2, 3]$ e $x - 3$ per $x \ge 3$. Quindi $g = 0$ su $(-\infty, 0]$, $g(x) = x/2$ su $[0, 2]$, $g = 1$ su $[2, 3]$ e $g(x) = x/(2x - 3)$ per $x \ge 3$. Su $[3, \infty)$ la funzione cala da $1$ verso $\tfrac12$ e resta sopra $\tfrac12$. Quindi $\{ g < \tfrac14 \} = (-\infty, \tfrac12)$ e $\{ g < \tfrac12 \} = (-\infty, 1)$. Per $x > 3$, $x/(2x - 3) < \tfrac34$ esattamente quando $x > \tfrac92$, quindi $\{ g < \tfrac34 \} = (-\infty, \tfrac32) \cup (\tfrac92, \infty)$.
:::

::: solution exr:ury-partition-03
Sia $\varphi_1 = 1$ su $[0, \tfrac54]$, $\varphi_1(x) = \tfrac72 - 2x$ su $[\tfrac54, \tfrac74]$ e $\varphi_1 = 0$ su $[\tfrac74, 3]$, e sia $\varphi_2 = 1 - \varphi_1$. Tutte e due sono continue, con valori in $[0, 1]$. Il supporto di $\varphi_1$ è $[0, \tfrac74] \subseteq [0, 2)$, e quello di $\varphi_2$ è $[\tfrac54, 3] \subseteq (1, 3]$.
:::

::: solution exr:ury-supports
1. La funzione non è $0$ esattamente su $(-1, 1)$, quindi il supporto è $[-1, 1]$.
2. La funzione è $0$ in $0$ e nei punti $1/(k\pi)$ con $k$ intero non nullo. L'insieme dove non è $0$ è denso in $\mathbb{R}$, quindi il supporto è $\mathbb{R}$.
3. La funzione non è $0$ esattamente su $(0, \infty)$, quindi il supporto è $[0, \infty)$.
:::

::: solution exr:ury-converse-proof
Siano $A$ e $B$ insiemi chiusi disgiunti, e sia $f$ come nell'enunciato. Gli insiemi $U = f^{-1}([0, \tfrac12))$ e $V = f^{-1}((\tfrac12, 1])$ sono aperti, poiché $f$ è continua. Sono disgiunti, $A \subseteq U$ poiché $f = 0$ su $A$, e $B \subseteq V$ poiché $f = 1$ su $B$. Con la proprietà $T_1$, $X$ è normale.
:::

::: solution exr:ury-cr-regular
Sia $X$ completamente regolare, $F$ chiuso e $x \notin F$. Prendi $f$ con $f(x) = 0$ e $f = 1$ su $F$. Allora $f^{-1}([0, \tfrac12))$ e $f^{-1}((\tfrac12, 1])$ sono insiemi aperti disgiunti che contengono il primo $x$ e il secondo $F$. Con la proprietà $T_1$, $X$ è regolare.
:::

::: solution exr:ury-extend-gap
I buchi sono $(-\infty, 0)$, $(0, 1)$, $(1, 2)$ e $(3, \infty)$. Il metodo dà $F = 1$ su $(-\infty, 0]$, $F(x) = 1 - 2x$ su $[0, 1]$, $F = -1$ su $[1, 2]$, poiché $f(2) = -1$, poi $F(x) = 2x - 5$ su $[2, 3]$ e $F = 1$ su $[3, \infty)$. I pezzi coincidono agli estremi, quindi $F$ è continua per il @thm:tmap-pasting, e $|F| \le 1$. Un secondo prolungamento sostituisce $1 - 2x$ su $[0, 1]$ con $\cos \pi x$, che passa anche lui da $1$ a $-1$ e resta in $[-1, 1]$.
:::

::: solution exr:ury-tietze-normal
Siano $A$ e $B$ insiemi chiusi disgiunti. La funzione $f$ con $f = 0$ su $A$ e $f = 1$ su $B$ è continua sull'insieme chiuso $A \cup B$, per il @thm:tmap-pasting, poiché $A$ e $B$ sono chiusi in $A \cup B$. Per l'ipotesi si prolunga a una funzione continua $F \colon X \to [0, 1]$. Allora $X$ è normale per la @prop:ury-converse.
:::

::: solution exr:ury-sorgenfrey-cr
La retta di Sorgenfrey è uno spazio $T_1$, poiché è regolare. Sia $F$ chiuso e $x \notin F$. Un insieme della base $[x, b)$ è contenuto nell'insieme aperto $X \setminus F$. Sia $f = 0$ su $[x, b)$ e $f = 1$ altrove. L'insieme $[x, b)$ è aperto, ed è chiuso poiché il suo complementare $(-\infty, x) \cup [b, \infty)$ è aperto. Quindi la controimmagine di ogni insieme tramite $f$ è uno tra $\varnothing$, $[x, b)$, il suo complementare e $\mathbb{R}$, tutti aperti, e $f$ è continua. Su $\mathbb{R}$ l'insieme $[x, b)$ non è aperto, quindi lì $f$ non è continua: in $x$ fa un salto.
:::

::: solution exr:ury-dyadic-compute
1. I due insiemi sono unioni di colonne intere. La chiusura di un'unione di colonne è un'unione di colonne, e la distanza in passi da un'unione di colonne dipende solo da $x$, quindi ogni $U_k$ è un'unione di colonne e la funzione dipende solo da $x$. Con profondità $3$ i valori cambiano alle colonne $7, 20, 33, 46, 60, 73, 87$ e $100$, distanziate di circa $13$ colonne, e con profondità $6$ circa ogni $1.7$ colonne.
2. L'insieme $U_0$ è la chiusura di $A$, le colonne $x \le 6$, e $U_{128}$ è il complementare di $B$, le colonne $x \le 113$. Ognuno dei $128$ passi aggiunge almeno una colonna, ma ci sono solo $107$ colonne da $7$ a $113$.
3. In termini di passi, $d(x, A) = x - 5$ e $d(x, B) = 114 - x$ tra le strisce, quindi la funzione metrica è $(x - 5)/109$. Con profondità $6$ le due funzioni differiscono meno di $0.03$ in ogni colonna, e di circa $0.13$ con profondità $3$. La differenza viene dall'arrotondamento ai multipli di $1/2^n$ e dalle chiusure nella costruzione.
:::

::: solution exr:ury-lean
Le controimmagini di $(-\infty, \tfrac12)$ e $(\tfrac12, \infty)$ tramite la funzione di Urysohn sono gli insiemi aperti.

```lean
example {X : Type*} [TopologicalSpace X] [NormalSpace X] {s t : Set X}
    (hs : IsClosed s) (ht : IsClosed t) (hd : Disjoint s t) :
    ∃ U V : Set X, IsOpen U ∧ IsOpen V ∧ s ⊆ U ∧ t ⊆ V ∧ Disjoint U V := by
  obtain ⟨f, hfs, hft, -⟩ := exists_continuous_zero_one_of_isClosed hs ht hd
  refine ⟨f ⁻¹' Set.Iio (1 / 2), f ⁻¹' Set.Ioi (1 / 2),
    isOpen_Iio.preimage f.continuous, isOpen_Ioi.preimage f.continuous, ?_, ?_, ?_⟩
  · intro x hx
    have h0 : f x = 0 := by simpa using hfs hx
    show f x < 1 / 2
    rw [h0]
    norm_num
  · intro x hx
    have h1 : f x = 1 := by simpa using hft hx
    show (1 : ℝ) / 2 < f x
    rw [h1]
    norm_num
  · rw [Set.disjoint_left]
    intro x hx hx'
    exact lt_asymm (show f x < 1 / 2 from hx) (show (1 : ℝ) / 2 < f x from hx')
```
:::

::: solution exr:ury-manifold-proof
1. Sia $g_i = \varphi_i h_i$ su $U_i$ e $g_i = 0$ su $X \setminus \operatorname{supp} \varphi_i$. Sull'intersezione $\varphi_i = 0$, quindi le due definizioni coincidono. I due insiemi sono aperti e ricoprono $X$, poiché $\operatorname{supp} \varphi_i \subseteq U_i$. Ogni definizione è continua sul proprio insieme, quindi $g_i$ è continua per il @thm:tmap-pasting.
2. Sia $F(x) = F(y)$. Poiché $\sum_i \varphi_i(x) = 1$, qualche $\varphi_i(x) > 0$, e allora $\varphi_i(y) = \varphi_i(x) > 0$. Quindi $x$ e $y$ appartengono a $\operatorname{supp} \varphi_i \subseteq U_i$, e $\varphi_i(x) h_i(x) = \varphi_i(y) h_i(y)$ dà $h_i(x) = h_i(y)$. La carta $h_i$ è iniettiva, quindi $x = y$.
3. L'applicazione $F$ è una biiezione continua dallo spazio compatto $X$ alla sua immagine, uno spazio di Hausdorff. Per il @thm:tcpt-homeomorphism è un omeomorfismo sull'immagine, quindi è un'immersione.
:::

::: solution exr:ury-cube-proof
1. L'intervallo $[0, 1]$ è uno spazio metrico, quindi è normale per il @thm:sax-metric-normal e completamente regolare per la @prop:ury-hierarchy. Il prodotto $[0, 1]^J$ e ognuno dei suoi sottospazi sono completamente regolari per la parte 3 della proposizione. Lo è anche ogni spazio omeomorfo a uno di questi.
2. Sia $x \ne y$. L'insieme $\{ y \}$ è chiuso, quindi qualche $f \in J$ ha $f(x) = 0$ e $f(y) = 1$. Allora $e(x)$ ed $e(y)$ differiscono nella coordinata $f$.
3. Sia $y \in X$ con $p_f(e(y)) = f(y) < 1$. Allora $y \in U$, poiché $f = 1$ fuori da $U$. Quindi $e(U)$ contiene l'insieme $e(X) \cap p_f^{-1}([0, 1))$, che è aperto in $e(X)$ e contiene $e(x)$. Quindi $e(U)$ è aperto in $e(X)$. L'applicazione $e$ è continua, iniettiva e aperta sull'immagine, quindi è un'immersione.
:::

::: solution exr:ury-moore-cr
Il piano di Moore è uno spazio $T_1$, poiché è regolare. Il disco $D$ è l'insieme dei punti con $(u - a)^2 + (v - \varepsilon)^2 < \varepsilon^2$, cioè $(u - a)^2 + v^2 < 2 \varepsilon v$. Quindi per $v > 0$ il quoziente $q(u, v) = ((u - a)^2 + v^2)/(2 \varepsilon v)$ è minore di $1$ esattamente su $D$, e $f < 1$ esattamente su $\{ p \} \cup D$.

La funzione è continua nei punti con $v > 0$, dove $q$ è continua e la topologia è quella usuale. In $p$: l'insieme della base di raggio $\delta$ in $p$ è l'insieme dove $(u - a)^2 + v^2 < 2 \delta v$, e lì $q < \delta/\varepsilon$. Quindi lì $f < \delta/\varepsilon$, e $f$ è continua in $p$. In un altro punto $(b, 0)$ dell'asse, prendi $\delta = |b - a|/2$. Sull'insieme della base di raggio $\delta$ in $(b, 0)$ vale $|u - a| > \delta$ e $v < 2\delta$, quindi $q > \delta^2/(4 \varepsilon \delta) = \delta/(4\varepsilon)$. Riduci il raggio a $\eta \le \delta$: allora $v < 2\eta$ e $q > \delta^2/(4 \varepsilon \eta)$, che è almeno $1$ quando $\eta \le \delta^2/(4\varepsilon)$. Quindi $f = 1$ in un intorno di $(b, 0)$.

Quindi per ogni chiuso $F$ con $p \notin F$, un insieme della base $\{ p \} \cup D$ non incontra $F$, e $f$ vale $0$ in $p$ e $1$ su $F$. Per un punto $x$ sopra l'asse e un chiuso $F \not\ni x$, prendi un disco $B(x, s)$ che sta sopra l'asse e non incontra $F$, e poni $f(y) = \min(1, |y - x|/s)$. È continua per la topologia usuale del semipiano chiuso, quindi per la topologia di Moore più fine, e vale $1$ su $F$.
:::

::: solution exr:ury-urysohn-paper
1. Sia $f$ una funzione di Urysohn per gli insiemi chiusi $\{ x \}$ e $\{ y \}$. L'immagine $f(X)$ è connessa e contiene $0$ e $1$, quindi è $[0, 1]$. Scegli un punto di $X$ sopra ogni $t \in [0, 1]$. Questi punti sono distinti, quindi $|X| \ge \mathfrak{c}$.
2. Uno spazio numerabile $X$ è uno spazio di Lindelöf: da un ricoprimento aperto scegli un insieme per ogni punto. Uno spazio regolare di Lindelöf è normale per il @thm:sax-lindelof-normal. Se $X$ fosse connesso con due punti, la parte 1 darebbe $\mathfrak{c}$ punti.
3. Lo spazio di Urysohn è uno spazio di Hausdorff che non è regolare. Uno spazio di Hausdorff può non avere funzioni di Urysohn, e la parte 1 richiede la normalità.
:::

::: solution exr:ury-tietze-paper
1. Per $a \in A$ vale $d(x, a) \ge d(x, A) > 0$ e $f(a) \ge 1$, quindi ogni termine è almeno $1$, e $F(x) \ge 1$. Ogni termine è al massimo $2 d(x, a)/d(x, A)$, e l'estremo inferiore di $d(x, a)$ al variare di $a \in A$ è $d(x, A)$, quindi $F(x) \le 2$.
2. Sia $x_0 \notin A$ e $\rho = d(x_0, A) > 0$, e sia $d(x, x_0) < \delta \le \rho/4$. Allora $d(x, a)$ è entro $\delta$ da $d(x_0, a)$ per ogni $a$, e $d(x, A)$ è entro $\delta$ da $\rho$, quindi $d(x, A) \ge \tfrac34 \rho$. Chiama $a \in A$ lontano quando $d(x_0, a) > 3\rho$. Per un $a$ lontano il termine in $x$ è almeno $(3\rho - \delta)/(\rho + \delta) > 2$, e lo è anche il termine in $x_0$. Poiché $F \le 2$ in tutti e due i punti, l'estremo inferiore in tutti e due i punti è l'estremo inferiore sugli altri $a$. Per questi $a$,
$$ \Big| \frac{d(x, a)}{d(x, A)} - \frac{d(x_0, a)}{d(x_0, A)} \Big| \le \frac{|d(x, a) - d(x_0, a)|}{d(x, A)} + d(x_0, a) \frac{|d(x_0, A) - d(x, A)|}{d(x, A)\, d(x_0, A)} \le \frac{4\delta}{3\rho} + \frac{4\delta}{\rho} , $$
quindi i termini in $x$ e $x_0$ differiscono al massimo di $C\delta$ con $C = 32/(3\rho)$, poiché $f \le 2$. Due estremi inferiori di famiglie che termine a termine differiscono al massimo di $C\delta$ differiscono al massimo di $C\delta$. Quindi $|F(x) - F(x_0)| \le C\delta$, e $F$ è continua in $x_0$.
3. Scegli $\eta > 0$ con $|f(a) - f(a_0)| < \varepsilon/2$ per $a \in A$ con $d(a, a_0) < \eta$, e sia $\delta \le \eta/3$. I punti $x \in A$ con $d(x, a_0) < \delta$ soddisfano $|F(x) - f(a_0)| < \varepsilon/2$. Sia $x \notin A$ con $d(x, a_0) < \delta$, quindi $d(x, A) < \delta$. Minorazione: un termine con $d(a, a_0) < \eta$ è almeno $f(a) > f(a_0) - \varepsilon/2$, e un termine con $d(a, a_0) \ge \eta$ ha $d(x, a) \ge \eta - \delta \ge 2\delta$, quindi è almeno $2 \ge f(a_0)$. Quindi $F(x) \ge f(a_0) - \varepsilon/2$. Maggiorazione: prendi $a \in A$ con $d(x, a) < (1 + \varepsilon/8)\, d(x, A)$, che è minore di $2\delta$ quando $\varepsilon < 8$. Allora $d(a, a_0) < 3\delta \le \eta$, quindi $f(a) < f(a_0) + \varepsilon/2$, e il termine in $a$ è minore di $(f(a_0) + \varepsilon/2)(1 + \varepsilon/8) \le f(a_0) + \varepsilon/2 + \varepsilon/4 + \varepsilon^2/16$, che è minore di $f(a_0) + \varepsilon$ per $\varepsilon < 4$. Quindi $|F(x) - F(a_0)| < \varepsilon$.
:::
