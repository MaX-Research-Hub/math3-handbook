---
title: Soluzioni
source: content/N3-real-analysis/04-compactness/solutions.md
source_hash: "504572a4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cpt-covers
1. Gli intervalli $(-1, n)$ con $n \ge 1$ coprono $[0, \infty)$, e un numero finito di essi ha unione $(-1, N)$, che non contiene $N$. Gli intervalli $(1/n, 1)$ con $n \ge 2$ coprono $(0, 1)$, e un numero finito di essi ha unione $(1/N, 1)$, che non contiene $1/(2N)$.
2. L'insieme $L$ è chiuso per la @prop:cpt-closed-bounded, quindi $K \cap L$ è un insieme chiuso di $X$ contenuto nell'insieme compatto $K$. Per la @prop:cpt-closed-subset è compatto.
3. No. I punti $1/n$ tendono a $0$, che non appartiene all'insieme, quindi l'insieme non è chiuso né compatto per la @prop:cpt-closed-bounded. Il punto $1$ è già nell'insieme, come $1/1$. Aggiungendo il punto $0$, l'insieme è compatto. Un ricoprimento aperto ha un elemento $U$ che contiene $0$ e un elemento $V$ che contiene $1$. Allora $U$ contiene $1/n$ per ogni $n$ abbastanza grande, e $V$ contiene $1 + 1/n$ per ogni $n$ abbastanza grande. Un altro numero finito di elementi copre i punti rimanenti.
:::

::: answer chk:cpt-sequential
1. La successione $x_n = n$ non ammette sottosuccessioni convergenti, poiché i termini di una sottosuccessione sono a due a due a distanza almeno $1$. Una successione in $\mathbb{Z}$ converge solo se è costante da un certo punto in poi. Quindi una successione in $\mathbb{Z}$ ammette una sottosuccessione convergente esattamente quando assume qualche valore infinite volte.
2. I termini stanno sulla circonferenza unitaria, che è chiusa e limitata in $\mathbb{R}^2$. Per la @prop:cpt-rm-sequential qualche sottosuccessione converge a un punto della circonferenza. Il limite sta sulla circonferenza perché questa è chiusa (@thm:mtop-closed-sequential).
3. Una sottosuccessione convergente è una successione di Cauchy, quindi due suoi termini con indici grandi sono a distanza minore di $\delta$. I termini della successione sono a due a due a distanza almeno $\delta$, quindi ciò è impossibile.
:::

::: answer chk:cpt-totally-bounded
1. Per $d_\infty$ la palla $B(s, \tfrac14)$ è un quadrato aperto di lato $\tfrac12$. In ogni coordinata, gli intervalli aperti di lunghezza $\tfrac12$ centrati in $0.2$, $0.5$ e $0.8$ coprono $[0, 1]$. Quindi i $9$ punti $(a, b)$ con $a, b \in \{0.2, 0.5, 0.8\}$ formano una $\tfrac14$-rete. Meno punti non bastano: i $9$ punti $(i/2, j/2)$ con $i, j \in \{0, 1, 2\}$ sono a due a due a distanza almeno $\tfrac12$, quindi nessuna palla di raggio $\tfrac14$ ne contiene due. Dunque $N([0, 1]^2, \tfrac14) = 9$.
2. Sia $A$ totalmente limitato e $\varepsilon > 0$. Prendiamo una $(\varepsilon/2)$-rete finita $S$ di $A$. Ogni punto $y$ della chiusura di $A$ ha un punto $a \in A$ con $d(y, a) < \varepsilon/2$, e $a$ ha un punto $s \in S$ con $d(a, s) < \varepsilon/2$. Quindi $d(y, s) < \varepsilon$, e $S$ è una $\varepsilon$-rete finita della chiusura.
3. L'applicazione $n \mapsto 2^{-n}$ è un'isometria da questo spazio sull'insieme delle potenze $2^k$, $k \in \mathbb{Z}$, di $\mathbb{R}$. Per $n = -k$ con $k \ge 1$ si ottiene $d(n, 0) = 2^k - 1$, quindi lo spazio non è limitato né totalmente limitato. La parte $\{ n \ge 0 \}$ è totalmente limitata, poiché la sua immagine è contenuta in $[0, 1]$.
:::

