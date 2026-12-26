---
title: Insiemi iperbolici
source: content/N10-dynamical-systems/09-horseshoe/03-hors-hyperbolic-sets.md
source_hash: "4c1d6532"
translator: agent
reviewed_by: ""
---

Un punto fisso iperbolico ha una direzione stabile e una instabile (@def:hgr-hyperbolic-fixed-point). Il ferro di cavallo ha queste direzioni in ogni punto di $\Lambda$, le stesse in tutti i punti: la derivata contrae i vettori verticali del fattore $3$ e dilata quelli orizzontali dello stesso fattore. Questa sezione rende precisa l'idea per un insieme invariante, dà un criterio con coni e lo applica al ferro di cavallo e all'applicazione del gatto.

## La definizione

Sia $f$ un diffeomorfismo da un aperto $U \subset \mathbb{R}^n$ su un aperto, oppure un diffeomorfismo del toro $T^2$, la cui derivata è quella di un sollevamento (@def:sst-cat-map). Indica con $Df^n(p)$ la derivata di $f^n$ in $p$, per ogni $n \in \mathbb{Z}$, quindi $Df^{-n}(p)$ è la derivata di $f^{-n}$ in $p$.

::: definition def:hors-hyperbolic-set (Insieme iperbolico)
Un insieme compatto $\Lambda \subset U$ con $f(\Lambda) = \Lambda$ è un **insieme iperbolico** di $f$ se esistono costanti $C \ge 1$ e $0 < \lambda < 1$ e, per ogni $p \in \Lambda$, una decomposizione $\mathbb{R}^n = E^s_p \oplus E^u_p$ tale che
1. $Df(p) E^s_p = E^s_{f(p)}$ e $Df(p) E^u_p = E^u_{f(p)}$,
2. $\lVert Df^n(p) v \rVert \le C \lambda^n \lVert v \rVert$ per $v \in E^s_p$ e $n \ge 0$,
3. $\lVert Df^{-n}(p) v \rVert \le C \lambda^n \lVert v \rVert$ per $v \in E^u_p$ e $n \ge 0$.
:::

Un punto fisso iperbolico $p$ dà l'insieme iperbolico $\{ p \}$, per il @thm:hgr-adapted-norm, e l'orbita di un punto periodico iperbolico di un'applicazione (@def:hgr-hyperbolic-fixed-point) è un insieme iperbolico nello stesso modo. La costante $C$ dipende dalla norma; la condizione no, poiché tutte le norme su $\mathbb{R}^n$ sono equivalenti.

Per il ferro di cavallo, la derivata in ogni punto di $\Lambda$ è la matrice diagonale con elementi $\pm 3$ e $\pm \frac13$. Con la piega liscia della Sezione 9.1, $f$ è un diffeomorfismo, e in un intorno di $\Lambda$ valgono le formule affini dell'@eq:hors-map. Quindi $\Lambda$ è un insieme iperbolico, con $E^u_p$ orizzontale, $E^s_p$ verticale, $C = 1$ e $\lambda = \frac13$.

::: theorem thm:hors-hyperbolic (La decomposizione di un insieme iperbolico)
Sia $\Lambda$ un insieme iperbolico di $f$.
1. Per ogni $p \in \Lambda$, $E^s_p$ è l'insieme dei vettori $v$ per cui $Df^n(p) v$ resta limitato per $n \to \infty$, e $E^u_p$ è l'insieme di quelli per cui $Df^{-n}(p) v$ resta limitato. In particolare la decomposizione è unica.
2. I sottospazi $E^s_p$ ed $E^u_p$ dipendono in modo continuo da $p \in \Lambda$.
3. Esiste una costante $K$ tale che $\lVert v_s \rVert \le K \lVert v \rVert$ e $\lVert v_u \rVert \le K \lVert v \rVert$ ogni volta che $v = v_s + v_u$ con $v_s \in E^s_p$, $v_u \in E^u_p$ e $p \in \Lambda$.
:::

::: proof
1. Scrivi $v = v_s + v_u$. Allora $Df^n(p) v_s \to 0$. Il vettore $u_n = Df^n(p) v_u$ appartiene a $E^u_{f^n(p)}$ e $Df^{-n}(f^n(p)) u_n = v_u$, quindi $\lVert u_n \rVert \ge C^{-1} \lambda^{-n} \lVert v_u \rVert$. Quindi $Df^n(p) v$ resta limitato se e solo se $v_u = 0$. L'affermazione per $E^u_p$ è analoga con $f^{-1}$.

