---
title: Soluzioni
source: content/N6-measure/03-lebesgue-measure/solutions.md
source_hash: "6ab5b70b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:omeas-outer
1. L'insieme contiene $[2, 5]$, quindi la sua misura esterna è almeno $3$ per il @thm:omeas-interval. I punti $1/n$ formano un insieme numerabile, di misura esterna $0$ per la @prop:omeas-countable-null, quindi la subadditività dà al più $0 + 3$.
2. La catena inizia con un intervallo che contiene $a$, poi prende un intervallo che contiene l'estremo destro dell'ultimo, e così via. Con $N$ intervalli la catena usa un nuovo intervallo a ogni passo, quindi raggiunge $b$ dopo al più $N$ passi. Con infiniti intervalli gli estremi destri possono crescere verso un punto $c < b$, e la catena non raggiunge mai $b$.
3. No. È monotona e $\mu^*(\emptyset) = 0$, ma $\mathbb{N}$ è l'unione degli insiemi $\{n\}$, quindi la subadditività numerabile darebbe $1 \le 0$.
:::

::: answer chk:omeas-caratheodory
1. Ogni insieme. Se $E = \emptyset$ la condizione è $0 = 0$. Se $E \ne \emptyset$, allora $\mu^*(E) = \infty$ e la disuguaglianza (@eq:omeas-caratheodory-half) è verificata.
2. Sia $E$ un insieme di prova. Poiché $E \cap B \subseteq (E \cap A) \cup (A \triangle B)$ e $E \setminus B \subseteq (E \setminus A) \cup (A \triangle B)$, la subadditività dà $\mu^*(E \cap B) + \mu^*(E \setminus B) \le \mu^*(E \cap A) + \mu^*(E \setminus A) = \mu^*(E)$.
3. Nell'identità $(E \cap B_n) \setminus A_n = E \cap B_{n-1}$. Serve che $A_n \cap B_{n-1} = \emptyset$. L'altra identità $(E \cap B_n) \cap A_n = E \cap A_n$ vale per qualsiasi insieme.
:::

::: answer chk:omeas-lebesgue
1. Gli intervalli si incontrano al più negli estremi, e un insieme finito ha misura $0$. Quindi la misura è $\sum_n 1/n^2 = \pi^2/6$, come per gli intervalli disgiunti $(n, n + \frac1{n^2}]$.
2. No, non è numerabile: le successioni di cifre $0$ e $9$ danno numeri distinti, e ci sono tante successioni di questo tipo quante sono le successioni binarie. Alla tappa $k$ l'insieme è contenuto in $2^k$ intervalli di lunghezza $10^{-k}$, di lunghezza totale $0.2^k$. Quindi la sua misura è $0$.
3. I pezzi $I_k \cap (-\infty, a]$ sono intervalli semiaperti $(c, a]$. Per maggiorare la misura esterna della loro unione con la somma delle loro lunghezze, abbiamo bisogno che $m^*(I) = \ell(I)$ per intervalli di questo tipo.
:::

::: answer chk:omeas-regularity
1. $U = (-0.004, 1.004)$ e $K = [0.004, 0.996]$. Entrambe le differenze hanno misura $0.008$.
2. Elenca i razionali di $[0, 1]$ come $q_1, q_2, \dots$ e sia $U$ l'unione degli intervalli $(q_j - 0.001 \cdot 2^{-j}, q_j + 0.001 \cdot 2^{-j})$. Allora $m(U) \le 0.002$, e $F = [0, 1] \setminus U$ è chiuso, non contiene razionali e ha $m(F) \ge 0.998$.
3. Nel passo $m(U \setminus E) = m(U) - m(E)$. Se $m(E) = \infty$ il secondo membro è $\infty - \infty$, quindi la dimostrazione spezza $E$ in pezzi di misura finita.
:::

