---
title: Soluzioni
source: content/N3-real-analysis/02-open-closed/solutions.md
source_hash: "e3d8ebf4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mtop-open-sets
1. L'insieme $\{x_1 x_2 > 0\}$ è l'unione del primo quadrante aperto e del terzo quadrante aperto. Se $x$ è un punto del primo quadrante, la palla di raggio $\min(x_1, x_2)$ centrata in $x$ è contenuta nel quadrante, e lo stesso vale per il terzo quadrante. Il punto $(1, 0)$ appartiene a $\{x_1 x_2 \ge 0\}$, e ogni palla centrata in esso contiene $(1, -r/2)$, dove $x_1 x_2 < 0$.
2. No: ogni intervallo attorno a un numero razionale contiene numeri irrazionali. Con la metrica discreta ogni insieme è aperto, quindi $\mathbb{Q}$ è aperto.
3. Sia $s = \sup_k |x_k| < 1$ e $r = 1 - s$. Se $d_\infty(x, y) < r/2$, allora $|y_k| \le s + r/2$ per ogni $k$, quindi $\sup_k |y_k| < 1$. Dunque $B(x, r/2)$ è contenuto nell'insieme.
:::

::: answer chk:mtop-convergence
1. Il limite è $(0, 2)$, poiché $d_1(x_n, (0, 2)) = 1/n + 1/n^2 \le 2/n$. La scelta $N = 200$ funziona.
2. La distanza $d_\infty(x_n, 0) = 1/n$, quindi $x_n \to 0$. Inoltre $d_\infty(y_n, 0) = 1/n$, quindi $y_n \to 0$.
3. La somma parziale è $(3^n - 1)/2$, e $|\tfrac{3^n - 1}{2} - (-\tfrac12)|_3 = |\tfrac{3^n}{2}|_3 = 3^{-n}$. Dunque il limite è $-\tfrac12$.
:::

::: answer chk:mtop-closed-sets
1. $\mathbb{Z}$ è chiuso, senza punti di accumulazione. L'insieme $\{1/n\}$ non è chiuso: il suo unico punto di accumulazione è $0$, che non contiene. L'insieme $\{0\} \cup \{1/n\}$ è chiuso, con punto di accumulazione $0$.
2. Se $x_n$ appartiene alla circonferenza e $x_n \to x$, allora ogni coordinata converge, e $x_{n,1}^2 + x_{n,2}^2 = 1$ dà $x_1^2 + x_2^2 = 1$ nel limite.
3. Se $x_n \to x$ in $\ell^\infty$, allora $x_{n,k} \to x_k$ per ogni $k$, e un limite di numeri $\ge 0$ è $\ge 0$. Per il @thm:mtop-closed-sequential l'insieme è chiuso.
:::

::: answer chk:mtop-closure
1. L'interno è vuoto, poiché ogni intervallo attorno a $1/n$ contiene punti esterni all'insieme. La chiusura è $\{0\} \cup \{1/n\}$, e il bordo è la chiusura.
2. L'interno è il disco aperto privato dell'origine, $0 < x^2 + y^2 < 1$. La chiusura è il disco chiuso $x^2 + y^2 \le 1$. Il bordo è la circonferenza $x^2 + y^2 = 1$ unita all'origine.
3. Entrambi gli insiemi contengono $A$ e $B$. L'insieme $\overline{A} \cup \overline{B}$ è chiuso e contiene $A \cup B$, quindi contiene $\overline{A \cup B}$ per il @thm:mtop-closure-limits. Viceversa $\overline{A} \subseteq \overline{A \cup B}$, poiché ogni palla che interseca $A$ interseca $A \cup B$, e analogamente per $B$.
:::