2. Misura la distanza tra due sottospazi con la norma della differenza delle proiezioni ortogonali; i sottospazi di ogni dimensione formano allora uno spazio compatto. Sia $p_k \to p$ in $\Lambda$. Passa a una sottosuccessione in cui le dimensioni di $E^s_{p_k}$ sono una costante $d$ e $E^s_{p_k}$ converge a un sottospazio $E$ di dimensione $d$. Ogni $v \in E$ è limite di vettori $v_k \in E^s_{p_k}$, e per $m \ge 0$ fissato
$$ \lVert Df^m(p) v \rVert = \lim_k \lVert Df^m(p_k) v_k \rVert \le C \lambda^m \lVert v \rVert , $$
poiché $Df^m$ è continua. Per la parte 1, $E \subset E^s_p$. Allo stesso modo $E^u_{p_k}$ ha un limite $E'$ di dimensione $n - d$ contenuto in $E^u_p$. Poiché $\dim E^s_p + \dim E^u_p = n$, le due inclusioni sono uguaglianze. Ogni sottosuccessione ha a sua volta una sottosuccessione con questi limiti, quindi $E^s_{p_k} \to E^s_p$ e $E^u_{p_k} \to E^u_p$.

3. Sia $P_p$ la proiezione su $E^s_p$ lungo $E^u_p$. Prendi basi di $E^s_{p_k}$ e $E^u_{p_k}$ che convergono a basi di $E^s_p$ ed $E^u_p$. La matrice con queste colonne converge a una matrice invertibile, quindi anche la sua inversa converge, e $P_{p_k} \to P_p$. Quindi $p \mapsto \lVert P_p \rVert$ è continua sull'insieme compatto $\Lambda$ ed è al più una costante $K_0$. Prendi $K = K_0 + 1$, poiché $v_u = v - P_p v$.
:::

La parte 3 dice che l'angolo tra $E^s_p$ ed $E^u_p$ resta lontano da $0$. Senza questa proprietà, due direzioni quasi coincidenti potrebbero contenere vettori che la derivata tratta in modo opposto.

## Il criterio dei coni

Le decomposizioni sono difficili da trovare direttamente, ma i coni invarianti (@def:stm-cone) sono spesso facili da verificare. Nel piano, con la norma $\lVert v \rVert = \max(\lvert v_1 \rvert, \lvert v_2 \rvert)$, prendi i coni $C^u = \{ \lvert v_2 \rvert \le \lvert v_1 \rvert \}$ e $C^s = \{ \lvert v_1 \rvert \le \lvert v_2 \rvert \}$.

::: proposition prop:hors-cones (Criterio dei coni)
Sia $\Lambda \subset U \subset \mathbb{R}^2$ compatto con $f(\Lambda) = \Lambda$, e sia $\mu > 1$. Supponi che per ogni $p \in \Lambda$:

- (U) se $v \in C^u$ e $w = Df(p) v$, allora $w \in C^u$ e $\lvert w_1 \rvert \ge \mu \lvert v_1 \rvert$;
- (S) se $v \in C^s$ e $w = Df^{-1}(p) v$, allora $w \in C^s$ e $\lvert w_2 \rvert \ge \mu \lvert v_2 \rvert$.

Allora $\Lambda$ è un insieme iperbolico, con $C = 1$ e $\lambda = 1/\mu$ nella norma del massimo, e $E^u_p \subset C^u$, $E^s_p \subset C^s$.
:::

::: proof
Per $p \in \Lambda$ e $n \ge 0$ sia $K_n(p) = Df^n(f^{-n}(p))\, C^u$. La condizione (U) in $f^{-n-1}(p)$ dà $K_{n+1}(p) \subset K_n(p)$, e $K_0(p) = C^u$. Ogni $K_n(p)$ è un'unione chiusa di rette per $0$, e ciascuna di queste rette in $C^u$ incontra la retta $\{ v_1 = 1 \}$ in un punto. Quindi gli insiemi $K_n(p) \cap \{ v_1 = 1 \}$ sono compatti, non vuoti e annidati, e $E^u_p = \bigcap_n K_n(p)$ contiene una retta.

