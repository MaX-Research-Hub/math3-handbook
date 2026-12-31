---
title: Il lemma di Švarc-Milnor
source: content/G17-geometric-group-theory/02-quasi-isometries/03-qiso-svarc-milnor.md
source_hash: "a633faba"
translator: agent
reviewed_by: ""
---

Il gruppo $\mathbb{Z}^2$ muove il piano per traslazioni. Nell'@ex:qiso-plane lo abbiamo confrontato con il piano per mezzo delle immagini di $(0, 0)$. Lo stesso confronto funziona per ogni gruppo che agisce bene su uno spazio. Diciamo prima di tutto che cosa significa «bene».

::: definition def:qiso-proper-space (Spazio metrico proprio)
Uno **spazio metrico proprio** è uno spazio metrico in cui ogni palla chiusa $B(x, r)$ è compatta.
:::

Gli spazi $\mathbb{R}^n$ sono propri, e lo è un grafo con valenze finite e lati di lunghezza $1$. L'intervallo aperto $(0, 1)$ non è proprio, poiché è una palla chiusa di se stesso. Uno spazio proprio è completo, poiché una successione di Cauchy sta in una palla.

::: definition def:qiso-geometric-action (Azione geometrica)
Un'azione di un gruppo $G$ su uno spazio metrico $X$ è un'**azione geometrica** se

1. ogni $g \in G$ agisce come isometria;
2. per ogni palla $B$ c'è solo un numero finito di $g \in G$ tali che $gB \cap B \neq \emptyset$;
3. esiste un insieme compatto $K$ con $X = \bigcup_{g \in G} gK$.
:::

La proprietà 2 dice che l'azione è propria, e la proprietà 3 che è cocompatta. Lo stabilizzatore di un punto è finito, ma può non essere banale. Un gruppo finitamente generato agisce geometricamente sul suo grafo di Cayley. Un gruppo finito agisce geometricamente su un punto.

::: theorem thm:qiso-svarc-milnor (Lemma di Švarc-Milnor)
Sia $X$ uno spazio metrico geodetico proprio e il gruppo $G$ agisca geometricamente su $X$. Allora $G$ è finitamente generato. Per ogni $x_0 \in X$ e per ogni metrica delle parole di $G$, l'applicazione $G \to X$, $g \mapsto g x_0$, è una quasi-isometria.
:::

Questo teorema è chiamato **lemma di Švarc-Milnor**. La dimostrazione taglia una geodetica in passi di lunghezza $1$ e mette un punto dell'orbita accanto a ogni taglio (@fig:qiso-lemma).

::: figure fig:qiso-lemma {fig=g17-qiso-lemma width=0.95}
La dimostrazione per $G = \mathbb{Z}^2$ sul piano, con $x_0 = (0, 0)$ e $g = (6, 3)$. I punti $p_i$ sul segmento hanno distanza $1$ l'uno dall'altro, tranne che per l'ultimo passo. Accanto a ogni $p_i$ c'è un punto $g_i x_0$ con distanza al più $D = \frac{\sqrt2}{2}$. Le frecce lunghe sono i passi $s_i$.
:::

::: proof
L'insieme $K$ della proprietà 3 è compatto, quindi sta in una palla $B(x_0, D)$. Allora ogni punto di $X$ ha distanza al più $D$ dall'orbita $G x_0$. Sia $S$ l'insieme di tutti gli $s \neq 1$ in $G$ con $d(x_0, s x_0) \leq 2D + 1$. Per $s \in S$ la palla $B = B(x_0, 2D + 1)$ incontra $sB$ in $s x_0$. Quindi $S$ è finito per la proprietà 2.

Sia $g \in G$ e $d = d(x_0, g x_0)$. Se $d = 0$, allora $g \in S \cup \{ 1 \}$. Sia $d > 0$ e sia $n$ l'intero con $d \leq n < d + 1$. Su una geodetica da $x_0$ a $g x_0$ ci sono punti $x_0 = p_0, p_1, \dots, p_n = g x_0$ con $d(p_{i-1}, p_i) \leq 1$. Scegli $g_i \in G$ con $d(p_i, g_i x_0) \leq D$, dove $g_0 = 1$ e $g_n = g$. Sia $s_i = g_{i-1}^{-1} g_i$. Poiché $g_{i-1}$ agisce come isometria, $d(x_0, s_i x_0) = d(g_{i-1} x_0, g_i x_0) \leq D + 1 + D$. Quindi $s_i \in S \cup \{ 1 \}$ e $g = s_1 s_2 \cdots s_n$. Quindi $S$ genera $G$, e $|g|_S \leq d(x_0, g x_0) + 1$ in tutti e due i casi.