::: answer chk:cpt-equivalence
1. La dimostrazione suppone che $\mathbb{R}$ sia compatto, e questa ipotesi non è verificata. Per $x_n = n$, ogni $y \in \mathbb{R}$ ha la palla $B(y, 1)$, che contiene al più due termini. Queste palle coprono $\mathbb{R}$, e un sottoricoprimento finito conterrebbe solo un numero finito di termini, quindi non esiste.
2. Il numero $\tfrac16$. Per $x \le \tfrac12$ la palla $B(x, \tfrac16)$ in $[0, 1]$ è contenuta in $[0, \tfrac23)$, e per $x \ge \tfrac12$ è contenuta in $(\tfrac13, 1]$. Nessun numero maggiore funziona, poiché una palla centrata in $\tfrac12$ di raggio maggiore di $\tfrac16$ contiene $\tfrac13$ e $\tfrac23$.
3. La palla unitaria chiusa di $\ell^2$ è completa e limitata, e non è compatta per l'@ex:cpt-l2-ball-not-tb. L'insieme $\mathbb{N}$ con la metrica discreta è un altro esempio. L'intervallo $(0, 1)$ è totalmente limitato e non è compatto, poiché non è completo.
:::

::: answer chk:cpt-heine-borel
1. La palla unitaria chiusa di $\mathbb{R}^5$ rispetto a $d_1$ è chiusa e limitata, quindi è compatta. La corona circolare $1 \le d_2(x, 0) < 2$ non contiene i punti con $d_2(x, 0) = 2$, che sono punti di accumulazione dei suoi punti, quindi non è chiuso né compatto. Il grafico è limitato, ma i punti $(0, y)$ con $|y| \le 1$ sono punti di accumulazione dei suoi punti e non vi appartengono, quindi non è chiuso né compatto.
2. L'insieme è chiuso in $\ell^2$, poiché i limiti conservano le disuguaglianze $|x_n| \le 2^{-n}$, come nella dimostrazione della @prop:cpt-hilbert-cube. Per la totale limitatezza, la dimostrazione della @prop:cpt-hilbert-cube funziona con $\sum_{n > N} 4^{-n}$ al posto di $\sum_{n > N} 1/n^2$. Per il @cor:cpt-closed-totally-bounded l'insieme è compatto.
3. Il teorema dell'intersezione di Cantor (@thm:cmpl-cantor-intersection) richiede insiemi chiusi non vuoti incapsulati con diametri che tendono a $0$. Con i cubi aperti l'intersezione potrebbe essere vuota, come mostrano gli intervalli $(0, 1/n)$.
:::

::: answer chk:cpt-products
1. Un punto di $F_{n+1}$ ha $x_1 = \dots = x_{n+1} = 0$, quindi appartiene a $F_n$. Ciascun $F_n$ contiene $0$ ed $e^{(n+1)}$. Un punto dell'intersezione ha tutte le coordinate nulle, quindi l'intersezione è $\{0\}$.
2. Due punti qualsiasi tra gli $e^{(k)}$ distano $\sqrt 2$, quindi una palla di raggio $\tfrac12$ ne contiene al più uno e nessuna successione di punti distinti di $G_n$ converge. Dunque $G_n$ non ha punti di accumulazione esterni a se stesso ed è chiuso. Ciascun $G_n$ è contenuto nella palla unitaria, $G_{n+1} \subseteq G_n$, e $e^{(k)} \notin G_{k+1}$, quindi l'intersezione è vuota. Ciò non contraddice il @cor:cpt-nested-compact, poiché gli insiemi $G_n$ non sono compatti.
3. La distanza tra $0, 0, 0, \dots$ e $1, 1, 1, \dots$ è $\sum_{n \ge 1} 2^{-n} = 1$. Due successioni che differiscono solo nella posizione $n$ distano $2^{-n}$.
:::

::: answer chk:cpt-cantor-set
1. Il numero $\tfrac14 = 0.020202\dots_3$ appartiene a $C$. Il numero $\tfrac{3}{10} = 0.02200220\dots_3$ appartiene a $C$, come mostrano i passaggi $0.9, 2.7, 2.1, 0.3$ della moltiplicazione per $3$. Il numero $\tfrac59$ appartiene all'intervallo rimosso $(\tfrac13, \tfrac23)$, quindi non appartiene a $C$. Il numero $\tfrac79 = 0.20222\dots_3$ appartiene a $C$ ed è l'estremo destro dell'intervallo $[\tfrac23, \tfrac79]$ di $C_2$.
2. Se $x = \sum_k a_k 3^{-k}$ con $a_k \in \{0, 2\}$, allora $1 - x = \sum_k (2 - a_k) 3^{-k}$, poiché $\sum_k 2 \cdot 3^{-k} = 1$. Le cifre $2 - a_k$ appartengono di nuovo a $\{0, 2\}$. Quindi $x \in C$ implica $1 - x \in C$ per la @prop:cpt-cantor-digits, e il viceversa segue applicando questo risultato a $1 - x$.
3. Lo stadio $C_{10}$ ha $2^{10} = 1024$ intervalli di lunghezza $3^{-10}$, con lunghezza totale $(2/3)^{10} = 1024/59049 \approx 0.0173$.
:::