::: answer chk:mtop-dense
1. Sì: per $x < y$ esiste un razionale $q \ne 0$ compreso tra $x/\sqrt 2$ e $y/\sqrt 2$, e $q \sqrt 2$ è un numero irrazionale in $(x, y)$. Sì: per $x < y$ scegli $k$ tale che $2^{-k} < y - x$; un opportuno multiplo $m/2^k$ appartiene a $(x, y)$.
2. Per $x \in \ell^1$, la troncatura $(x_1, \dots, x_N, 0, \dots)$ dista da $x$ in $d_1$ la quantità $\sum_{k > N} |x_k|$, che tende a 0. In $\ell^\infty$ la successione $(1, 1, 1, \dots)$ dista almeno 1 da ogni successione con un numero finito di termini non nulli.
3. No. Per un intero $n$, $\tfrac12 - n = \tfrac{1 - 2n}{2}$, e $1 - 2n$ è dispari, quindi $|\tfrac12 - n|_2 = 2$. La palla $B(\tfrac12, 1)$ non contiene alcun intero.
:::

::: answer chk:mtop-equivalent
1. In $\mathbb{R}^3$, $d_1 \le 3\, d_\infty$, quindi $s = r/3$ funziona.
2. No. Per la metrica 2-adica $2^n \to 0$, mentre per la metrica usuale $2^n$ non ha limite. Per la @prop:mtop-equivalent-same-open le metriche non sono equivalenti.
3. L'applicazione $x \mapsto x^3$ è una biiezione strettamente crescente di $\mathbb{R}$, continua con inversa continua. Dunque $x_n \to x$ esattamente quando $x_n^3 \to x^3$, e si applica il punto 3 della @prop:mtop-equivalent-same-open. Il rapporto $|x^3 - y^3|/|x - y| = x^2 + xy + y^2$ assume tutti i valori in $(0, \infty)$, quindi nessuna delle due metriche è al più un multiplo costante dell'altra.
:::

::: answer chk:mtop-subspaces
1. Sì, poiché $(0, 1] = [-1, 1] \cap (0, 2)$ è la traccia di un insieme aperto. In $[0, 1]$ è $[0, 1] \cap (0, 2)$, quindi è aperto. In $(0, 2)$ è $(0, 2) \cap [0, 1]$, quindi è chiuso.
2. La palla di raggio $\tfrac{1}{n} - \tfrac{1}{n+1}$ centrata in $1/n$ incontra il sottospazio solo in $1/n$. Ogni palla centrata in $0$ contiene $1/n$ per $n$ abbastanza grande, quindi $\{0\}$ non è aperto.
3. Gli insiemi aperti sono gli insiemi $\{ (x, 0) : x \in U \}$ con $U$ aperto in $\mathbb{R}$, poiché il disco $B((x, 0), r)$ interseca l'asse nell'intervallo di raggio $r$ centrato in $x$.
:::

## Esercizi

::: solution exr:mtop-open-closed-practice
1. $(0, 1]$ non è né aperto né chiuso: nessun intervallo attorno a 1 vi è contenuto, e $0$ è un punto di accumulazione dei suoi punti. $\mathbb{Z}$ è chiuso ma non aperto. $\{1/n\}$ non è né aperto né chiuso, poiché non contiene il suo punto di accumulazione $0$. I numeri irrazionali formano un insieme che non è né aperto né chiuso, poiché ogni intervallo contiene numeri razionali e irrazionali.
2. $\{xy > 1\}$ è aperto, come insieme dove una funzione continua supera 1; direttamente, se $xy > 1$ il prodotto resta maggiore di 1 per punti abbastanza vicini. Il disco privato del diametro verticale, $\{x^2 + y^2 \le 1, x \ne 0\}$, non è né aperto né chiuso: $(1, 0)$ gli appartiene e ha punti esterni all'insieme vicini quanto si vuole, e $(0, \tfrac12)$ è un punto di accumulazione dei suoi punti. $\mathbb{Q} \times \mathbb{Q}$ non è né aperto né chiuso.
3. $\{x_1 > 0\}$ è aperto: la palla di raggio $x_1$ centrata in $x$ è contenuta in esso. $\{x_k > 0 \text{ per ogni } k\}$ non è né aperto né chiuso. Non è aperto, come nell'@ex:mtop-open-sets con $x_k = 1/k$. Non è chiuso, poiché $\tfrac1n (1, 1, \dots) \to 0$.
:::

