---
title: Proprietà degli insiemi iperbolici
source: content/N10-dynamical-systems/09-horseshoe/04-hors-properties.md
source_hash: "23dce9fd"
translator: agent
reviewed_by: ""
---

Un punto fisso iperbolico ha una varietà stabile locale e una varietà instabile locale (@thm:stm-unstable-manifold). Un insieme iperbolico le ha in ogni suo punto, e nel ferro di cavallo si incrociano come le linee di una griglia. Questa sezione enuncia il risultato generale, lo scrive in modo esplicito per il ferro di cavallo e dimostra che le orbite vicine di un ferro di cavallo si separano.

## Varietà stabili e instabili locali

Per $\varepsilon > 0$ e un punto $p$, l'*insieme stabile locale* e l'*insieme instabile locale* sono
$$ \begin{gathered} W^s_\varepsilon(p) = \{ q : d(f^n(q), f^n(p)) \le \varepsilon \text{ per ogni } n \ge 0 \} , \\ W^u_\varepsilon(p) = \{ q : d(f^{-n}(q), f^{-n}(p)) \le \varepsilon \text{ per ogni } n \ge 0 \} . \end{gathered} $$ {#eq:hors-local-sets}

::: proposition prop:hors-local-manifolds (Varietà locali di un insieme iperbolico)
Sia $\Lambda$ un insieme iperbolico di un diffeomorfismo $f$ di classe $C^1$. Esiste un $\varepsilon > 0$ tale che per ogni $p \in \Lambda$ l'insieme $W^s_\varepsilon(p)$ è un disco di classe $C^1$ che passa per $p$, tangente a $E^s_p$, e $d(f^n(q), f^n(p)) \to 0$ in modo esponenziale per ogni $q$ del disco. Lo stesso vale per $W^u_\varepsilon(p)$, con $E^u_p$ e $f^{-1}$. I dischi dipendono in modo continuo da $p$.
:::

Non lo dimostriamo; vedi [@katok1995, Capitolo 6]. Per un punto fisso iperbolico è il @thm:stm-unstable-manifold, e la dimostrazione per un insieme fa agire la trasformazione del grafico del Capitolo 3 lungo l'orbita di $p$, con una decomposizione diversa in ogni punto. La continuità in $p$ viene dalla continuità della decomposizione nel @thm:hors-hyperbolic.

## Struttura prodotto locale

::: definition def:hors-local-product (Struttura prodotto locale)
Un insieme iperbolico $\Lambda$ ha una **struttura prodotto locale** se esistono $\delta, \varepsilon > 0$ tali che per ogni $p, q \in \Lambda$ con $d(p, q) < \delta$ l'insieme $W^s_\varepsilon(p) \cap W^u_\varepsilon(q)$ è un singolo punto, indicato con $[p, q]$, e questo punto appartiene a $\Lambda$.
:::

Il punto $[p, q]$ ha il futuro di $p$ e il passato di $q$: la sua orbita in avanti segue quella di $p$, e quella all'indietro segue quella di $q$. Per il ferro di cavallo tutto questo è esplicito. Usa la norma del massimo e, poiché $f$ è definita solo su $S$, prendi negli insiemi dell'@eq:hors-local-sets solo i punti le cui orbite restano in $S$ per tutti gli istanti considerati.

::: example ex:hors-local-product (La struttura prodotto del ferro di cavallo)
Siano $0 < \varepsilon < \frac13$ e $p = (x_p, y_p) \in \Lambda$. Un punto $q = (x_q, y_q)$ la cui orbita in avanti resta in $S$ ha $x_q \in C$ per la @prop:hors-product-cantor. Se $x_q \ne x_p$, le prime coordinate $T^n(x_q)$ e $T^n(x_p)$ si allontanano del fattore $3$ finché stanno nello stesso terzo di $[0, 1]$. Poi finiscono in terzi diversi, a distanza almeno $\frac13$. Quindi $q \in W^s_\varepsilon(p)$ impone $x_q = x_p$. Viceversa, se $x_q = x_p$, i due punti stanno nelle stesse strisce a ogni istante, e la distanza delle seconde coordinate si riduce del fattore $3$ a ogni passo. Quindi
$$ W^s_\varepsilon(p) = \{ x_p \} \times \big( [y_p - \varepsilon, y_p + \varepsilon] \cap [0, 1] \big) , \qquad W^u_\varepsilon(q) = \big( [x_q - \varepsilon, x_q + \varepsilon] \cap [0, 1] \big) \times \{ y_q \} , $$
il secondo con lo stesso ragionamento per $f^{-1}$. Se $\lVert p - q \rVert \le \varepsilon$, i due segmenti si incontrano nel singolo punto
$$ [p, q] = (x_p, y_q) \in C \times C = \Lambda . $$
Quindi $\Lambda$ ha una struttura prodotto locale, con $\delta = \varepsilon$. In termini di codici, per il @thm:hors-horseshoe-conjugacy, $[p, q]$ ha codice $\ldots q_{-2} q_{-1} . p_0 p_1 \ldots$, il passato di $q$ unito al futuro di $p$.
:::

Unire il passato di una successione al futuro di un'altra è sempre possibile in $\Sigma_2^{\mathbb{Z}}$, e per questo il ferro di cavallo ha questa struttura. Non tutti gli insiemi iperbolici la hanno. Un punto fisso iperbolico insieme all'orbita di un punto omoclinico trasversale è un insieme iperbolico. Però, vicino al punto fisso, il punto $[p, q]$ di due punti adatti dell'orbita è un nuovo punto omoclinico, che non appartiene all'insieme. Gli insiemi iperbolici con struttura prodotto locale sono quelli che coincidono con il più grande insieme invariante contenuto in qualche loro intorno [@katok1995].

## Espansività

Le orbite di un ferro di cavallo non possono restare vicine per sempre: due orbite diverse si allontanano, nel futuro o nel passato, di una quantità fissata. Questa è l'espansività (@def:sst-expansive), dimostrata nel Capitolo 4 per l'applicazione del gatto con la costante $\frac14$ (@prop:sst-expansive).

::: proposition prop:hors-expansive (I ferri di cavallo sono espansivi)
1. Sia $g$ un omeomorfismo di uno spazio metrico compatto $X$ coniugato allo shift a due lati su $\Sigma_N^{\mathbb{Z}}$. Allora $g$ è espansivo.
2. Il ferro di cavallo $f$ su $\Lambda$ è espansivo, con ogni costante $c < \frac13$ nella norma del massimo.
:::

::: proof
1. Se $s \ne t$ in $\Sigma_N^{\mathbb{Z}}$ differiscono nella posizione $i$, allora $\sigma^i(s)$ e $\sigma^i(t)$ differiscono nella posizione $0$, quindi $d(\sigma^i(s), \sigma^i(t)) \ge 1$. Sia $h \colon X \to \Sigma_N^{\mathbb{Z}}$ una coniugazione, con $h \circ g = \sigma \circ h$. Poiché $X$ è compatto, $h$ è uniformemente continua, ed esiste $c > 0$ tale che $d(h(x), h(y)) < 1$ ogni volta che $d(x, y) \le c$. Se $d(g^n(x), g^n(y)) \le c$ per ogni $n \in \mathbb{Z}$, allora $d(\sigma^n(h(x)), \sigma^n(h(y))) < 1$ per ogni $n$, quindi $h(x) = h(y)$ e $x = y$.
2. Siano $p \ne q$ in $\Lambda$. Se $x_p \ne x_q$, il ragionamento dell'@ex:hors-local-product trova un $n \ge 0$ con $\lVert f^n(p) - f^n(q) \rVert \ge \frac13$. Se $y_p \ne y_q$, lo stesso ragionamento con $f^{-1}$ trova un $n \le 0$.
:::

La parte 1 dice che una costante esiste, e la parte 2 ne dà una buona. Ogni insieme iperbolico è espansivo, con un ragionamento analogo che usa le varietà locali della @prop:hors-local-manifolds al posto delle coordinate [@katok1995, Capitolo 6]. La costante è legata all'$\varepsilon$ delle varietà locali. Due orbite che nel futuro restano a distanza al più $\varepsilon$ stanno su un'unica varietà stabile locale, e se lo fanno anche nel passato stanno su un'unica varietà instabile locale. I due dischi si incontrano solo in un punto.

L'ultima proprietà degli insiemi iperbolici è che persistono. Se $g$ è $C^1$ vicino a $f$, allora $g$ ha un insieme iperbolico vicino a $\Lambda$ su cui è coniugato a $f$ su $\Lambda$ [@katok1995, Capitolo 18]. La Sezione 9.5 dimostra questo fatto per il ferro di cavallo dell'applicazione di Hénon, dove non costa più della dimostrazione che il ferro di cavallo esiste.

::: check chk:hors-properties
1. Siano $p = (0, 0)$ e $q = (\frac{1}{27}, \frac{2}{27})$ in $\Lambda$. Calcola $[p, q]$ e $[q, p]$, e verifica che stanno tutti e due in $\Lambda$.
2. Due punti $p$ e $q$ di $\Lambda$ hanno lo stesso codice nelle posizioni $-5, \ldots, 5$ e simboli diversi nella posizione $6$. Maggiora $\lVert p - q \rVert$, e dimostra che $\lVert f^6(p) - f^6(q) \rVert \ge \frac13$.
3. Quali costanti dà la dimostrazione della parte 1 della @prop:hors-expansive per lo shift stesso, con $h$ l'identità?
:::