Sia $v \in E^u_p$. Per ogni $n$, il vettore $Df^{-n}(p) v$ appartiene a $C^u$, e la (U) usata $n$ volte dà $\lvert v_1 \rvert \ge \mu^n \lvert (Df^{-n}(p) v)_1 \rvert$. In $C^u$ la norma è la prima coordinata, quindi
$$ \lVert Df^{-n}(p) v \rVert \le \mu^{-n} \lVert v \rVert \qquad (v \in E^u_p , \ n \ge 0) . $$ {#eq:hors-cone-bound}
Se $E^u_p$ contenesse due vettori indipendenti, l'@eq:hors-cone-bound e la linearità darebbero $Df^{-n}(p) w \to 0$ per ogni $w \in \mathbb{R}^2$, in particolare per $e_2 = (0, 1)$. Ma $e_2 \in C^s$, e (S) dà $\lVert Df^{-n}(p) e_2 \rVert \ge \mu^n$. Quindi $E^u_p$ è una retta. Poiché $Df(p) K_n(p) = K_{n+1}(f(p))$ e $Df(p)$ è una biiezione, $Df(p) E^u_p = E^u_{f(p)}$.

Lo stesso ragionamento con $f^{-1}$, (S) e $C^s$ dà una retta $E^s_p \subset C^s$ con $Df(p) E^s_p = E^s_{f(p)}$ e $\lVert Df^n(p) v \rVert \le \mu^{-n} \lVert v \rVert$ per $v \in E^s_p$ (@exr:hors-cones). Le due rette sono distinte, poiché $Df^{-n}(p)$ dovrebbe insieme contrarre e dilatare un vettore di tutte e due. Quindi $\mathbb{R}^2 = E^s_p \oplus E^u_p$.
:::

Il ferro di cavallo supera il criterio con $\mu = 3$. La Sezione 9.5 lo usa per l'applicazione di Hénon, dove la derivata varia da punto a punto e nessuno sa scrivere la decomposizione in modo esplicito.

## Diffeomorfismi di Anosov

::: definition def:hors-anosov (Diffeomorfismo di Anosov)
Un diffeomorfismo $f$ del toro $T^2$, o di una qualsiasi varietà compatta, è un **diffeomorfismo di Anosov** se tutto lo spazio è un insieme iperbolico di $f$.
:::

::: proposition prop:hors-cat-anosov (L'applicazione del gatto è di Anosov)
L'applicazione del gatto è un diffeomorfismo di Anosov di $T^2$. Con la norma euclidea puoi prendere $C = 1$ e $\lambda = (3 - \sqrt5)/2 = 0.382$, con $E^u_p$ ed $E^s_p$ gli autospazi di $A$ in ogni punto $p$.
:::

::: proof
La derivata dell'applicazione del gatto è $A$ in ogni punto. Sia $S = (\sqrt5 - 1)/2 = 0.618$, in modo che $S^2 + S = 1$. Allora $e_u = (1, S)$ soddisfa $A e_u = (2 + S, 1 + S) = \lambda^{-1} e_u$, poiché $\lambda^{-1} = 2 + S$ e $(2 + S) S = 1 + S$. Il vettore $e_s = (1, -1/S)$ soddisfa $A e_s = \lambda e_s$ nello stesso modo. Prendi $E^u_p = \mathbb{R} e_u$ ed $E^s_p = \mathbb{R} e_s$ per ogni $p$. Sono invarianti, $A$ moltiplica i vettori di $E^s_p$ per $\lambda$ e $A^{-1}$ moltiplica i vettori di $E^u_p$ per $\lambda$, quindi le condizioni sono soddisfatte con $C = 1$.
:::

La matrice $A$ è simmetrica, quindi $e_u$ ed $e_s$ sono ortogonali, come mostra il riquadro (a) della @fig:hors-cat. Il riquadro (b) mostra il meccanismo dei coni della @prop:hors-cones all'opera: $A$ manda il quadrante $\{ v_1, v_2 \ge 0 \}$ dentro se stesso, sul cono tra $(2, 1)$ e $(1, 1)$, e $A^2$ lo manda sul cono tra $(5, 3)$ e $(3, 2)$. I coni annidati si restringono sulla retta di $e_u$, la cui pendenza $S$ è compresa tra le pendenze $\frac35$ e $\frac23$.

::: figure fig:hors-cat {fig=n10-hors-cat panels=2 width=1.0}
L'applicazione del gatto è di Anosov. (a) La direzione instabile $e_u$ e la direzione stabile $e_s$ in punti del toro; sono le stesse in ogni punto. (b) Il quadrante $C$ e le sue immagini $AC$ e $A^2 C$, che si restringono sulla retta instabile, tratteggiata.
:::

Anosov dimostrò che ogni diffeomorfismo di Anosov è strutturalmente stabile [@anosov1967]. Per l'applicazione del gatto questo è il @thm:sst-cat-map, la cui dimostrazione usa solo l'iperbolicità di $A$. La dimostrazione generale è in [@katok1995, Capitolo 18]. La Sezione 9.4 mostra che cosa ne resta per un insieme iperbolico che non è tutto lo spazio.

::: check chk:hors-hyperbolic-sets
1. Verifica che $\{ (0, 0) \}$ sia un insieme iperbolico del ferro di cavallo, e trova $E^s$, $E^u$, $C$ e $\lambda$.
2. L'applicazione lineare $(x, y) \mapsto (2x, y)$ fissa ogni punto del segmento $\{ 0 \} \times [0, 1]$. Questo segmento è un insieme iperbolico? Quale condizione non vale?
3. Dimostra che $A$ trasforma il cono compreso tra $(2, 1)$ e $(1, 1)$ nel cono compreso tra $(5, 3)$ e $(3, 2)$.
:::