::: solution exr:mtop-linf-limits
1. $d_\infty(x_n, 0) = 1/n$, quindi $x_n \to 0$.
2. Il limite è $x = (1, \tfrac12, \tfrac13, \dots)$, poiché $d_\infty(x_n, x) = \tfrac{1}{n+1}$.
3. Un eventuale limite avrebbe le coordinate di $(1, 1, 1, \dots)$, ma $d_\infty(x_n, (1, 1, \dots)) = 1$. Quindi non esiste limite.
4. Un limite in $\ell^1$ sarebbe anche il limite di ciascuna coordinata, quindi sarebbe $(1, \tfrac12, \tfrac13, \dots)$, che non appartiene a $\ell^1$. Quindi la successione non ha limite in $\ell^1$.
:::

::: solution exr:mtop-closure-practice
1. Interno $\emptyset$, chiusura $[0, 1]$, bordo $[0, 1]$.
2. La funzione $y - x^2$ è continua, quindi l'interno è l'insieme stesso, la chiusura è $\{y \le x^2\}$, e il bordo è la parabola $y = x^2$.
3. Ogni $1/m = \tfrac{1}{2m} + \tfrac{1}{2m}$ appartiene ad $A$. I punti di accumulazione sono i numeri $1/m$ e $0$, quindi la chiusura è $A \cup \{0\}$. L'interno è vuoto, poiché $A$ è numerabile, e il bordo è $A \cup \{0\}$.
4. Ogni insieme è aperto e chiuso, quindi $\operatorname{int} A = \overline{A} = A$ e $\partial A = \emptyset$.
:::

::: solution exr:mtop-boundary-closed
1. Per il punto 4 del @thm:mtop-closure-limits, $X \setminus \operatorname{int} A = \overline{X \setminus A}$. Dunque $\partial A = \overline{A} \setminus \operatorname{int} A = \overline{A} \cap \overline{X \setminus A}$, un'intersezione di insiemi chiusi. La formula è la stessa per $A$ e per $X \setminus A$.
2. Se $A$ è aperto e chiuso, $\overline{A} = A = \operatorname{int} A$, quindi $\partial A = \emptyset$. Se $\partial A = \emptyset$, allora $\overline{A} \subseteq \operatorname{int} A \subseteq A \subseteq \overline{A}$, quindi i tre insiemi sono uguali.
3. Un punto appartiene a $\operatorname{int} A$ quando una palla è contenuta in $A$, appartiene a $\operatorname{int}(X \setminus A)$ quando una palla non interseca $A$, e appartiene a $\partial A$ quando nessuna delle due condizioni si verifica.
4. Per $A = \mathbb{Q}$, $\partial A = \mathbb{R}$ e $\partial \mathbb{R} = \emptyset$.
:::

::: solution exr:mtop-derived-closed
1. Una palla centrata in $x$ di raggio minore della minima distanza positiva da $x$ ai finiti punti di $A$ non contiene punti di $A$ diversi da $x$. Dunque $A' = \emptyset \subseteq A$, e $A$ è chiuso.
2. Sia $x$ un punto di accumulazione di $A'$ e $r > 0$. La palla $B(x, r)$ contiene un punto $y \in A'$, e una palla centrata in $y$ contenuta in $B(x, r)$ contiene infiniti punti di $A$ per la @prop:mtop-limit-point-sequence. Dunque $x \in A'$, e $A'$ contiene i suoi punti di accumulazione.
3. La prima formula è il punto 1 del @thm:mtop-closure-limits. Per la seconda, una palla con infiniti punti di $A \cup B$ ha infiniti punti di $A$ oppure di $B$. Se $x$ non appartiene ad $A' \cup B'$, una palla centrata in $x$ ha un numero finito di punti di $A$ e un'altra ne ha un numero finito di $B$, e la palla più piccola ha un numero finito di punti di $A \cup B$.
:::