## Esercizi

::: solution exr:cpt-which-compact
1. L'insieme $[0, 1] \cup [2, 3]$ è chiuso e limitato, quindi è compatto per il @thm:cpt-heine-borel. L'insieme $\mathbb{Q} \cap [0, 1]$ non è chiuso, e $[0, \infty)$ non è limitato. L'insieme $\{ (-1)^n + 1/n \}$ ha i punti $1 + 1/n$ per $n$ pari e $-1 + 1/n$ per $n$ dispari, che tendono a $1$ e $-1$. Questi limiti non appartengono all'insieme, quindi quest'ultimo non è chiuso né compatto.
2. La circonferenza unitaria, l'arco e il triangolo chiuso sono chiusi e limitati, quindi sono compatti. Il disco aperto non è chiuso. L'insieme $xy \ge 1$ è chiuso ma non limitato, poiché contiene i punti $(n, 1/n)$. Questi due insiemi non sono compatti.
3. Un insieme compatto che contiene un insieme $S$ è chiuso, quindi contiene la chiusura di $S$. Quando $S$ è limitato, la sua chiusura è chiusa e limitata, ed è quindi il più piccolo insieme compatto che contiene $S$. Questo dà $[0, 1]$ per $\mathbb{Q} \cap [0, 1]$, e l'insieme con i due punti $\pm 1$ aggiunti per $\{ (-1)^n + 1/n \}$. Nessun insieme compatto contiene $[0, \infty)$.
:::

::: solution exr:cpt-finite-subcover
1. Ciascun $x \in [0, \tfrac12)$ appartiene a $(-1, \tfrac12)$ e ciascun $x \in [\tfrac12, 1]$ appartiene a $(\tfrac13, 2)$. Quindi i due insiemi $(-1, \tfrac12)$ e $(\tfrac13, 2)$ coprono già $[0, 1]$.
2. Ciascun $x \in [0, 1)$ soddisfa $x < 1 - 1/n$ per $n$ abbastanza grande. Gli insiemi crescono al crescere di $n$, quindi un numero finito di essi ha unione $(-1, 1 - 1/N)$, che non contiene il punto $1 - 1/N$ di $[0, 1)$.
3. L'intervallo di centro $x_j$ contiene $[x_j, x_{j+1})$, poiché $x_{j+1} = x_j + r(x_j)$. Quindi gli intervalli per $j < J$ coprono $[0, x_J)$ e l'intervallo relativo a $J$ contiene $x_J$. Poiché $r(x) \ge 0.06$, ogni passo è almeno $0.06$ e $x_j \ge 0.06j$. La ricorsione $x_{j+1} = 1.08 x_j + 0.06$ dà $x_j = 0.75 (1.08^j - 1)$. Quindi $x_{10} + r(x_{10}) = x_{11} \approx 0.9987 < 1$ e $x_{11} + r(x_{11}) \approx 1.1386 > 1$. Il minimo $J$ è $11$, e i dodici intervalli con $j = 0, \dots, 11$ sono gli intervalli colorati della @fig:cpt-opening.
:::

::: solution exr:cpt-ternary-quarter
1. La moltiplicazione per $3$ porta $\tfrac14 \to \tfrac34$ con la cifra $0$, e $\tfrac34 \to \tfrac94$ con la cifra $2$ e il resto $\tfrac14$. Quindi $\tfrac14 = 0.020202\dots_3$ e $\tfrac34 = 0.202020\dots_3$. Entrambi hanno solo le cifre $0$ e $2$, quindi entrambi appartengono a $C$ per la @prop:cpt-cantor-digits.
2. Gli intervalli di $C_n$ hanno lunghezza $3^{-n}$ e i loro estremi sono multipli di $3^{-n}$, per induzione su $n$. Un estremo $k/3^n$ ha una forma ternaria finita. Il numero $\tfrac14$ ha una forma ternaria che non termina con zeri né con due, quindi non è della forma $k/3^n$ e non è un estremo.
:::

