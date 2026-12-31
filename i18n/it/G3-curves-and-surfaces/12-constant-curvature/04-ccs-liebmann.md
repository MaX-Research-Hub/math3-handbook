---
title: Il teorema di Liebmann
source: content/G3-curves-and-surfaces/12-constant-curvature/04-ccs-liebmann.md
source_hash: "5a0e4605"
translator: agent
reviewed_by: ""
---

La sfera ha curvatura costante, e Heinrich Liebmann dimostrò nel 1899 che è l'unica superficie compatta con questa proprietà [@liebmann1899]. Questo è il **teorema di Liebmann**. Due anni dopo Hilbert diede una dimostrazione breve, a partire da un lemma sulla curvatura principale massima e minima [@hilbert1901]. Questa sezione dimostra il lemma, il teorema e un secondo teorema sulle superfici a curvatura media costante.

## Carte formate da linee di curvatura

Vicino a ogni punto possiamo scegliere una normale unitaria e con essa le curvature principali $k_1 \ge k_2$ della @def:gmap-principal-curvatures. Per la @prop:gcv-principal-from-kh sono $k_{1,2} = H \pm \sqrt{H^2 - K}$, quindi sono continue. Lontano dai punti ombelicali $k_1 > k_2$, e allora sono lisce. Le dimostrazioni di questa sezione e della successiva usano due carte adatte alla forma della superficie. Enunciamo la loro esistenza senza dimostrarla.

::: lemma lem:ccs-special-charts (Carte formate da linee di curvatura e da curve asintotiche)
1. Intorno a un punto non ombelicale esiste una carta le cui curve coordinate sono linee di curvatura. In essa $F = f = 0$.
2. Intorno a un punto con $K < 0$ esiste una carta le cui curve coordinate sono curve asintotiche. In essa $e = g = 0$.
:::

