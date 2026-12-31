---
title: L'applicazione di Gauss di una superficie minima
source: content/G3-curves-and-surfaces/11-minimal-surfaces/05-msf-gauss-map.md
source_hash: "37cd43e0"
translator: agent
reviewed_by: ""
---

Su una superficie minima le due curvature principali sono numeri opposti. Questa sezione mostra che cosa ne segue per l'applicazione di Gauss: conserva gli angoli dove $K \ne 0$, la curvatura non è mai positiva, e la curvatura totale della superficie di Enneper è $-4\pi$.

## Applicazioni di Gauss conformi

Sia $S$ una superficie minima con [[gauss-map|applicazione di Gauss]] $N$. In ogni punto l'operatore di forma $W_{\mathbf{p}} = -dN_{\mathbf{p}}$ è autoaggiunto (@thm:gmap-self-adjoint). Quindi $dN_{\mathbf{p}}$ è autoaggiunto con autovalori $-k_1$ e $-k_2$, e $H = 0$ dice che $k_2 = -k_1$.

::: proposition prop:msf-nonpositive (Le superfici minime hanno $K \le 0$)
Una superficie minima ha $K = -k_1^2 \le 0$ in ogni punto, e $K = 0$ esattamente nei suoi punti piani.
:::

::: proof
Da $k_2 = -k_1$ otteniamo $K = k_1 k_2 = -k_1^2$. Questo è $0$ esattamente quando $k_1 = k_2 = 0$, che è la definizione di punto piano.
:::

::: lean prop:msf-nonpositive
:::