::: solution exr:cpt-union
1. Siano $K_1, \dots, K_n$ compatti e sia $\mathcal{U}$ un ricoprimento aperto della loro unione. Copre ogni $K_j$, quindi un numero finito di suoi elementi copre $K_j$. Tutti insieme questi elementi, che sono in numero finito, coprono l'unione.
2. Sia $K$ l'intersezione e $K_0$ un elemento della famiglia. Ogni elemento è chiuso per la @prop:cpt-closed-bounded, quindi $K$ è un insieme chiuso di $X$ contenuto in $K_0$, ed è compatto per la @prop:cpt-closed-subset.
3. Gli insiemi $[n, n + 1]$ con $n \in \mathbb{N}$ sono compatti, ma la loro unione $[0, \infty)$ non è limitata. Gli insiemi $\{1/n\}$ sono compatti, ma la loro unione non è chiusa.
4. L'insieme $K \cap F$ è chiuso in $X$ e contenuto in $K$, quindi è compatto per la @prop:cpt-closed-subset.
:::

::: solution exr:cpt-separable
1. Sia $X$ totalmente limitato. Per ogni $n$ scegli una $(1/n)$-rete finita $S_n$ di $X$ con punti di $X$, per la @prop:cpt-net-inside. L'unione $S$ degli insiemi $S_n$ è numerabile. Ogni palla $B(x, r)$ contiene un punto di $S_n$ per $1/n < r$, quindi $S$ è denso.
2. I razionali formano un insieme numerabile e denso di $\mathbb{R}$. Gli interi sono a due a due a distanza almeno $1$, quindi una palla di raggio $\tfrac12$ ne contiene al più uno e nessuna famiglia finita di tali palle copre $\mathbb{R}$.
3. Per ogni insieme $E \subseteq \mathbb{N}$ sia $\chi_E$ la successione con termine $1$ nelle posizioni di $E$ e $0$ altrove. Appartiene alla palla unitaria di $\ell^\infty$. Per $E \ne F$ esiste una posizione che appartiene a uno degli insiemi e non all'altro, quindi $d_\infty(\chi_E, \chi_F) = 1$. Gli insiemi $E$ sono una quantità non numerabile. Una palla di raggio $\tfrac12$ contiene al più un $\chi_E$, quindi nessuna famiglia finita di tali palle copre la palla unitaria.
:::

::: solution exr:cpt-cantor-uncountable
1. L'applicazione $\varphi$ è una biiezione da $\{0, 1\}^{\mathbb{N}}$ su $C$, per la @prop:cpt-cantor-digits. L'insieme $\{0, 1\}^{\mathbb{N}}$ è non numerabile per il @thm:cantor-diagonal, quindi $C$ è non numerabile.
2. Lo stadio $C_n$ ha $2^{n+1}$ estremi, e un'unione numerabile di insiemi finiti è numerabile. Un sottoinsieme numerabile dell'insieme non numerabile $C$ lascia fuori una quantità non numerabile di punti di $C$. Un esempio è $\tfrac14$, per l'@exr:cpt-ternary-quarter.
:::

::: solution exr:cpt-l1-ball
1. I versori appartengono a $B$ e $d_1(e^{(m)}, e^{(n)}) = 2$ per $m \ne n$. Nessuna sottosuccessione è una successione di Cauchy, quindi $B$ non è sequenzialmente compatta e, per il @thm:cpt-sequential-equivalence, non è compatta.
2. Per $x \in \ell^1$ i termini tendono a $0$, quindi $\max_k |x_k|$ esiste. Se è minore di $\tfrac12$, allora la palla $B(x, \tfrac12 - \max_k |x_k|)$ è contenuta in $U_0$, poiché $|y_k - x_k| \le d_1(y, x)$. Dunque $U_0$ è aperto. L'insieme $U_n$ è aperto per la stessa limitazione relativa all'unico termine $n$. Un punto $x$ di $B$ esterno a $U_0$ ha $|x_k| \ge \tfrac12 > \tfrac13$ per qualche $k$, quindi appartiene a $U_k$. Una sottofamiglia finita è contenuta tra $U_0, U_1, \dots, U_n$ per qualche $n$, e $e^{(n+1)}$ non appartiene a nessuno di questi insiemi.
3. Sia $K$ l'insieme. È chiuso, poiché un limite in $\ell^1$ è anche un limite termine per termine, e i limiti conservano le disuguaglianze $|x_n| \le 2^{-n}$. Lo spazio $\ell^1$ è completo (@exr:cmpl-l1-complete), quindi per il @cor:cpt-closed-totally-bounded basta mostrare che $K$ è totalmente limitato. Dato $\varepsilon > 0$, scegliamo $N$ tale che $2^{-N} < \varepsilon/2$. Per $x \in K$, la coda $\sum_{n > N} |x_n|$ è al più $\sum_{n > N} 2^{-n} = 2^{-N}$. Le troncature dei punti di $K$ ai primi $N$ termini formano un insieme limitato di $\mathbb{R}^N$ con la metrica $d_1$. Una $(\varepsilon/2)$-rete finita di questo è una $\varepsilon$-rete finita di $K$, come nella dimostrazione della @prop:cpt-hilbert-cube.
:::

