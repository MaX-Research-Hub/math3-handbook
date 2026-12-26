---
title: Regolarità
source: content/N6-measure/03-lebesgue-measure/04-omeas-regularity.md
source_hash: "2549509b"
translator: agent
reviewed_by: ""
---

Un insieme misurabile secondo Lebesgue può essere molto irregolare, ma a meno di un piccolo errore è docile. Nella @fig:omeas-regularity l'insieme $E$ è compreso tra un compatto $K$ e un aperto $U$, e l'anello $U \setminus K$ ha misura piccola. Questa sezione dimostra che ogni insieme misurabile può essere stretto in questo modo.

::: figure fig:omeas-regularity {fig=n6-omeas-regularity width=0.5}
Un insieme $E$ (chiaro, bordo pieno) tra un compatto $K$ (scuro) e un aperto $U$ (bordo tratteggiato). Qui $E$ è la regione interna a $r = 1 + 0.25\cos 3t + 0.1\sin 5t$, e $K$ e $U$ sono le regioni interne a $r - 0.12$ e $r + 0.12$. La regione $U \setminus K$ ha area $0.24 \cdot 2\pi \approx 1.51$, e avvicinando le due curve a $E$ la si può rendere piccola quanto si vuole.
:::

La figura è nel piano, dove la @sec:omeas-rn definisce la misura di Lebesgue. Le dimostrazioni seguenti sono sulla retta, ma valgono in $\mathbb{R}^n$ con i rettangoli al posto degli intervalli.

::: definition def:omeas-regular (Misura regolare)
Sia $\mu$ una misura su una σ-algebra di sottoinsiemi di $\mathbb{R}^n$ che contiene gli insiemi di Borel, e sia $E$ un elemento di tale σ-algebra. La misura $\mu$ è **esternamente regolare** su $E$ se
$$ \mu(E) = \inf \{ \mu(U) : U \supseteq E, \ U \text{ aperto} \}, $$
e **internamente regolare** su $E$ se
$$ \mu(E) = \sup \{ \mu(K) : K \subseteq E, \ K \text{ compatto} \}. $$
La misura è esternamente o internamente regolare se lo è su ogni insieme della sua σ-algebra.
:::

## Regolarità esterna

La regolarità esterna è quasi la definizione di $m^*$, poiché un ricoprimento di $E$ con intervalli aperti ha un'unione aperta $U \supseteq E$.

::: example ex:omeas-regular-rationals
Sia $E = \mathbb{Q} \cap [0, 1]$. L'aperto $U \supseteq E$ dell'@ex:omeas-first-measures ha $m(U) \le \varepsilon$, quindi $m$ è esternamente regolare su $E$. I compatti contenuti in $E$ hanno misura $0$, quindi $m$ è anche internamente regolare su $E$.
:::