Tutte e due le parti derivano dal teorema secondo cui due campi di direzioni lisci indipendenti sono, intorno a un punto, le direzioni coordinate di una carta [@docarmo2016, Sezione 3-4]. In una carta del primo tipo con $\mathbf{x}_u$ nella direzione di $k_1$, la matrice di $-d\mathbf{N}$ è diagonale, quindi $e = k_1E$ e $g = k_2G$. Le equazioni di Codazzi-Mainardi (@thm:egr-codazzi) con $F = f = 0$ diventano
$$ e_v = \frac{E_v}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) , \qquad g_u = \frac{G_u}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) . $$ {#eq:ccs-codazzi-lines}
Sostituiamo $e = k_1E$ nella prima. Otteniamo $(k_1)_vE + k_1E_v = \tfrac12 E_v(k_1 + k_2)$, e nello stesso modo per la seconda, con $g = k_2G$. Quindi
$$ E_v = -\frac{2E\,(k_1)_v}{k_1 - k_2} , \qquad G_u = \frac{2G\,(k_2)_u}{k_1 - k_2} . $$ {#eq:ccs-ev-gu}

## Il lemma di Hilbert

::: theorem thm:ccs-hilbert-lemma (Il lemma di Hilbert)
Sia $p$ un punto di $S$ non ombelicale, in modo che $k_1 > k_2$ in $p$. Se $k_1$ ha un massimo locale in $p$ e $k_2$ ha un minimo locale in $p$, allora $K(p) \le 0$.
:::

::: proof
Scegliamo una carta di linee di curvatura attorno a $p = \mathbf{x}(u_0, v_0)$ come nel @lem:ccs-special-charts, con $\mathbf{x}_u$ nella direzione di $k_1$, così piccola che $k_1 > k_2$ in tutti i suoi punti. In $p$ le derivate prime di $k_1$ e $k_2$ sono $0$, quindi $E_v = G_u = 0$ in $p$ per l'@eq:ccs-ev-gu. La funzione $v \mapsto k_1(u_0, v)$ ha un massimo locale in $v_0$, quindi $(k_1)_{vv} \le 0$ in quel punto. Nello stesso modo $(k_2)_{uu} \ge 0$ in $p$. Deriviamo l'@eq:ccs-ev-gu. Tutti i termini che contengono $(k_1)_v$ o $(k_2)_u$ si annullano in $p$, e
$$ E_{vv} = -\frac{2E\,(k_1)_{vv}}{k_1 - k_2} \ge 0 , \qquad G_{uu} = \frac{2G\,(k_2)_{uu}}{k_1 - k_2} \ge 0 \qquad \text{in } p . $$
La formula per le coordinate ortogonali (@thm:egr-orthogonal) è
$$ K = -\frac{1}{2\sqrt{EG}} \Big[ \Big( \frac{E_v}{\sqrt{EG}} \Big)_v + \Big( \frac{G_u}{\sqrt{EG}} \Big)_u \Big] . $$
In $p$ i termini con $E_v$ e $G_u$ si annullano, quindi $K(p) = -(E_{vv} + G_{uu})/(2EG) \le 0$.
:::

Il lemma dice che in un punto con $K > 0$ la curvatura principale maggiore non può avere un massimo mentre la minore ha un minimo, a meno che il punto non sia ombelicale. La @fig:ccs-hilbert-lemma mostra un punto in cui le ipotesi sono soddisfatte, su un toro.

::: figure fig:ccs-hilbert-lemma {fig=g3-ccs-hilbert-lemma width=1.0}
A sinistra: il toro $\big( (2 + \cos v)\cos u, \ (2 + \cos v)\sin u, \ \sin v \big)$ con il suo equatore interno $v = \pi$. A destra: le curvature principali $k_1 = 1$ e $k_2 = \cos v/(2 + \cos v)$ e la curvatura gaussiana $K = k_1k_2$ in funzione di $v$. Sull'equatore interno $k_1$ ha un massimo, $k_2$ ha un minimo, e $K = -1 \le 0$, come dice il lemma di Hilbert.
:::

## I teoremi

::: theorem thm:ccs-liebmann (Liebmann)
Una superficie compatta, connessa e regolare $S$ con curvatura gaussiana costante $K$ è una sfera di raggio $1/\sqrt{K}$.
:::

::: proof
Per il @thm:gcv-compact-elliptic, $S$ ha un punto in cui $K > 0$, quindi la costante $K$ è positiva. Allora $H^2 \ge K > 0$, quindi $H \ne 0$. In ogni punto scegliamo la normale unitaria con $H > 0$. Con questa scelta $k_1 = H + \sqrt{H^2 - K}$ e $k_2 = K/k_1$ sono funzioni continue su $S$ con $k_1 \ge k_2 > 0$.

La superficie è compatta, quindi $k_1$ ha un massimo in un punto $p$. Poiché $k_2 = K/k_1$ e $K$ è costante, $k_2$ ha il suo minimo in $p$. Se $p$ non fosse ombelicale, il lemma di Hilbert darebbe $K(p) \le 0$. Quindi $p$ è ombelicale, e per ogni $q \in S$
$$ k_1(p) \ge k_1(q) \ge k_2(q) \ge k_2(p) = k_1(p) . $$
Quindi ogni punto di $S$ è ombelicale, e per il @thm:gmap-umbilical la superficie connessa $S$ sta in un piano o in una sfera $\Sigma$. Poiché $K > 0$, sta in una sfera, di raggio $1/\sqrt{K}$. L'insieme $S$ è compatto, quindi è chiuso in $\Sigma$. L'inclusione di $S$ in $\Sigma$ è un diffeomorfismo locale per il @thm:rsf-inverse-function, poiché il suo differenziale è l'identità di $T_pS = T_p\Sigma$. Quindi $S$ è aperto in $\Sigma$. La sfera è connessa, quindi $S = \Sigma$.
:::

La stessa dimostrazione funziona quando $H$ è costante invece di $K$.

::: theorem thm:ccs-constant-mean (Superfici compatte a curvatura media costante)
Una superficie compatta, connessa e regolare $S$ con $K > 0$ e curvatura media costante $H$ è una sfera.
:::

::: proof
Scegliamo la normale con $H > 0$ in ogni punto, come prima. Allora $k_1 = H + \sqrt{H^2 - K}$ è massima dove $K$ è minima, e lì $k_2 = 2H - k_1$ è minima. Sia $p$ un punto in cui $K$ ha il suo minimo su $S$. Se $p$ non fosse ombelicale, il lemma di Hilbert darebbe $K(p) \le 0$. Quindi $p$ è ombelicale, $H^2 - K(p) = 0$, e $H^2 - K(q) \le H^2 - K(p) = 0$ per ogni $q \in S$. Quindi ogni punto è ombelicale, e concludiamo come nella dimostrazione precedente.
:::

Una bolla di sapone ha curvatura media costante, poiché la differenza di pressione dentro e fuori è un multiplo costante di $H$, per la legge di Young-Laplace. Alexandrov dimostrò nel 1962 che ogni superficie compatta senza autointersezioni con $H$ costante è una sfera, senza la condizione $K > 0$ [@alexandrov1962]. La condizione che la superficie non si intersechi non si può eliminare: Wente trovò nel 1986 un toro a curvatura media costante che incontra se stesso [@wente1986].

::: check chk:ccs-liebmann
1. Perché il teorema di Liebmann non si applica al fuso della @sec:ccs-revolution, o al cilindro?
2. Sul toro della @fig:ccs-hilbert-lemma, dove ha il suo massimo $k_2$, e quanto vale lì $K$? Perché il lemma di Hilbert non dice nulla in quel punto?
3. L'ellissoide $x^2 + y^2 + z^2/4 = 1$ è compatto e ha $K > 0$. Che cosa dice il @thm:ccs-constant-mean sulla sua curvatura media?
:::