::: solution exr:cpt-discrete
1. Uno spazio finito è compatto per l'@ex:cpt-first-examples. Nella metrica discreta ogni insieme di un punto $\{x\} = B(x, \tfrac12)$ è aperto. Questi insiemi coprono $X$ e un sottoricoprimento deve contenerli tutti. Quindi un sottoricoprimento finito esiste solo quando $X$ è finito.
2. Per ogni $x \in K$ scegli $r_x > 0$ tale che $B(x, r_x) \cap K = \{x\}$. Queste palle coprono $K$ e un sottoricoprimento finito contiene solo un numero finito di punti di $K$. Poiché coprono $K$, l'insieme $K$ è finito.
3. Se ogni punto di uno spazio metrico compatto infinito fosse isolato, il punto 2 renderebbe lo spazio finito.
:::

::: solution exr:cpt-compact-lean
Il primo enunciato è un lemma di Mathlib. Il secondo prende le due parti di un insieme compatto, e il terzo usa che $\mathbb{R}$ è uno spazio proprio, in cui gli insiemi chiusi e limitati sono compatti:

```lean
example : IsCompact (Set.Icc (0 : ℝ) 1) :=
  isCompact_Icc

example {X : Type*} [MetricSpace X] {K : Set X} (hK : IsCompact K) :
    IsClosed K ∧ Bornology.IsBounded K :=
  ⟨hK.isClosed, hK.isBounded⟩

example {K : Set ℝ} (hc : IsClosed K) (hb : Bornology.IsBounded K) :
    IsCompact K :=
  Metric.isCompact_of_isClosed_isBounded hc hb
```
:::

::: solution exr:cpt-lebesgue-fails
1. Sia $\delta > 0$ e sia $x \in (0, 1]$ con $x < \delta$. La palla $B(x, \delta)$ in $(0, 1]$ contiene $(0, x]$. Per ogni $n$ contiene il punto $\min(x, 1/n)$ esterno a $(1/n, 2)$, quindi non è contenuto in nessun elemento del ricoprimento.
2. Un intervallo limitato contiene un numero finito di punti di $A$, quindi $A$ non ha punti di accumulazione ed è chiuso. Attorno a $n$ e a $n + 1/n$ prendi gli intervalli di raggio $1/(3n)$. Ciascuno contiene un punto di $A$, quindi nello spazio $A$ questi insiemi sono gli insiemi di un punto. Dato $\delta > 0$, scegli $n > 1/\delta$. La palla $B(n, \delta)$ in $A$ contiene $n$ e $n + 1/n$, quindi non è contenuta in nessun elemento del ricoprimento.
3. Sia $\mathcal{U}$ un ricoprimento aperto di $X$ con numero di Lebesgue $\delta$. Esiste una $\delta$-rete finita $\{ s_1, \dots, s_m \}$ di $X$, e ogni palla $B(s_j, \delta)$ è contenuta in un elemento $U_j$. Gli insiemi $U_1, \dots, U_m$ coprono $X$. Questo è il passaggio (2) implica (1) del @thm:cpt-sequential-equivalence.
:::

