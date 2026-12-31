---
title: Curvature principali
source: content/G3-curves-and-surfaces/05-gauss-map/04-gmap-principal.md
source_hash: "3f8ad42a"
translator: agent
reviewed_by: ""
---

La curvatura normale $II_{\mathbf{p}}(\mathbf{T})$ è una forma quadratica valutata sulla circonferenza unitaria di $T_{\mathbf{p}}S$. Il teorema spettrale di A1 descrive completamente una funzione di questo tipo: ha un valore massimo e un valore minimo, in direzioni ortogonali, e in mezzo segue una regola fissata.

## Curvature principali e direzioni principali

Scegli una base ortonormale di $T_{\mathbf{p}}S$. Per il @thm:gmap-self-adjoint la matrice di $W_{\mathbf{p}}$ in questa base è una matrice [[symmetric-matrix|simmetrica]] $2 \times 2$. Il [[spectral-decomposition|teorema spettrale]] (@thm:spectral-real) dà una base ortonormale $\mathbf{e}_1$, $\mathbf{e}_2$ di $T_{\mathbf{p}}S$ formata da [[eigenvector|autovettori]] di $W_{\mathbf{p}}$, con [[eigenvalue|autovalori]] reali $k_1 \ge k_2$.

::: definition def:gmap-principal-curvatures (Curvature principali e direzioni principali)
Gli autovalori $k_1 \ge k_2$ dell'operatore di forma $W_{\mathbf{p}}$ sono le **curvature principali** di $S$ in $\mathbf{p}$. Un autovettore unitario di $W_{\mathbf{p}}$ è una **direzione principale** di $S$ in $\mathbf{p}$.
:::

::: lean def:gmap-principal-curvatures
:::

Le curvature principali cambiano segno con l'orientazione, e allora $k_1$ e $k_2$ si scambiano i nomi. Quando $k_1 > k_2$ ci sono due direzioni principali a meno di segno, $\pm\mathbf{e}_1$ e $\pm\mathbf{e}_2$, e sono ortogonali. Quando $k_1 = k_2$, ogni versore di $T_{\mathbf{p}}S$ è una direzione principale.

Sulla sfera unitaria con la normale esterna, $W = -\mathrm{id}$ per l'@ex:gmap-forms, quindi $k_1 = k_2 = -1$. Sul cilindro di raggio $r$ con la normale esterna, la direzione della generatrice $(0, 0, 1)$ ha autovalore $0$ e la direzione orizzontale ha $-1/r$, quindi $k_1 = 0$ e $k_2 = -1/r$. Sulla sella $z = xy$ nell'origine, $W$ ha la matrice con elementi $0, 1, 1, 0$ nella base $(1, 0, 0)$, $(0, 1, 0)$. Quindi $k_1 = 1$ nella direzione $(1, 1, 0)/\sqrt{2}$ e $k_2 = -1$ nella direzione $(1, -1, 0)/\sqrt{2}$.

## Formula di Eulero