::: answer chk:omeas-extension
1. No. Il complementare di $(0, 1)$ è $(-\infty, 0] \cup [1, \infty)$, che non è un'unione finita di intervalli aperti, poiché non è aperto.
2. Gli $A_k$ possono sovrapporsi e possono eccedere $A$. Di una premisura sappiamo solo che è additiva sulle unioni disgiunte che appartengono a $\mathcal{A}$. Gli insiemi $B_k$ sono disgiunti, appartengono a $\mathcal{A}$ e hanno unione $A$, quindi la definizione si applica a essi.
3. Una misura $\nu$ sui sottoinsiemi di $X$ estende $\mu_0$ esattamente quando $\nu(\{1\}) = 1$, $\nu(\{2\}) = t$ e $\nu(\{3\}) = 2 - t$ per qualche $t \in [0, 2]$. La misura esterna indotta ha $\mu^*(\{2\}) = \mu^*(\{3\}) = 2$, quindi $\{2\}$ non supera il criterio con $E = \{2, 3\}$. Quindi $\mathcal{M}_{\mu^*} = \mathcal{A} = \sigma(\mathcal{A})$ e $\mu = \mu_0$. L'unicità vale su $\sigma(\mathcal{A})$, non su tutti i sottoinsiemi.
:::

::: answer chk:omeas-stieltjes
1. $\mu_F(\{1\}) = 0.3$, il salto. $\mu_F([1, 2)) = F(2-) - F(1-) = 0.25 + 0.3 = 0.55$. $\mu_F((2, \infty)) = 1 - F(2) = 1 - 0.875 = 0.125$.
2. Gli intervalli $(a, b + \frac1n]$ decrescono a $(a, b]$. La continuità dall'alto dà $F(b + \frac1n) \to F(b)$, che è la continuità a destra in $b$.
3. $F(x) = 0$ per $x < 0$, $F(x) = 1 + x$ per $0 \le x < 1$, e $F(x) = 3$ per $x \ge 1$. Ha un salto di $1$ in $0$ e in $1$, e pendenza $1$ in mezzo.
:::

::: answer chk:omeas-rn
1. I tre lati hanno contenuto nullo: $n$ quadrati di lato $\frac1n$ ricoprono il lato diagonale, con area totale $\frac1n$. Quindi il triangolo è misurabile secondo Jordan, e la @prop:omeas-jordan dà $m_2 = \frac12$, la sua area. La stesso ricoprimento mostra che il lato diagonale ha misura $0$.
2. Ogni quadrato di lato $\frac12$ in $[-1, 1]^2$ ha un vertice a distanza al più $\sqrt{0.5^2 + 0.5^2} \approx 0.71 < 1$ dal centro.
3. La traslazione non cambia la misura e l'@eq:omeas-dilation dà il fattore $|-2|^3 = 8$. Quindi la misura è $40$.
:::

::: answer chk:omeas-link-p1
1. Entrambi sono $0$: il primo insieme è numerabile, e l'insieme di Cantor ha misura $0$ per la @prop:omeas-cantor.
2. $G(u) = -\ln(1 - u)$. Per $u = \frac12$, $G(\frac12) = \ln 2$, e $\ln 2 \le x$ vale esattamente quando $1 - e^{-x} \ge \frac12$.
3. Per l'@eq:omeas-switch, $G(u) > 1$ significa $u > F(1) = \frac34$, e $G(u) < 2$ significa $u \le F(x)$ per qualche $x < 2$, cioè $u \le \frac34$. Quindi l'insieme è vuoto e la sua misura è $0 = \mu_F((1, 2))$: $F$ è costante su $[1, 2)$.
:::

::: solution exr:omeas-rationals-cover
1. Ricopri $q_j$ con un intervallo di lunghezza $0.01 \cdot 2^{-j}$ centrato in $q_j$. I primi dieci hanno lunghezza totale $0.01 (1 - 2^{-10})$, e tutti insieme hanno lunghezza totale $0.01$.
2. $[0, 1]$ è l'unione dei suoi razionali e dei suoi irrazionali $I$. Quindi $1 \le 0 + m^*(I)$, e $m^*(I) \le m^*([0, 1]) = 1$.
:::