::: solution exr:cpt-tb-cauchy-subsequence
1. Sia $A$ totalmente limitato e $(x_n)$ una successione in $A$. La dimostrazione che (3) implica (2) nel @thm:cpt-sequential-equivalence usa solo i ricoprimenti finiti con palle di raggio $1/k$ e fornisce una sottosuccessione che è una successione di Cauchy. Viceversa, supponi che $A$ non sia totalmente limitato. Per la @prop:cpt-net-inside, esiste un $\varepsilon > 0$ per cui non c'è una $\varepsilon$-rete finita di punti di $A$. La scelta golosa della @sec:cpt-totally-bounded fornisce una successione con distanze a due a due almeno $\varepsilon$, che non ammette sottosuccessioni di Cauchy.
2. Sia $X$ totalmente limitato e $\widehat{X}$ il suo completamento. Una $\varepsilon$-rete finita di $X$ è una $2\varepsilon$-rete finita di $\widehat{X}$, poiché $X$ è denso in $\widehat{X}$, come nel @chk:cpt-totally-bounded. Quindi $\widehat{X}$ è completo e totalmente limitato, ed è compatto per il @thm:cpt-sequential-equivalence. Viceversa, supponi che $\widehat{X}$ sia compatto e sia $\varepsilon > 0$. Una $(\varepsilon/2)$-rete finita di $\widehat{X}$ fornisce un ricoprimento finito di $X$ con palle di raggio $\varepsilon/2$. Scegli un punto di $X$ in ogni palla che interseca $X$. Questi punti formano una $\varepsilon$-rete finita di $X$.
3. L'insieme $\mathbb{Q} \cap [0, 1]$ è contenuto nell'insieme totalmente limitato $[0, 1]$, quindi è totalmente limitato per l'ultimo passaggio del punto 2. Il suo completamento è la sua chiusura $[0, 1]$ nello spazio completo $\mathbb{R}$.
:::

::: solution exr:cpt-hilbert-diagonal
1. La convergenza per $d_2$ dà la convergenza di ogni termine, poiché $|x^{(k)}_n - x_n| \le d_2(x^{(k)}, x)$. Viceversa, supponi che ogni termine converga e sia $\varepsilon > 0$. Scegli $N$ tale che $\sum_{n > N} 1/n^2 < \varepsilon^2/2$. Per $n > N$ sia $x^{(k)}_n$ sia $x_n$ appartengono a $[0, 1/n]$, quindi la coda di $d_2(x^{(k)}, x)^2$ è minore di $\varepsilon^2/2$. I primi $N$ termini danno meno di $\varepsilon^2/2$ per $k$ abbastanza grande. Dunque $d_2(x^{(k)}, x) < \varepsilon$ per $k$ abbastanza grande.
2. Per il @thm:cpt-countable-product, il prodotto degli intervalli compatti $[0, 1/n]$ è compatto rispetto alla metrica dell'@eq:cpt-product-metric. Quindi ogni successione di $H$ ammette una sottosuccessione che converge termine per termine a un punto di $H$. Per il punto 1 converge per $d_2$. Dunque $H$ è sequenzialmente compatto per $d_2$, e compatto per il @thm:cpt-sequential-equivalence.
3. I versori $e^{(k)}$ appartengono alla palla unitaria chiusa, e ogni termine $e^{(k)}_n$ tende a $0$ al crescere di $k$. Ma $d_2(e^{(k)}, 0) = 1$, quindi non convergono a $0$ per $d_2$, e nessun altro limite è possibile.
:::

::: solution exr:cpt-l2-tails
1. Lo spazio $\ell^2$ è completo, quindi per il @cor:cpt-closed-totally-bounded basta mostrare che $K$ è totalmente limitato. Sia $\varepsilon > 0$ e scegli $N$ per $\varepsilon/2$ nella condizione sulle code. Le troncature $P(x) = (x_1, \dots, x_N, 0, \dots)$ dei punti di $K$ formano un insieme limitato di $\mathbb{R}^N$. Ammette una $(\varepsilon/2)$-rete finita, e questa è una $\varepsilon$-rete di $K$, come nella dimostrazione della @prop:cpt-hilbert-cube.
2. Sia $K$ compatto e $\varepsilon > 0$. È totalmente limitato, quindi ammette una $(\varepsilon/2)$-rete finita $s^{(1)}, \dots, s^{(m)}$. Scegli $N$ tale che $\sum_{n > N} (s^{(j)}_n)^2 < \varepsilon^2/4$ per ogni $j$. Per $x \in K$, prendi $j$ tale che $d_2(x, s^{(j)}) < \varepsilon/2$. Le code soddisfano la disuguaglianza triangolare di $\ell^2$, quindi $(\sum_{n > N} x_n^2)^{1/2} < \varepsilon/2 + \varepsilon/2 = \varepsilon$.
3. L'insieme è chiuso, come nella dimostrazione della @prop:cpt-hilbert-cube. Se $\sum c_n^2$ converge, l'insieme è limitato e le sue code sono al più $\sum_{n > N} c_n^2$, quindi è compatto per il punto 1. Se $\sum c_n^2$ diverge, le troncature $(c_1, \dots, c_N, 0, \dots)$ appartengono all'insieme e hanno lunghezze non limitate. Quindi l'insieme non è limitato e non è compatto.
:::

