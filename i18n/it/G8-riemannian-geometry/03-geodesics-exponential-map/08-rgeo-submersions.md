---
title: Geodetiche di submersioni
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/08-rgeo-submersions.md
source_hash: "12c621c9"
translator: agent
reviewed_by: ""
---

Sia $\pi \colon M \to B$ una submersione riemanniana (@def:rmet-submersion). Un vettore di $M$ è orizzontale se è ortogonale alla fibra. Per un vettore orizzontale $v$ si ha $|d\pi v| = |v|$, per ogni $v$ si ha $|d\pi v| \le |v|$, e quindi $d(\pi(p), \pi(q)) \le d(p, q)$.

::: proposition prop:rgeo-horizontal (Geodetiche orizzontali)
Sia $\gamma \colon I \to M$ una geodetica con $\gamma'(t_0)$ orizzontale per un $t_0 \in I$. Allora $\gamma'(t)$ è orizzontale per ogni $t \in I$, e $\pi \circ \gamma$ è una geodetica di $B$ con la stessa velocità.
:::

::: proof
Dimostriamo prima l'enunciato vicino a $t_0 = 0$. Sia $p = \gamma(0)$ e $v = \gamma'(0)$. Se $v = 0$, non c'è nulla da dimostrare. Sia $\alpha$ la geodetica di $B$ con $\alpha'(0) = d\pi_p v \ne 0$. Per $|t|$ sufficientemente piccolo la curva $\alpha$ è immersa, e $\alpha'$ si estende a un campo liscio $Y$ su un insieme aperto di $B$. Il sollevamento orizzontale $\bar{Y}$ è un campo liscio su $M$. Sia $\bar{\alpha}$ la sua curva integrale con $\bar{\alpha}(0) = p$. Allora $\bar{\alpha}'$ è orizzontale, $\bar{\alpha}'(0) = v$, e $\pi \circ \bar{\alpha}$ è la curva integrale di $Y$ da $\pi(p)$, cioè $\alpha$.

Per il @cor:rgeo-shortest-is-geodesic, $\alpha$ è minima tra $\alpha(t_1)$ e $\alpha(t_2)$ per $t_1 < t_2$ vicini a $0$. Quindi
$$ L\big(\bar{\alpha}|_{[t_1, t_2]}\big) = L\big(\alpha|_{[t_1, t_2]}\big) = d\big(\alpha(t_1), \alpha(t_2)\big) \le d\big(\bar{\alpha}(t_1), \bar{\alpha}(t_2)\big) . $$ {#eq:rgeo-lift}
Quindi $\bar{\alpha}$ è una curva minima vicino a $0$. Ha velocità costante, quindi è una geodetica per lo stesso corollario. Ha lo stesso dato iniziale di $\gamma$. Quindi $\gamma = \bar{\alpha}$ vicino a $0$, e l'enunciato vale vicino a $0$.

L'insieme di tutti i $t \in I$ per cui $\gamma'(t)$ è orizzontale è chiuso in $I$. Per la prima parte è anche aperto, e contiene $t_0$. Quindi coincide con tutto $I$. Per la prima parte ancora, $\pi \circ \gamma$ è una geodetica vicino a ogni $t \in I$.
:::

Quindi le geodetiche di $B$ provengono dalle geodetiche orizzontali di $M$: si parte da un sollevamento orizzontale della velocità e si proietta. Una geodetica di $M$ non orizzontale può avere immagine che non è una geodetica. Con l'applicazione di Hopf, le circonferenze massime di $S^3$ vanno in punti, in circonferenze massime e anche in circonferenze più piccole. La @fig:rgeo-horizontal mostra un caso orizzontale.

::: example ex:rgeo-cpn (Geodetiche di $\mathbb{CP}^n$)
Sia $\pi \colon S^{2n+1} \to \mathbb{CP}^n$ il quoziente per i numeri complessi di modulo unitario, $\pi(z) = [z]$, con la metrica di Fubini-Study (@def:rmet-fubini-study). La fibra per $z$ ha come vettore tangente $iz$. Quindi un vettore $w$ in $z$ è orizzontale se il prodotto hermitiano $\langle z, w \rangle_{\mathbb{C}}$ è $0$. Per la @prop:rgeo-horizontal le geodetiche di velocità unitaria sono
$$ \gamma(t) = [\cos t \, z + \sin t \, w] , \qquad |z| = |w| = 1 , \quad \langle z, w \rangle_{\mathbb{C}} = 0 . $$ {#eq:rgeo-cpn}
Si ha $\gamma(t + \pi) = \gamma(t)$, poiché il punto della sfera cambia solo segno. Per $0 < t < \pi$ si ha $\sin t \ne 0$, quindi $\gamma(t) \ne [z]$. Quindi tutte le geodetiche di $\mathbb{CP}^n$ sono chiuse, con lunghezza $\pi$.

Per $n = 1$, $\mathbb{CP}^1$ è la sfera di raggio $\frac12$, e le sue circonferenze massime hanno lunghezza $2\pi \cdot \frac12 = \pi$.

*Il raggio di iniettività è $\frac{\pi}{2}$.* Supponi che $w$ e $w'$ siano orizzontali in $z$ con $|w|, |w'| < \frac{\pi}{2}$, e che $\exp_{[z]}$ mandi tutti e due nello stesso punto $[\zeta]$. Il numero $\langle z, \zeta \rangle_{\mathbb{C}}$ non è $0$. Quindi esattamente un versore $\zeta$ sulla retta ha $\langle z, \zeta \rangle_{\mathbb{C}} > 0$. Determina $|w| = \arccos \langle z, \zeta \rangle_{\mathbb{C}}$ e la direzione di $w$, che è la direzione di $\zeta - \cos|w| \, z$. Quindi $w = w'$. L'applicazione inversa è liscia, perché $\zeta$ dipende in modo liscio dal punto e $\zeta \mapsto w$ è un'inversa di $\exp_z$ sulla sfera. Per $|w| = \frac{\pi}{2}$, i vettori $w$ e $-w$ danno lo stesso punto $[w]$.
:::

::: figure fig:rgeo-horizontal {fig=g8-rgeo-horizontal width=1.0}
Una geodetica orizzontale di $S^3$. (a) In $\mathbb{R}^3$ con proiezione stereografica: la circonferenza massima orizzontale $\cos t \, z + \sin t \, w$ (spessa, tratteggiata dove il toro la nasconde) e le parti visibili di otto fibre. Incontra ognuna di queste fibre ad angolo retto, e due volte. I punti sono i suoi punti visibili per $t = \frac{k\pi}{8}$. (b) La sua immagine sulla sfera di raggio $\frac12$ è una circonferenza massima, che la geodetica percorre due volte.
:::

::: check chk:rgeo-submersions
1. Sia $M = B \times F$ un prodotto con la proiezione su $B$. Quali geodetiche sono orizzontali?
2. La geodetica @eq:rgeo-cpn ha un sollevamento di lunghezza $2\pi$ che si chiude in $S^{2n+1}$. Perché questo non è in contraddizione con la lunghezza $\pi$?
3. Trova la massima distanza tra due punti di $\mathbb{CP}^n$, sapendo che due punti qualsiasi sono uniti da una geodetica minima.
:::