::: solution exr:mtop-normed-ball-closure
1. La chiusura è contenuta in $\overline{B}(x, r)$, che è chiuso. Se $d(x, y) = r$, i punti $y_t = x + t(y - x)$ per $0 < t < 1$ soddisfano $d(x, y_t) = t r < r$ e $d(y_t, y) = (1 - t) r \to 0$. Dunque $y$ appartiene alla chiusura. Per l'interno: se $d(x, y) = r$, i punti $x + t(y - x)$ con $t > 1$ sono vicini a $y$ ma esterni a $\overline{B}(x, r)$, quindi $y$ non è interno.
2. I valori di $|\cdot|_2$ sono $0$ e le potenze di 2, quindi $|x|_2 < 1$ esattamente quando $|x|_2 \le \tfrac12$. Le palle chiuse sono chiuse, quindi $B(0, 1)$ è chiuso e coincide con la sua chiusura. Non contiene $1$, che appartiene a $\overline{B}(0, 1)$.
3. Sia $d(x, y) \ge r$. Se $z \in B(x, r) \cap B(y, r)$, la disuguaglianza ultrametrica dà $d(x, y) \le \max(d(x, z), d(z, y)) < r$, una contraddizione. Dunque $B(y, r)$ non interseca $B(x, r)$, e il complementare di $B(x, r)$ è aperto.
:::

::: solution exr:mtop-integers-open
1. $B(n, \tfrac12) \cap \mathbb{Z} = \{n\}$, quindi ogni insieme di un punto è aperto, e ogni unione di essi è aperta. Ogni complementare è allora aperto a sua volta. Una successione convergente di interi soddisfa $|x_n - x| < \tfrac12$ per $n$ abbastanza grande, il che lascia un solo intero.
2. L'applicazione $n \mapsto 1/n$ è iniettiva, quindi $d$ è una metrica per l'@ex:ms-metric-from-injection. La palla di raggio $\tfrac1n - \tfrac{1}{n+1}$ centrata in $n$ è $\{n\}$, quindi ogni insieme è aperto rispetto a $d$, come rispetto a $\delta$. Ma $d(n, n+1) \to 0$ mentre $\delta(n, n + 1) = 1$.
3. $\{2\} = Y \cap (1, 3)$ è aperto e $\{2\} = Y \cap [2, 2]$ è chiuso. Il suo complementare $[0, 1)$ in $Y$ è allora chiuso e aperto.
:::

::: solution exr:mtop-arctan-metric
1. La funzione $\arctan$ è iniettiva, quindi $d$ è una metrica per l'@ex:ms-metric-from-injection. È continua e strettamente crescente, con inversa continua $\tan$ su $(-\pi/2, \pi/2)$. Dunque $x_n \to x$ esattamente quando $\arctan x_n \to \arctan x$, e si applica il punto 3 della @prop:mtop-equivalent-same-open.
2. $d(x, y) < \pi$ per ogni $x$ e $y$, mentre $|x - y|$ non è limitato. Dunque $|x - y| \le b\, d(x, y)$ non vale per nessun $b$.
3. $\arctan n \to \pi/2$, quindi $d(m, n) \to 0$. Se $n \to x$ rispetto a $d$, allora $\arctan n \to \arctan x < \pi/2$, una contraddizione.
:::

::: solution exr:mtop-closed-lean
Mathlib contiene entrambi i fatti, e il secondo richiede la proprietà `∀ᶠ n in atTop, x n ∈ s`, che vale per ogni `n`:

```lean
example {X : Type*} [MetricSpace X] (a : X) (r : ℝ) :
    IsClosed (Metric.closedBall a r) :=
  Metric.isClosed_closedBall

example {X : Type*} [MetricSpace X] {s : Set X} (hs : IsClosed s)
    {x : ℕ → X} {a : X} (hx : ∀ n, x n ∈ s)
    (ha : Filter.Tendsto x Filter.atTop (nhds a)) : a ∈ s :=
  hs.mem_of_tendsto ha (Filter.Eventually.of_forall hx)
```
:::

::: solution exr:mtop-binary-compute
1. Due parole diverse differiscono in qualche posizione, dove le lettere sono 0 e 1, quindi la massima differenza è 1. Il programma controlla $2^n (2^n - 1)/2$ coppie, circa $8 \cdot 10^6$ per $n = 12$.
2. In posizione $k$ le parole $v$ e $w_k$ differiscono, quindi $d_\infty(v, w_k) = 1$.
3. Siano $x_1, x_2, \dots$ punti di $\ell^\infty$. Arrotonda ogni termine di $x_n$ al più vicino tra 0 e 1, e fai in modo che $v$ differisca da $x_k$ arrotondato in posizione $k$. Allora $|v_k - x_{k,k}| \ge \tfrac12$, quindi $x_k \notin B(v, \tfrac12)$ per ogni $k$. Dunque la successione non incontra una delle palle, come nella dimostrazione del @thm:mtop-linf-not-separable.
:::