::: solution exr:cpt-box-dimension
1. Un intervallo di lunghezza $s$ è contenuto in un intervallo di lunghezza $t > s$, quindi $N(t) \le N(s)$. Per $3^{-n-1} \le s \le 3^{-n}$, l'@eq:cpt-cantor-boxes dà
$$ 2^{n-1} \le N(3^{-n}) \le N(s) \le N(3^{-n-1}) \le 2^{n+1} . $$
Inoltre $n \log 3 \le \log(1/s) \le (n + 1) \log 3$. Quindi
$$ \frac{(n - 1) \log 2}{(n + 1) \log 3} \le \frac{\log N(s)}{\log(1/s)} \le \frac{(n + 1) \log 2}{n \log 3} , $$
ed entrambi i membri estremi tendono a $\log 2 / \log 3$ per $n \to \infty$.
2. Ciascun $D_n$ è un'unione finita di intervalli chiusi, quindi $D$ è chiuso ed è contenuto in $[0, 1]$, dunque è compatto. L'applicazione $\sigma \mapsto \sum_k 3 \sigma_k 4^{-k}$ è iniettiva da $\{0, 1\}^{\mathbb{N}}$ in $D$, quindi $D$ è non numerabile. Lo stadio $D_n$ ha $2^n$ intervalli di lunghezza $4^{-n}$, e gli intervalli tra loro hanno lunghezza almeno $2 \cdot 4^{-n}$. Il ragionamento dell'@eq:cpt-cantor-boxes dà $2^{n-1} \le N(4^{-n}) \le 2^n$. Come nel punto 1, il rapporto tende a $\log 2 / \log 4 = \tfrac12$.
:::

::: solution exr:cpt-cantor-sum
1. Scrivi $z = \sum_k d_k 3^{-k}$ con $d_k \in \{0, 1, 2\}$. Scegli $a_k, b_k \in \{0, 2\}$ con $d_k = (a_k + b_k)/2$: le coppie sono $(0, 0)$ per $0$, $(0, 2)$ per $1$ e $(2, 2)$ per $2$. Poni $x = \sum_k a_k 3^{-k}$ e $y = \sum_k b_k 3^{-k}$. Allora $x, y \in C$ per la @prop:cpt-cantor-digits e $(x + y)/2 = z$.
2. Per il punto 1, ogni numero $2z$ con $z \in [0, 1]$ è una somma $x + y$, quindi $[0, 2] \subseteq C + C$. Poiché $C \subseteq [0, 1]$, si ha anche $C + C \subseteq [0, 2]$.
3. Per $x, y \in C$ si ha $x - y = x + (1 - y) - 1$ e $1 - y \in C$ per il @chk:cpt-cantor-set. Quindi $C - C = (C + C) - 1 = [-1, 1]$.
:::

::: solution exr:cpt-borel-countable
1. Ciascun $J_k$ è aperto, quindi $K_n$ è l'intersezione dell'insieme chiuso $[a, b]$ con un complementare chiuso. È non vuoto, poiché $J_1, \dots, J_n$ non coprono $[a, b]$. Gli insiemi si restringono al crescere di $n$, dato che si rimuovono più intervalli.
2. L'insieme $K_n$ è non vuoto e limitato inferiormente da $a$, quindi ammette un estremo inferiore $m_n$. L'estremo inferiore è un limite di punti di $K_n$, e $K_n$ è chiuso, quindi $m_n \in K_n$. Poiché $K_{n+1} \subseteq K_n$, si ha $m_{n+1} \ge m_n$. La successione è limitata superiormente da $b$, quindi converge a un $m$ per la completezza di $\mathbb{R}$. Per $k \ge n$ si ha $m_k \in K_k \subseteq K_n$, e $K_n$ è chiuso, quindi $m \in K_n$.
3. Il punto $m$ appartiene a $[a, b]$, quindi appartiene a qualche $J_k$. Ma $m \in K_k$, che non contiene alcun punto di $J_k$. Questa contraddizione dimostra il teorema.
4. Sia $\mathcal{U}$ un ricoprimento aperto di $[a, b]$. Sia $\mathcal{J}$ la famiglia degli intervalli aperti a estremi razionali contenuti in qualche elemento di $\mathcal{U}$. Ciascun $x \in [a, b]$ appartiene a un elemento $U$ e a una palla $B(x, r) \subseteq U$, e quindi a un intervallo di $\mathcal{J}$. La famiglia $\mathcal{J}$ è numerabile, quindi per il teorema di Borel un numero finito dei suoi intervalli copre $[a, b]$. Ciascuno di essi è contenuto in un elemento di $\mathcal{U}$, e questi elementi in numero finito coprono $[a, b]$.
:::