Nell'altro verso, sia $g = s_1 \cdots s_m$ con $m = |g|_S$ e $s_i \in S \cup S^{-1}$. I punti $x_0, s_1 x_0, s_1 s_2 x_0, \dots$ hanno passi di lunghezza al più $2D + 1$, quindi $d(x_0, g x_0) \leq (2D + 1) |g|_S$. Quindi
$$ |g^{-1}h|_S - 1 \leq d(g x_0, h x_0) \leq (2D + 1) \, |g^{-1}h|_S \qquad \text{per ogni } g, h \in G , $$ {#eq:qiso-orbit}
poiché $d(g x_0, h x_0) = d(x_0, g^{-1}h x_0)$. Quindi l'applicazione orbita è una quasi-isometria con costanti $L = 2D + 1$ e $C = \max(1, D)$ rispetto alla metrica di $S$. Per un altro insieme finito di generatori usa la parte 1 della @prop:qiso-first.
:::

Nota dove entra ogni ipotesi. La geodetica dà i passi, quindi la generazione finita è un risultato, non un'ipotesi. La proprietà 2 rende $S$ finito, e la proprietà 3 pone l'orbita vicino a ogni punto. Che $X$ sia proprio non è stato usato, perché la nostra proprietà 2 parla di palle.

::: example ex:qiso-hypotheses (Che cosa può andare storto)
Il gruppo $\mathbb{Z}$ agisce sul piano con $n \cdot (x, y) = (x + n, y)$. Le proprietà 1 e 2 valgono, ma nessun insieme compatto incontra ogni orbita, e l'orbita di $(0, 0)$ non è vicina a $(0, y)$ per $y$ grande. Il gruppo $\mathbb{R}$ agisce sulla retta per traslazioni. Le proprietà 1 e 3 valgono, la 2 no. Questo gruppo non è numerabile, quindi non è finitamente generato.
:::

## Il rivestimento universale di uno spazio compatto

Il gruppo fondamentale agisce sul rivestimento universale e lì ci serve una metrica. La lunghezza di un cammino $c \colon [0, 1] \to Y$ in uno spazio metrico è l'estremo superiore delle somme $\sum_i d(c(t_{i-1}), c(t_i))$ per $0 = t_0 < t_1 < \dots < t_n = 1$. Può essere infinita.

::: corollary cor:qiso-universal-cover (Rivestimenti universali di spazi compatti)
Sia $Y$ uno spazio geodetico compatto con rivestimento universale $q \colon X \to Y$. Definisci la lunghezza di un cammino $c$ in $X$ come la lunghezza di $q \circ c$, e sia $d(x, x')$ l'estremo inferiore delle lunghezze di tutti i cammini da $x$ a $x'$. Allora

1. $d$ è una metrica che induce la topologia di $X$, e $q$ è un'isometria su ogni palla di un certo raggio fissato;
2. $X$ è uno spazio geodetico proprio;
3. il gruppo di rivestimento, che è isomorfo a $\pi_1(Y)$, agisce geometricamente su $X$.

Quindi $\pi_1(Y)$ è finitamente generato e quasi-isometrico a $X$.
:::

::: proof
*Una scala.* Scrivi $B^\circ$ per le palle aperte. Sono connesse per archi in $Y$, poiché contengono una geodetica dal centro a ogni punto. $Y$ è compatto, quindi esiste $\epsilon > 0$ tale che ogni palla aperta $B^\circ(y, \epsilon)$ sia uniformemente rivestita. Per $x \in X$ e $y = q(x)$ esiste esattamente una sezione $\sigma_x \colon B^\circ(y, \epsilon) \to X$ di $q$ con $\sigma_x(y) = x$, e la sua immagine è aperta in $X$.

Sia $c$ un cammino da $x$ a $x'$ di lunghezza minore di $\epsilon$. Allora $q \circ c$ sta in $B^\circ(y, \epsilon)$, quindi $c = \sigma_x \circ q \circ c$ per il sollevamento unico dei cammini, e $x' = \sigma_x(q(x'))$. Nell'altro verso, sia $d(y, y') < \epsilon$. La geodetica da $y$ a $y'$ ha un sollevamento a un cammino da $x$ a $\sigma_x(y')$ della stessa lunghezza. Poiché i cammini in $Y$ non sono mai più corti della distanza tra gli estremi, ottieni
$$ d(x, x') < \epsilon \implies x' = \sigma_x(q(x')) \text{ e } d(x, x') = d(q(x), q(x')) , $$ {#eq:qiso-sheet}
e $\sigma_x$ manda $B^\circ(y, r)$ su $B^\circ(x, r)$ per $r \leq \epsilon$.

*1.* L'insieme dei punti a distanza finita da $x$ è aperto e ha complemento aperto, per le palle che abbiamo trovato. $X$ è connesso, quindi $d$ è finita. Se $d(x, x') = 0$, allora $x' = \sigma_x(q(x)) = x$ per l'@eq:qiso-sheet. Le palle $\sigma_x(B^\circ(y, r))$ sono una base di intorni di $x$, quindi $d$ induce la topologia di $X$. Due punti di $B^\circ(x, \frac{\epsilon}{2})$ hanno distanza minore di $\epsilon$, quindi $q$ la conserva.

*2.* La palla $B(x, \frac{\epsilon}{2})$ è l'immagine con $\sigma_x$ di una palla chiusa in $Y$, quindi è compatta. Supponi che $B(x, R)$ sia compatta. Coprila con un numero finito di palle $B(z_i, \frac{\epsilon}{8})$ con $z_i \in B(x, R)$. Sia $R < d(x, w) \leq R + \frac{\epsilon}{4}$. Prendi un cammino da $x$ a $w$ di lunghezza al più $R + \frac{3\epsilon}{8}$, e su di esso un punto $z$ con $d(x, z) = R$. La parte da $z$ a $w$ ha lunghezza al più $\frac{3\epsilon}{8}$. Se $z \in B(z_i, \frac{\epsilon}{8})$, allora $w \in B(z_i, \frac{\epsilon}{2})$. Quindi $B(x, R + \frac{\epsilon}{4})$ è un sottoinsieme chiuso di un'unione finita di insiemi compatti, ed è compatta. Per induzione tutte le palle sono compatte.

Sia $d = d(x, x')$. Per ogni $n$ prendi un cammino da $x$ a $x'$ di lunghezza minore di $d + \frac1n$, e su di esso un punto $m_n$ con $d(x, m_n) = \frac{d}{2}$. Allora $d(m_n, x') \leq \frac{d}{2} + \frac1n$. Una sottosuccessione converge a un punto $m$ che dista $\frac{d}{2}$ da tutti e due gli estremi. Ripeti l'operazione con le due metà, e così via. Ottieni punti $\gamma(t)$ per tutti i razionali diadici $t \in [0, 1]$ con $d(\gamma(s), \gamma(t)) = |s - t| \, d$. $X$ è completo, quindi $\gamma$ si estende a una geodetica.

*3.* Le palle di $Y$ sono connesse per archi, quindi $Y$ è localmente connesso per archi. Il gruppo di rivestimento $G$ è isomorfo a $\pi_1(Y)$ ed è transitivo su ogni fibra (@thm:covr-deck-group). Conserva $q$, quindi conserva le lunghezze e $d$. Sia $D$ il diametro di $Y$ e $x_0 \in X$. Per $x \in X$ il sollevamento di una geodetica da $q(x)$ a $q(x_0)$ termina in un punto $g x_0$ con $d(x, g x_0) \leq D$. Quindi la palla compatta $B(x_0, D)$ incontra ogni orbita. Sia $B = B(x, R)$ e $gB \cap B \neq \emptyset$. Allora $d(x, gx) \leq 2R$. Elementi $g$ diversi danno punti $gx$ diversi in una stessa fibra, poiché una trasformazione di rivestimento con un punto fisso è l'identità. Per l'@eq:qiso-sheet i punti di una fibra hanno distanze di almeno $\epsilon$. Una palla compatta contiene solo un numero finito di questi punti, quindi la proprietà 2 vale. Il resto è il @thm:qiso-svarc-milnor.
:::

Una varietà riemanniana compatta e connessa, con la sua distanza, è uno spazio geodetico compatto; G8 lo dimostra. Quindi il suo gruppo fondamentale è quasi-isometrico al suo rivestimento universale. Per il toro piatto $\mathbb{R}^2/\mathbb{Z}^2$ questo è l'@ex:qiso-plane. La prossima sezione tratta direttamente le altre superfici chiuse orientabili, senza questo corollario.

::: check chk:qiso-svarc-milnor
1. Quali sono $D$, $S$ e $L$ nella dimostrazione del @thm:qiso-svarc-milnor per $\mathbb{Z}$ su $\mathbb{R}$ e $x_0 = 0$, con il più piccolo $D$?
2. La circonferenza ha diametro $\pi$ rispetto alla lunghezza d'arco. Trova il più grande $\epsilon$ che funziona nella dimostrazione del @cor:qiso-universal-cover.
3. Il gruppo ciclico infinito è quasi-isometrico al rivestimento universale di un anello compatto con la sua metrica di lunghezza?
:::