::: theorem thm:gmap-euler (Formula di Eulero)
Siano $\mathbf{e}_1$, $\mathbf{e}_2$ direzioni principali ortonormali in $\mathbf{p}$ con curvature principali $k_1$, $k_2$. Il versore $\mathbf{T} = \cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2$ ha curvatura normale
$$ k_n(\theta) = II_{\mathbf{p}}(\mathbf{T}) = k_1 \cos^2\theta + k_2 \sin^2\theta . $$ {#eq:gmap-euler}
In particolare $k_1$ è la curvatura normale massima e $k_2$ quella minima in $\mathbf{p}$.
:::

::: proof
$W\mathbf{T} = k_1\cos\theta\,\mathbf{e}_1 + k_2\sin\theta\,\mathbf{e}_2$, quindi $\langle W\mathbf{T}, \mathbf{T} \rangle = k_1\cos^2\theta + k_2\sin^2\theta$. Questo vale $k_2 + (k_1 - k_2)\cos^2\theta$, che sta tra $k_2$ e $k_1$ e assume tutti e due i valori.
:::

::: lean thm:gmap-euler
:::

L'ultimo enunciato è anche il teorema di [[rayleigh-quotient|Rayleigh]] (@thm:rayleigh) per l'applicazione autoaggiunta $W_{\mathbf{p}}$. Con $\cos^2\theta = (1 + \cos 2\theta)/2$ la formula diventa
$$ k_n(\theta) = \frac{k_1 + k_2}{2} + \frac{k_1 - k_2}{2} \cos 2\theta . $$
Quindi la curvatura normale è un'onda di periodo $\pi$ attorno al valore medio $(k_1 + k_2)/2$, con ampiezza $(k_1 - k_2)/2$. Due direzioni ortogonali $\theta$ e $\theta + \pi/2$ hanno curvature normali con somma $k_1 + k_2$, e la media di $k_n$ su tutte le direzioni è $(k_1 + k_2)/2$. La @fig:gmap-euler disegna l'onda per due punti.

::: figure fig:gmap-euler {fig=g3-gmap-euler width=1.0}
La curvatura normale $k_n(\theta)$ per $0 \le \theta \le \pi$. (a) $k_1 = 2$, $k_2 = 0.5$: in tutte le direzioni la superficie si piega dalla stessa parte. (b) $k_1 = 1$, $k_2 = -2$: la curvatura normale è zero nelle due direzioni $\theta_0$ e $\pi - \theta_0$ con $\tan^2\theta_0 = -k_1/k_2$.
:::

Eulero pubblicò questa formula nel 1767, nelle memorie di Berlino per il 1760, con i raggi di curvatura delle sezioni normali al posto delle curvature. Affermò che le sezioni di curvatura massima e minima sono sempre perpendicolari, e che tre sezioni determinano tutte le altre (@exr:gmap-euler1767).

## Punti ombelicali

::: definition def:gmap-umbilical (Punto ombelicale)
Un punto $\mathbf{p}$ di $S$ è un **punto ombelicale**, o un ombelico, quando $k_1 = k_2$. Allora $W_{\mathbf{p}} = k\,\mathrm{id}$ con $k = k_1 = k_2$, e tutte le sezioni normali in $\mathbf{p}$ hanno la stessa curvatura $\lvert k \rvert$.
:::

::: lean def:gmap-umbilical
:::

Tutti i punti di un piano sono ombelicali con $k = 0$, e tutti i punti di una sfera di raggio $r$ sono ombelicali con $k = \pm 1/r$. Un cilindro non ha ombelichi. Un ellissoide con tre semiassi diversi ha esattamente quattro ombelichi (@exr:gmap-ellipsoid-umbilics), e la @fig:gmap-lines-curvature nella sezione successiva li mostra. I pezzi aperti connessi di piani e sfere sono le uniche superfici connesse senza altri punti.

::: theorem thm:gmap-umbilical (Superfici con soli punti ombelicali)
Se tutti i punti di una superficie regolare connessa $S$ sono ombelicali, allora $S$ è contenuta in un piano o in una sfera.
:::

La dimostrazione è nell'@exr:gmap-umbilical-proof. In una carta, $\mathbf{N}_u = -k\,\mathbf{x}_u$ e $\mathbf{N}_v = -k\,\mathbf{x}_v$, e l'uguaglianza delle derivate parziali miste costringe $k$ a essere costante. Se $k = 0$, la normale è costante e la carta sta in un piano. Se $k \ne 0$, il punto $\mathbf{x} + \mathbf{N}/k$ è costante, e la carta sta su una sfera centrata in questo punto. La connessione estende la conclusione da una carta a tutta $S$.

::: check chk:gmap-principal
1. In un punto con $k_1 = 3$ e $k_2 = 1$, trova la curvatura normale nella direzione a $60^\circ$ da $\mathbf{e}_1$, e le direzioni dove $k_n = 2$.
2. Dimostra che un punto in cui le sezioni normali in tre direzioni, a due a due né uguali né opposte, hanno la stessa curvatura con segno è un ombelico.
:::