::: solution exr:omeas-floor
$\mu_F((0, \frac52]) = F(\frac52) - F(0) = 2$. Gli intervalli $(n - \frac1k, n]$ decrescono a $\{n\}$, quindi $\mu_F(\{n\}) = n - (n - 1) = 1$. Gli intervalli $(n, n + 1 - \frac1k]$ crescono a $(n, n + 1)$ e hanno misura $0$, quindi $\mu_F((n, n+1)) = 0$. Dunque $\mu_F([0, 1)) = 1$ e $\mu_F(\{3\}) = 1$. Il complementare di $\mathbb{Z}$ è un'unione numerabile di insiemi di misura $0$, quindi $\mu_F(B) = \mu_F(B \cap \mathbb{Z}) = \sum_{n \in B \cap \mathbb{Z}} 1$.
:::

::: solution exr:omeas-simple-outer
Tutte e tre sono monotone con $\mu^*(\emptyset) = 0$. Per la subadditività nel punto 1: se un'unione è non vuota, uno degli insiemi è non vuoto, quindi la somma è almeno $1$. Nel punto 2: se un'unione è $X$, allora uno degli insiemi è $X$, oppure almeno due degli insiemi sono non vuoti, quindi la somma è almeno $2$. Nel punto 3, $\mu^*$ è la misura di Dirac in $1$ su tutti i sottoinsiemi.

1. Solo $\emptyset$ e $X$. Per ogni altro $A$ prova con $E = X$: $1 + 1 > 1$.
2. Solo $\emptyset$ e $X$. Se $A$ ha un punto, diciamo $A = \{1\}$, prova con $E = \{1, 2\}$: $\mu^*(\{1\}) + \mu^*(\{2\}) = 2 > 1$. Un insieme di due punti ha un complementare di un punto, e la condizione è simmetrica rispetto ad $A$ e al suo complementare.
3. Tutti e otto i sottoinsiemi. Di $E \cap A$ e $E \setminus A$, al più uno contiene $1$, e uno lo contiene esattamente quando $1 \in E$.
:::

::: solution exr:omeas-stieltjes-points
1. Gli insiemi $(a - \frac1n, a]$ hanno misura finita e decrescono a $\{a\}$, quindi $\mu_F(\{a\}) = \lim_n (F(a) - F(a - \frac1n)) = F(a) - F(a-)$. Gli insiemi $(a, b - \frac1n]$ crescono a $(a, b)$, quindi $\mu_F((a, b)) = F(b-) - F(a)$. Infine $[a, b] = \{a\} \cup (a, b]$.
2. $F$ è continua a destra, quindi è continua in $a$ esattamente quando $F(a-) = F(a)$, cioè quando $\mu_F(\{a\}) = 0$.
3. Per gli atomi $a < a'$ si ha $F(a) \le F(a'-)$, quindi gli intervalli $(F(a-), F(a))$ sono a due a due disgiunti. Ognuno contiene un razionale, quindi gli atomi sono al più numerabili.
:::

::: solution exr:omeas-left-continuous
1. $(0, 1] = \bigcup_{n \ge 1} (\frac1{n+1}, \frac1n]$. Ogni pezzo ha $\mu_0 = 1 - 1 = 0$, ma $\mu_0((0, 1]) = F(1) - F(0) = 1$.
2. $\tilde F(x) = 1$ per $x \ge 0$ e $0$ per $x < 0$, quindi $\mu_{\tilde F} = \delta_0$, e $\mu_{\tilde F}((0, 1]) = 0$. La massa che $\mu_0$ assegnava a $(0, 1]$ sta in $0$, che $(0, 1]$ non contiene.
:::

::: solution exr:omeas-finite-union
Per il @thm:omeas-regularity esiste un aperto $U \supseteq E$ con $m(U \setminus E) < \varepsilon / 2$. Scrivi $U$ come unione disgiunta di intervalli aperti $I_1, I_2, \dots$. Allora $\sum_j m(I_j) = m(U) < \infty$, quindi esiste $N$ tale che $\sum_{j > N} m(I_j) < \varepsilon / 2$. Sia $J = I_1 \cup \dots \cup I_N$. Allora $E \triangle J \subseteq (U \setminus E) \cup (U \setminus J)$, che ha misura minore di $\varepsilon$.
:::