::: solution exr:mtop-countable-base
1. Sia $U$ aperto e $x \in U$, con $B(x, 2/m) \subseteq U$. Scegliamo $a \in D$ con $d(a, x) < 1/m$. Allora $x \in B(a, 1/m) \subseteq B(x, 2/m) \subseteq U$. Dunque $U$ è l'unione delle palle $B(a, 1/m) \subseteq U$ con $a \in D$, una famiglia numerabile.
2. Scegliamo un punto in ogni elemento non vuoto della base. Ogni palla contiene un elemento della base, quindi contiene un punto scelto, e i punti scelti formano un insieme numerabile denso.
3. Le tracce su $Y$ di una base numerabile di $X$ formano una base numerabile di $Y$ per la @prop:mtop-relatively-open, e si applica il punto 2.
4. L'insieme $\mathbb{Q} \times (\mathbb{Q} \setminus \{0\})$ è denso in $\mathbb{R}^2$ e non interseca l'asse. Dunque l'insieme denso di $X$ non ne fornisce uno per $Y$, e la dimostrazione passa per la base.
:::

::: solution exr:mtop-open-sets-of-r
1. Ogni intervallo dell'unione contiene $x$, quindi l'unione è un intervallo, ed è aperto come unione di insiemi aperti. Se $I_x$ e $I_y$ si intersecano, allora $I_x \cup I_y$ è un intervallo aperto contenuto in $U$ che contiene $x$, quindi è contenuto in $I_x$. Allo stesso modo è contenuto in $I_y$, e $I_x = I_y$.
2. Un numero razionale in ogni intervallo dà una funzione iniettiva dall'insieme degli intervalli in $\mathbb{Q}$, che è numerabile. Ogni punto $x$ di $U$ appartiene a $I_x$, quindi $U$ è la loro unione.
3. No. Un quadrato aperto non è unione di dischi aperti disgiunti: servirebbero due dischi, e il quadrato non può essere spezzato in due insiemi aperti non vuoti e disgiunti, come mostra il Capitolo 6.
:::

::: solution exr:mtop-sequences-c0
1. Sia $x_n \in c_0$ e $x_n \to x$ in $\ell^\infty$. Dato $\varepsilon$, scegliamo $n$ tale che $d_\infty(x_n, x) < \varepsilon/2$, e poi $K$ tale che $|x_{n,k}| < \varepsilon/2$ per $k \ge K$. Allora $|x_k| < \varepsilon$ per $k \ge K$, quindi $x \in c_0$.
2. Le successioni di numeri razionali con un numero finito di termini non nulli formano un insieme numerabile. Dato $x \in c_0$ e $\varepsilon$, scegliamo $K$ tale che $|x_k| < \varepsilon/2$ per $k > K$, e razionali $q_k$ a distanza minore di $\varepsilon/2$ da $x_k$ per $k \le K$. Allora $d_\infty(x, q) < \varepsilon$.
3. Le funzioni indicatrici $\chi_S$ dei sottoinsiemi $S$ di $X$ sono a distanza 1 a due a due. Un insieme infinito $X$ contiene una copia di $\mathbb{N}$, quindi ha una quantità non numerabile di sottoinsiemi per il @cor:card-power-nat-uncountable. La dimostrazione del @thm:mtop-linf-not-separable funziona allora anche qui.
:::