::: lemma lem:omeas-outer-regular
Per ogni insieme $E \subseteq \mathbb{R}$, misurabile o meno,
$$ m^*(E) = \inf \{ m(U) : U \supseteq E, \ U \text{ aperto} \}. $$ {#eq:omeas-outer-regular}
:::

::: proof
Se $U \supseteq E$ è aperto, $m^*(E) \le m(U)$ per monotonia. Per la disuguaglianza opposta possiamo supporre $m^*(E) < \infty$. Dato $\varepsilon > 0$, prendi un ricoprimento di $E$ con intervalli aperti $I_k$ con $\sum_k \ell(I_k) \le m^*(E) + \varepsilon$. Allora $U = \bigcup_k I_k$ è aperto, contiene $E$, e $m(U) \le \sum_k m(I_k) \le m^*(E) + \varepsilon$.
:::

## Il teorema principale

Per gli insiemi misurabili vale di più: l'aperto è vicino a $E$ in misura, non solo nel valore della misura.

::: theorem thm:omeas-regularity (Regolarità della misura di Lebesgue)
Per un insieme $E \subseteq \mathbb{R}$, gli enunciati seguenti sono equivalenti.

1. $E$ è misurabile secondo Lebesgue.
2. Per ogni $\varepsilon > 0$ esiste un aperto $U \supseteq E$ con $m^*(U \setminus E) < \varepsilon$.
3. Esiste un insieme $G_\delta$ $G \supseteq E$ con $m^*(G \setminus E) = 0$.
4. Per ogni $\varepsilon > 0$ esiste un chiuso $F \subseteq E$ con $m^*(E \setminus F) < \varepsilon$.
5. Esiste un insieme $F_\sigma$ $H \subseteq E$ con $m^*(E \setminus H) = 0$.

Se $E$ è misurabile, allora $m(E) = \sup \{ m(K) : K \subseteq E \text{ compatto} \}$. Quindi la misura di Lebesgue è esternamente e internamente regolare.
:::

::: proof
*1 implica 2.* Supponi prima $m(E) < \infty$. Per il @lem:omeas-outer-regular esiste un aperto $U \supseteq E$ con $m(U) < m(E) + \varepsilon$. Entrambi gli insiemi sono misurabili e $m(E)$ è finita, quindi $m(U \setminus E) = m(U) - m(E) < \varepsilon$. Se $m(E) = \infty$, taglia $E$ nei pezzi $E_k$ contenuti negli intervalli $[j, j + 1)$, $j \in \mathbb{Z}$, numerati $k = 1, 2, \dots$. Scegli gli aperti $U_k \supseteq E_k$ con $m(U_k \setminus E_k) < \varepsilon 2^{-k}$. Allora $U = \bigcup_k U_k$ è aperto e $m(U \setminus E) < \sum_k \varepsilon 2^{-k} = \varepsilon$.

*2 implica 3.* Scegli gli aperti $U_k \supseteq E$ con $m^*(U_k \setminus E) < \frac1k$ e poni $G = \bigcap_k U_k$, un $G_\delta$. Allora $G \setminus E \subseteq U_k \setminus E$ per ogni $k$, quindi $m^*(G \setminus E) < \frac1k$ per ogni $k$, e dunque vale $0$.

*3 implica 1.* $E = G \setminus (G \setminus E)$. L'insieme $G$ è di Borel, quindi misurabile, e $G \setminus E$ ha misura esterna $0$, quindi è misurabile per la @prop:omeas-null-measurable. Dunque $E$ è misurabile.

*1 implica 4 e 5.* Se $E$ è misurabile, lo è anche il suo complementare. Applica 2 a $\mathbb{R} \setminus E$: esiste un aperto $U \supseteq \mathbb{R} \setminus E$ con $m(U \setminus (\mathbb{R} \setminus E)) < \varepsilon$. Allora $F = \mathbb{R} \setminus U$ è chiuso, è contenuto in $E$, e $E \setminus F = U \cap E = U \setminus (\mathbb{R} \setminus E)$. Questo è 4. Allo stesso modo, 3 applicato al complementare dà 5.

*5 implica 1.* $E = H \cup (E \setminus H)$, un insieme di Borel unito a un insieme di misura esterna $0$. E 4 implica 5 come 2 implica 3.

*Regolarità interna.* Sia $E$ misurabile e $t < m(E)$. Gli insiemi $E \cap [-n, n]$ crescono verso $E$, quindi per la continuità delle misure dal basso $m(E \cap [-n, n]) > t$ per qualche $n$. L'insieme $E' = E \cap [-n, n]$ è misurabile con misura finita, e per 4 esiste un chiuso $F \subseteq E'$ con $m(E' \setminus F) < m(E') - t$, quindi $m(F) > t$. L'insieme $F$ è chiuso e limitato, quindi è compatto.
:::

Gli enunciati 3 e 5 dicono che un insieme misurabile secondo Lebesgue differisce da un insieme di Borel per un insieme di misura $0$. Lo avevamo promesso nell'@rem:omeas-l-not-all.

::: corollary cor:omeas-borel-modulo-null
Un insieme $E \subseteq \mathbb{R}$ è misurabile secondo Lebesgue esattamente quando $E = B \cup N$ con $B$ di Borel e $N$ contenuto in un insieme di Borel di misura $0$.
:::

::: proof
Se $E$ è misurabile, prendi $B = H$ dall'enunciato 5 e $N = E \setminus H$. Per l'enunciato 3 applicato a $N$, che ha misura esterna $0$, esiste un $G_\delta$ $G \supseteq N$ con $m(G) = 0$. Il viceversa vale perché $\mathcal{L}$ contiene gli insiemi di Borel e i sottoinsiemi degli insiemi di misura nulla.
:::

## Quasi un'unione finita di intervalli

Un aperto di misura finita è un'unione numerabile e disgiunta di intervalli aperti, e la coda della serie delle loro lunghezze è piccola. Quindi un insieme di misura finita è quasi un'unione finita di intervalli: il primo dei tre principi di J. E. Littlewood.

::: example ex:omeas-fat-cantor-intervals
Il insieme di Cantor «grasso» $S$ ha misura $\frac12$. La tappa $S_k$ è un'unione di $2^k$ intervalli chiusi di lunghezza totale $\frac12 + 2^{-k-1}$, e $S \subseteq S_k$. Quindi $m(S_k \triangle S) = m(S_k \setminus S) = 2^{-k-1}$, e $S$ differisce di $2^{-k-1}$ da un'unione di $2^k$ intervalli. Per ottenere un errore inferiore a $0.001$ serve $k = 9$, cioè $512$ intervalli.
:::

L'enunciato generale è l'@exr:omeas-finite-union. Nel Capitolo 8 la stessa idea mostra che le funzioni a gradini sono dense tra le funzioni integrabili.

La regolarità interna richiede insiemi compatti, non aperti: l'insieme di Cantor grasso $S$ ha $m(S) = \frac12$, ma non contiene alcun intervallo, quindi l'unico aperto contenuto in esso è vuoto.

::: check chk:omeas-regularity
1. Trova un aperto $U \supseteq [0, 1]$ con $m(U \setminus [0, 1]) < 0.01$ e un compatto $K \subseteq (0, 1)$ con $m((0, 1) \setminus K) < 0.01$.
2. Sia $E$ l'insieme degli irrazionali in $[0, 1]$. Trova un chiuso $F \subseteq E$ con $m(F) > 0.99$.
3. In quale punto della dimostrazione di *1 implica 2* si usa che $m(E)$ è finita?
:::