::: solution exr:omeas-quantile-examples
1. $G(u) = k$ per $\frac{k-1}{6} < u \le \frac k6$, cioè $G(u) = \lceil 6u \rceil$. Per $B = \{k\}$, $m(G^{-1}(B)) = \frac16 = \mu_F(\{k\})$.
2. $c = \frac12$ su $[\frac13, \frac23]$ e $c < \frac12$ a sinistra, quindi $G(\frac12) = \frac13$. Allo stesso modo $G(\frac14) = \frac19$. Poiché $c$ è continua, $c(G(u)) = u$ e $c(x) < u$ per $x < G(u)$. Se $G(u)$ appartenesse a un intervallo aperto rimosso, $c$ sarebbe costante intorno a $G(u)$, quindi $c(x) = u$ per qualche $x < G(u)$. Dunque $G(u) \in C$. Con $B = C$, l'@eq:omeas-quantile dà $\mu_c(C) = m((0, 1)) = 1$, come nella @prop:omeas-cantor-measure.
:::

::: solution exr:omeas-dyadic-counts
1. I quadrati di livello $k$ si toccano solo lungo i lati, che hanno area $0$, quindi $A_k(K)$ è la misura della loro unione. Questa unione contiene $K$ ed è contenuta in $K_\delta = \{ x : d(x, K) \le \delta \}$ con $\delta = \sqrt2 \cdot 2^{-k}$. Gli insiemi $K_\delta$ sono compatti e decrescono a $K$, poiché $K$ è chiuso. Per la continuità dall'alto, $m(K) \le A_k(K) \le m(K_\delta) \to m(K)$. Non serve un conteggio interno.
2. Il programma dà la differenza $3.149094 - 3.133484 \approx 0.0156$ per $k = 9$ e $3.145397 - 3.137589 \approx 0.0078$ per $k = 10$. Quindi $k = 10$.
3. Le aree esterne per $k = 4, 6, 8, 10$ sono $0.8750$, $0.7188$, $0.6172$, $0.5605$, con errori $0.375$, $0.219$, $0.117$, $0.061$. L'errore si dimezza circa quando $k$ aumenta di $2$, quindi decresce come $2^{-k/2}$. Per il disco la differenza si dimezza quando $k$ aumenta di $1$. Le lacune di $S$ alla tappa $j$ hanno lunghezza $4^{-j}$, quindi un quadrato di lato $2^{-k}$ vi entra solo per $j \le k/2$.
:::

::: solution exr:omeas-lean
La prima e la terza parte usano la formula per la lunghezza di un intervallo, e la seconda usa che la misura di Lebesgue non ha atomi. Per l'unione, i due intervalli sono disgiunti e il secondo è misurabile.