::: theorem thm:msf-gauss-map-conformal (L'applicazione di Gauss è conforme)
Sia $S$ una superficie minima. Allora per ogni $\mathbf{a}, \mathbf{b} \in T_{\mathbf{p}}S$
$$ \langle dN_{\mathbf{p}}(\mathbf{a}), dN_{\mathbf{p}}(\mathbf{b}) \rangle = -K(\mathbf{p}) \, \langle \mathbf{a}, \mathbf{b} \rangle . $$ {#eq:msf-gauss-conformal}
Quindi vicino a ogni punto con $K \ne 0$ l'applicazione di Gauss è un'applicazione conforme di $S$ nella sfera unitaria, con $\mu^2 = -K$ nella @def:ffm-conformal.
:::

::: proof
Siano $\mathbf{e}_1$, $\mathbf{e}_2$ una base ortonormale di direzioni principali, con $dN_{\mathbf{p}}(\mathbf{e}_1) = -k_1\mathbf{e}_1$ e $dN_{\mathbf{p}}(\mathbf{e}_2) = k_1\mathbf{e}_2$. Per $\mathbf{a} = a_1\mathbf{e}_1 + a_2\mathbf{e}_2$ e $\mathbf{b} = b_1\mathbf{e}_1 + b_2\mathbf{e}_2$,
$$ \langle dN_{\mathbf{p}}(\mathbf{a}), dN_{\mathbf{p}}(\mathbf{b}) \rangle = \langle -k_1 a_1\mathbf{e}_1 + k_1 a_2\mathbf{e}_2, \ -k_1 b_1\mathbf{e}_1 + k_1 b_2\mathbf{e}_2 \rangle = k_1^2 (a_1 b_1 + a_2 b_2) . $$
Per la @prop:msf-nonpositive, $k_1^2 = -K$. Dove $K \ne 0$, il differenziale $dN_{\mathbf{p}}$ è invertibile, quindi lì $N$ è un diffeomorfismo locale per il @thm:rsf-inverse-function, e l'@eq:msf-gauss-conformal è la condizione della @def:ffm-conformal.
:::

::: lean thm:msf-gauss-map-conformal
:::

Vale in parte anche il viceversa. Se $\lvert dN_{\mathbf{p}}(\mathbf{a}) \rvert = \mu \lvert \mathbf{a} \rvert$ con $\mu > 0$ per ogni $\mathbf{a}$, allora $k_1^2 = k_2^2 = \mu^2$, quindi $k_2 = -k_1$ oppure $k_2 = k_1$. Una superficie con applicazione di Gauss conforme è minima oppure ha solo punti ombelichi, e la sfera è del secondo tipo.

## La curvatura dai dati

Per la superficie con dati di Weierstrass l'@eq:msf-normal dice che $N = \boldsymbol{\sigma} \circ g$, dove $\boldsymbol{\sigma}$ è la carta stereografica @eq:rsf-stereo-inverse. Questo dà $K$ in forma chiusa.

::: proposition prop:msf-curvature-data (La curvatura della superficie con dati)
Nei punti regolari della superficie con dati di Weierstrass $(f, g)$,
$$ K = -\bigg( \frac{4 \, \lvert g' \rvert}{\lvert f \rvert \, (1 + \lvert g \rvert^2)^2} \bigg)^2 . $$ {#eq:msf-curvature}
:::

::: proof
Scriviamo $g = a + ib$ come applicazione $(u, v) \mapsto (a, b)$ del piano. Per l'@eq:msf-polynomial, $a_u + ib_u = g'$ e $a_v + ib_v = ig'$. Quindi la matrice delle derivate parziali di questa applicazione è $\lvert g' \rvert$ volte una rotazione, e moltiplica tutte le lunghezze per il fattore $\lvert g' \rvert$. Per l'@eq:rsf-stereo-metric, $\boldsymbol{\sigma}$ moltiplica le lunghezze per il fattore $2/(1 + \lvert g \rvert^2)$. Quindi $(N \circ \mathbf{x})_u$ ha lunghezza $2\lvert g' \rvert/(1 + \lvert g \rvert^2)$, mentre $\mathbf{x}_u$ ha lunghezza $\lambda = \frac12 \lvert f \rvert (1 + \lvert g \rvert^2)$. Per l'@eq:msf-gauss-conformal con $\mathbf{a} = \mathbf{b} = \mathbf{x}_u$,
$$ -K = \frac{\lVert dN(\mathbf{x}_u) \rVert^2}{\lVert \mathbf{x}_u \rVert^2} = \frac{4\lvert g' \rvert^2}{(1 + \lvert g \rvert^2)^2} \cdot \frac{4}{\lvert f \rvert^2 (1 + \lvert g \rvert^2)^2} . $$
Questa è l'@eq:msf-curvature.
:::

Quindi i punti piani della superficie sono gli zeri di $g'$. Per i dati $(f, z)$ non ce ne sono, e l'applicazione di Gauss è iniettiva, poiché $\boldsymbol{\sigma}$ e $z \mapsto z$ lo sono.

## La curvatura totale della superficie di Enneper

::: proposition prop:msf-enneper-total (La curvatura totale della superficie di Enneper)
Sia $D_R$ il disco $u^2 + v^2 \le R^2$ nella carta dell'@ex:msf-enneper-data. Allora
$$ \iint_{D_R} K \, dA = -\frac{4\pi R^2}{1 + R^2} , $$
e tende a $-4\pi$ per $R \to \infty$. L'applicazione di Gauss manda $D_R$ in modo biunivoco su una calotta sferica di area $4\pi R^2/(1 + R^2)$, e l'intera superficie sulla sfera senza il polo nord.
:::

::: proof
Per $f = 1$, $g = z$ e $r^2 = u^2 + v^2$ l'@eq:msf-curvature dà $K = -16/(1 + r^2)^4$, e $dA = \lambda^2 \, du \, dv$ con $\lambda^2 = (1 + r^2)^2/4$. In coordinate polari
$$ \iint_{D_R} K \, dA = -\int_0^{2\pi} \!\! \int_0^R \frac{4 r}{(1 + r^2)^2} \, dr \, d\theta = -8\pi \Big[ -\frac{1}{2(1 + r^2)} \Big]_0^R = -\frac{4\pi R^2}{1 + R^2} . $$
Per l'@eq:msf-normal, $N$ manda la circonferenza $r = R$ nella circonferenza di altezza $(R^2 - 1)/(R^2 + 1)$ sulla sfera, e il disco $D_R$ nella calotta che sta sotto. Per l'@ex:ffm-cap questa calotta ha area $2\pi \big( 1 + (R^2 - 1)/(R^2 + 1) \big) = 4\pi R^2/(1 + R^2)$.
:::

Quindi la curvatura totale del disco è l'opposto dell'area della sua immagine di Gauss, come prevede il @thm:gcv-area-ratio per un'applicazione di Gauss che inverte l'orientazione. Un pezzo della superficie e la sua immagine sono nella @fig:msf-gauss-map. L'intera superficie di Enneper ha curvatura totale $-4\pi$, l'opposto dell'area della sfera. Osserman dimostrò nel 1964 che una superficie minima completa con curvatura totale finita ha curvatura totale $-4\pi m$ per un intero $m \ge 0$. Dimostrò anche che la sua applicazione di Gauss, letta in una carta stereografica, è una funzione razionale di grado $m$ [@osserman1964].

::: figure fig:msf-gauss-map {fig=g3-msf-gauss-map width=1.0}
A sinistra: la superficie di Enneper per $r \le 1.2$ nella carta dell'@ex:msf-enneper-data, con le circonferenze $r = 0.4$, $0.8$, $1.2$ e sei raggi. A destra: l'immagine con l'applicazione di Gauss, una calotta della sfera. Le circonferenze e i raggi vanno in paralleli e in meridiani, e si incontrano ancora ad angolo retto.
:::

::: check chk:msf-gauss-map
1. Calcola $K$ nell'origine della superficie di Enneper nella carta dell'@ex:msf-enneper-data.
2. Perché l'applicazione di Gauss di un elicoide non è iniettiva?
3. Per quali valori di $R$ il disco $D_R$ della superficie di Enneper ha curvatura totale $-2\pi$?
:::