::: solution exr:cpt-cantor-image
1. L'insieme $L$ è compatto, quindi è totalmente limitato. Per la @prop:cpt-net-inside ammette una $(\varepsilon/2)$-rete finita $s_1, \dots, s_r$ di punti di $L$. Gli insiemi $L_i = \{ y \in L : d(y, s_i) \le \varepsilon/2 \}$ sono chiusi, non vuoti e di diametro al più $\varepsilon$, e coprono $L$. Scegli $m$ con $2^m \ge r$ e ripeti $L_r$ per ottenere $2^m$ insiemi.
2. Procedi per stadi. Supponi che gli insiemi $K_w$ siano costruiti per le parole di lunghezza al più $n_j$. Per ogni parola $w$ di lunghezza $n_j$, il punto 1 con $\varepsilon = 2^{-j}$ suddivide $K_w$ in $2^{m}$ pezzi, con lo stesso $m$ per tutte queste parole. Indica i pezzi di $K_w$ con le parole $wu$ con $u$ di lunghezza $m$. Per una parola $u$ più corta, sia $K_{wu}$ l'unione dei pezzi il cui indice inizia con $wu$. Questi insiemi sono chiusi e non vuoti, e $K_{wu} = K_{wu0} \cup K_{wu1}$. Poni $n_{j+1} = n_j + m$. Gli insiemi per parole di lunghezza almeno $n_{j+1}$ hanno diametro al più $2^{-j}$.
3. Gli insiemi $K_{\sigma_1 \dots \sigma_n}$ sono incapsulati, non vuoti e chiusi, e i loro diametri tendono a $0$. Lo spazio compatto $K$ è completo, quindi per il @thm:cmpl-cantor-intersection hanno esattamente un punto comune $g(\sigma)$. Sia $y \in K$. Poiché $K_w = K_{w0} \cup K_{w1}$, le lettere di $\sigma$ possono essere scelte una alla volta con $y \in K_{\sigma_1 \dots \sigma_n}$ per ogni $n$, e allora $g(\sigma) = y$. Se $\sigma$ e $\tau$ concordano nelle prime $n$ lettere, allora $g(\sigma)$ e $g(\tau)$ appartengono allo stesso insieme $K_w$ con $|w| = n$, e $d(g(\sigma), g(\tau)) \le \sup_{|w| = n} \operatorname{diam} K_w$.
4. L'applicazione $f$ è suriettiva, poiché $g$ è suriettiva e $\varphi$ è una biiezione su $C$. Sia $x_k \to x$ in $C$. Per l'osservazione dopo l'@eq:cpt-cantor-map, per ogni $n$ le cifre di $x_k$ e $x$ concordano nelle prime $n$ posizioni da un certo $k$ in poi. Per il punto 3, $d(f(x_k), f(x)) \le \sup_{|w| = n} \operatorname{diam} K_w$ per questi $k$, e questa limitazione tende a $0$ al crescere di $n$. Quindi $f(x_k) \to f(x)$.
:::

::: solution exr:cpt-box-count
1. Scrivi ogni estremo sinistro come $a / 3^m$ con $a$ intero, e calcola la scatola di lato $3^{-n}$ come quoziente intero di $a$ per $3^{m-n}$. La divisione tra interi evita gli errori di arrotondamento dei numeri in virgola mobile agli estremi delle scatole. Il quoziente ha le prime $n$ cifre ternarie di $a / 3^m$, che sono $0$ o $2$. Quindi i conteggi sono $1, 2, 4, \dots, 1024$ per $n = 0, \dots, 10$.
2. I conteggi per $n = 4, \dots, 20$ sono $10$, $16$, $28$, $42$, $70$, $102$, $154$, $240$, $362$, $570$, $887$, $1334$, $2145$, $3258$, $4952$, $7686$, $11281$. La pendenza dei minimi quadrati è $0.6295$, e $\log 2 / \log 3 \approx 0.6309$.
3. Una scatola di lato $2^{-2k}$ fissa le prime $k$ cifre in base 4. Una scatola di lato $2^{-2k-1}$ fissa anche la prima cifra binaria della successiva, il che distingue $0$ da $3$. Quindi i conteggi sono $2^{\lceil n/2 \rceil}$, cioè $4, 8, 8, 16, 16, \dots, 1024, 1024$. La pendenza per $n = 4, \dots, 20$ è $0.5$, poiché gli eccessi di mezzo per $n$ dispari si dispongono in modo simmetrico rispetto al centro dell'intervallo.
:::