::: solution exr:mtop-cantor-set
1. Ogni $C_n$ è un'unione finita di intervalli chiusi, quindi è chiuso, e $C$ è un'intersezione di insiemi chiusi. L'insieme $C_n$ non contiene alcun intervallo di lunghezza maggiore di $3^{-n}$, quindi $C$ non contiene alcun intervallo.
2. Sia $x \in C$ e $r > 0$. Scegliamo $n$ tale che $3^{-n} < r$. Il punto $x$ appartiene a un intervallo di $C_n$ di lunghezza $3^{-n}$, ed entrambi gli estremi appartengono a $C$. Uno di essi è diverso da $x$ e appartiene a $B(x, r)$.
3. Le prime $n$ cifre ternarie di $x$ determinano l'intervallo di $C_n$ che contiene $x$. Rimuovere i terzi centrali elimina i numeri che richiedono una cifra 1 in qualche posizione. L'applicazione da $\{0, 1\}^{\mathbb{N}}$ che manda $(b_k)$ in $\sum 2 b_k 3^{-k}$ è iniettiva e ha immagine $C$, quindi $C$ è non numerabile per il @thm:cantor-diagonal.
:::

::: solution exr:mtop-derived-sets
1. $A' = \{0\} \cup \{1/m : m \ge 1\}$, $A^{(2)} = \{0\}$ e $A^{(3)} = \emptyset$.
2. L'insieme delle somme $1/n_1 + \dots + 1/n_k$ con ogni $n_i \ge 1$. Il suo insieme derivato è l'insieme di tali somme con $k - 1$ termini insieme a 0, e per induzione si ottiene $A^{(k)} = \{0\}$.
3. Sia $A_k$ un insieme come nel punto 2, riscalato in modo che sia contenuto in $[0, \tfrac12]$, e sia $A = \bigcup_k (k + A_k)$. Allora $A^{(j)}$ contiene il punto $k$ esattamente quando $k \ge j$, quindi ogni $A^{(j)}$ è non vuoto e nessun punto appartiene a tutti.
:::

::: solution exr:mtop-cantor-bendixson
1. Sia $x \in F \setminus P$. Un qualche intorno di $x$ interseca $F$ in un insieme numerabile, e un intorno più piccolo $J$ con estremi razionali contiene $x$ e fa lo stesso. Questi intervalli $J$ sono una quantità numerabile, e $F \setminus P$ è contenuto nell'unione degli insiemi numerabili $F \cap J$.
2. Un punto di condensazione di $F$ è un punto di accumulazione di $F$, quindi appartiene a $F$, che è chiuso. Se $x$ è un punto di accumulazione di $P$, ogni palla centrata in $x$ contiene una palla centrata in un punto di $P$, quindi contiene una quantità non numerabile di punti di $F$; così $P$ è chiuso. Se $x \in P$ e $B(x, r)$ intersecasse $P$ solo in $x$, allora $B(x, r) \cap F$ sarebbe contenuto in $\{x\}$ unito a $B(x, r) \cap (F \setminus P)$, che è numerabile per il punto 1, una contraddizione.
3. $F = P \cup (F \setminus P)$.
:::

::: solution exr:mtop-perfect-uncountable
1. Si parte da un intervallo chiuso $I_\emptyset$ di lunghezza al più 1 il cui interno interseca $P$. Dato $I_s$, il suo interno interseca $P$ in un punto $x$, che non è isolato, quindi l'interno contiene due punti distinti $y$ e $z$ di $P$. Scegliamo intervalli chiusi disgiunti centrati in $y$ e $z$ contenuti in $I_s$, con $y$ e $z$ al loro interno e di lunghezza al più $2^{-|s| - 1}$.
2. Gli intervalli lungo $\sigma$ sono incapsulati e chiusi con lunghezze tendenti a 0, quindi per la proprietà degli intervalli incapsulati (@prop:reals-nested-intervals) intersecano in un solo punto $f(\sigma)$. Ciascuno contiene un punto di $P$, e questi punti convergono a $f(\sigma)$, quindi $f(\sigma) \in P$ poiché $P$ è chiuso. Se $\sigma \ne \tau$ differiscono per la prima volta in posizione $n$, allora $f(\sigma)$ e $f(\tau)$ appartengono a intervalli disgiunti.
3. Per il punto 2 e il @thm:cantor-diagonal, $P$ è non numerabile. Un insieme chiuso non numerabile è l'unione di un insieme perfetto e di un insieme numerabile per l'@exr:mtop-cantor-bendixson, e la parte perfetta è non vuota, quindi contiene una copia di questo tipo.
:::