```lean
import Mathlib

open MeasureTheory Set

theorem vol_Icc_one_three : volume (Icc (1 : ℝ) 3) = 2 := by
  rw [Real.volume_Icc]; norm_num

theorem vol_singleton (a : ℝ) : volume ({a} : Set ℝ) = 0 :=
  measure_singleton a

theorem vol_union : volume (Ioc (0 : ℝ) 1 ∪ Ioc 2 4) = 3 := by
  have hd : Disjoint (Ioc (0 : ℝ) 1) (Ioc 2 4) := by
    rw [Set.disjoint_left]
    intro x hx hx'
    linarith [hx.2, hx'.1]
  rw [measure_union hd measurableSet_Ioc, Real.volume_Ioc, Real.volume_Ioc,
    ← ENNReal.ofReal_add (by norm_num) (by norm_num)]
  norm_num
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::

::: solution exr:omeas-lebesgue-original
Se $A$ è misurabile, applica il criterio con $E = [a, b]$. Viceversa, supponi l'@eq:omeas-lebesgue-original. Per il @lem:omeas-outer-regular esistono insiemi aperti $U_k \supseteq A$ con $m(U_k) < m^*(A) + \frac1k$. Allora $G = [a, b] \cap \bigcap_k U_k$ è un insieme di Borel con $A \subseteq G \subseteq [a, b]$ e $m(G) = m^*(A)$. Allo stesso modo prendi $H$ per $[a, b] \setminus A$. Allora $G \cup H = [a, b]$, quindi
$$ m(G \cap H) = m(G) + m(H) - (b - a) = 0. $$
Un punto di $G$ che non appartiene ad $A$ appartiene a $[a, b] \setminus A \subseteq H$, quindi $G \setminus A \subseteq G \cap H$ ha misura esterna $0$. È misurabile per la @prop:omeas-null-measurable, e così anche $A = G \setminus (G \setminus A)$.
:::

::: solution exr:omeas-completion
1. Per l'@eq:omeas-induced-outer, per ogni $k$ esistono $A_{k, j} \in \mathcal{A}$ che ricoprono $E$ con $\sum_j \mu_0(A_{k,j}) < \mu(E) + \frac1k$. Sia $B_k = \bigcup_j A_{k, j}$ e $B = \bigcap_k B_k$. Allora $B \in \sigma(\mathcal{A})$, $E \subseteq B$, e $\mu(B) \le \mu(B_k) < \mu(E) + \frac1k$ per la subadditività e la parte 1 del @thm:omeas-extension. Quindi $\mu(B) = \mu(E)$, e $\mu(B \setminus E) = \mu(B) - \mu(E) = 0$, poiché $\mu(E)$ è finita.
2. Sia $X = \bigcup_n X_n$ con $X_n \in \mathcal{A}$ e $\mu_0(X_n) < \infty$. La parte 1 dà $B_n \supseteq E \cap X_n$ in $\sigma(\mathcal{A})$ con $\mu(B_n \setminus (E \cap X_n)) = 0$. Sia $B = \bigcup_n B_n$ e $N = B \setminus E$. Allora $N \subseteq \bigcup_n (B_n \setminus (E \cap X_n))$, quindi $\mu(N) = 0$, e la parte 1 applicata a $N$ dà $Z \supseteq N$ in $\sigma(\mathcal{A})$ con $\mu(Z) = 0$. Infine $E = B \setminus N$.
3. Ogni insieme misurabile secondo Lebesgue è un insieme di Borel meno un sottoinsieme di un insieme di Borel di misura nulla. È di nuovo il @cor:omeas-borel-modulo-null, ora per ogni premisura σ-finita. A parole: $\mathcal{M}_{\mu^*}$ è il completamento di $\sigma(\mathcal{A})$.
:::

::: solution exr:omeas-non-borel
1. $c$ è continua e crescente e $x$ è strettamente crescente, quindi $\varphi$ è continua e strettamente crescente, con $\varphi(0) = 0$ e $\varphi(1) = 2$. È suriettiva su $[0, 2]$ per il teorema dei valori intermedi. Il complementare $[0, 1] \setminus C$ è un'unione disgiunta di intervalli aperti di lunghezza totale $1$, e $c$ è costante su ciascuno di essi, quindi $\varphi$ manda ciascuno in un intervallo della stessa lunghezza. Queste immagini sono disgiunte, quindi $m(\varphi([0, 1] \setminus C)) = 1$ e $m(\varphi(C)) = 2 - 1 = 1$.
2. Gli insiemi $V + q$, $q \in \mathbb{Q}$, ricoprono $\mathbb{R}$, quindi $m^*(P \cap (V + q)) > 0$ per qualche $q$. Sia $M \subseteq V + q$ misurabile. Gli insiemi $M - q + r$ per $r$ razionale in $[-1, 1]$ sono a due a due disgiunti, misurabili, hanno misura $m(M)$ e sono contenuti in $[-1, 2)$. Infinite misure uguali con somma al più $3$ sono tutte $0$. Quindi $m(M) = 0$, e $P \cap (V + q)$, di misura esterna positiva, non è misurabile.
3. $A \subseteq C$ ha misura esterna $0$, quindi $A \in \mathcal{L}$. L'inversa $\psi = \varphi^{-1}$ è continua. Gli insiemi $B$ tali che $\psi^{-1}(B)$ è di Borel formano una σ-algebra che contiene gli insiemi aperti, quindi contiene gli insiemi di Borel. Se $A$ fosse di Borel, allora $W = \varphi(A) = \psi^{-1}(A)$ sarebbe di Borel e quindi misurabile, e non lo è.
:::

::: solution exr:omeas-steinhaus
Per la regolarità interna esiste un compatto $K \subseteq E$ con $0 < m(K) < \infty$, e per il @lem:omeas-outer-regular esiste un aperto $U \supseteq K$ con $m(U) < 2 m(K)$. Allora $U \ne \mathbb{R}$, e la distanza $\delta$ dal compatto $K$ all'insieme chiuso $\mathbb{R} \setminus U$ è positiva. Sia $|t| < \delta$. Allora $K + t \subseteq U$. Se $K$ e $K + t$ fossero disgiunti, allora $m(U) \ge m(K) + m(K + t) = 2 m(K)$. Quindi qualche $x \in K$ soddisfa $x = y + t$ con $y \in K$, e $t = x - y \in E - E$.
:::

::: solution exr:omeas-metric-outer
Sia $F$ chiuso e $E$ un insieme di prova con $\mu^*(E) < \infty$. Sia $E_k = \{ x \in E : d(x, F) \ge \frac1k \}$. La sua distanza da $E \cap F$ è almeno $\frac1k$, quindi
$$ \mu^*(E \cap F) + \mu^*(E_k) = \mu^*((E \cap F) \cup E_k) \le \mu^*(E). $$
Poiché $F$ è chiuso, $d(x, F) > 0$ fuori da $F$, quindi $E \setminus F = E_k \cup \bigcup_{j \ge k} R_j$. Se $j \ge i + 2$, $x \in R_i$ e $y \in R_j$, allora $d(x, y) \ge d(x, F) - d(y, F) \ge \frac1{i+1} - \frac1{i+2} > 0$. Quindi per induzione $\sum_{i \le N} \mu^*(R_{2i}) = \mu^*(\bigcup_{i \le N} R_{2i}) \le \mu^*(E)$, e lo stesso per gli indici dispari. Dunque $\sum_j \mu^*(R_j) \le 2 \mu^*(E) < \infty$ e
$$ \mu^*(E \cap F) + \mu^*(E \setminus F) \le \mu^*(E) + \sum_{j \ge k} \mu^*(R_j). $$
La coda tende a $0$. Quindi $F$ è misurabile. Per il @thm:omeas-caratheodory gli insiemi misurabili formano una σ-algebra, e contiene gli insiemi aperti, quindi contiene gli insiemi di Borel.
:::

::: solution exr:omeas-caratheodory-linear
1. Ciascun $\Lambda_\delta$ è una misura esterna, per la dimostrazione della @prop:omeas-outer-properties con $\operatorname{diam}$ al posto della lunghezza. Al diminuire di $\delta$ ci sono meno ricoprimenti, quindi $\Lambda_\delta$ cresce e $\Lambda = \sup_\delta \Lambda_\delta$. Allora $\Lambda_\delta(\bigcup_j E_j) \le \sum_j \Lambda_\delta(E_j) \le \sum_j \Lambda(E_j)$, quindi $\Lambda$ è numerabilmente subadditiva. Se $d(A, B) > \delta$, un insieme di diametro minore di $\delta$ incontra al più uno tra $A$ e $B$, quindi un ricoprimento di $A \cup B$ si spezza in un ricoprimento di $A$ e in uno di $B$, e $\Lambda_\delta(A \cup B) \ge \Lambda_\delta(A) + \Lambda_\delta(B)$. Fai tendere $\delta$ a $0$.
2. Per $\frac1n < \delta$, il segmento è ricoperto da $n$ segmenti di lunghezza $\frac1n$, quindi $\Lambda_\delta \le 1$. Viceversa, sia $p(x, y) = x$. Un insieme $U$ ha $p(U)$ contenuto in un intervallo chiuso di lunghezza al più $\operatorname{diam} U$. Quindi un ricoprimento del segmento dà un ricoprimento di $[0, 1]$ con intervalli di lunghezza totale al più $\sum_j \operatorname{diam} U_j$, e questa somma è almeno $1$ per il @thm:omeas-interval.
3. Il quadrato contiene i segmenti $[0, 1] \times \{ \frac in \}$ per $i = 0, \dots, n$, a distanza $\frac1n$ l'uno dall'altro. Per la parte 1 e la parte 2 il suo $\Lambda$ è almeno $n + 1$, per ogni $n$.
:::
