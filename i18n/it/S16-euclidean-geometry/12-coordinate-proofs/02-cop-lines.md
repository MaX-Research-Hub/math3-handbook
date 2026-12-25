---
title: Rette e coefficienti angolari
source: content/S16-euclidean-geometry/12-coordinate-proofs/02-cop-lines.md
source_hash: "ef061f02"
translator: agent
reviewed_by: ""
---

In S14 una retta ha ottenuto un'equazione $y = mx + b$, e il suo coefficiente angolare $m$ era la variazione verticale divisa per la variazione orizzontale. Quel volume ha mostrato con triangoli simili che il coefficiente angolare non dipende dai due punti che scegliamo, e ha trovato i coefficienti angolari di rette perpendicolari con un quarto di giro. Questa sezione dimostra gli stessi fatti a partire dalla @sec:cop-axes. Scriviamo l'equazione come $y = mx + k$, perché nelle sezioni successive usiamo la lettera $b$ per una coordinata.

## L'equazione di una retta

::: proposition prop:cop-line (L'equazione di una retta)
(a) Una retta verticale è l'insieme dei punti $(x, y)$ con $x = a$, per un numero $a$.

(b) Sia $\ell$ una retta non verticale. Due punti distinti qualsiasi $(x_1, y_1)$ e $(x_2, y_2)$ di $\ell$ soddisfano $x_1 \ne x_2$, e il rapporto
$$ m = \frac{y_2 - y_1}{x_2 - x_1} $$
è lo stesso per tutte queste coppie. È il coefficiente angolare di $\ell$. Esiste un numero $k$ tale che $\ell$ è l'insieme dei punti con $y = mx + k$.

(c) Viceversa, per due numeri qualsiasi $m$ e $k$, i punti con $y = mx + k$ formano una retta non verticale.
:::

::: proof
La parte (a) è il @lem:cop-vertical.

(b) Mostriamo prima che $\ell$ incontra ogni retta verticale $v$ esattamente in un punto. Incontra $v$ al massimo una volta, perché $\ell \ne v$ (@thm:prf-lines-meet-once). Supponi che $\ell$ e $v$ siano parallele. L'asse $x$ è perpendicolare a $v$, quindi per il @cor:pll-perp-to-parallel incontra $\ell$ e le è perpendicolare. Allora $\ell$ è verticale, il che è falso. Quindi $\ell$ incontra $v$. Quindi per ogni numero $x$ la retta $\ell$ ha esattamente un punto con questa coordinata $x$, e due punti distinti di $\ell$ hanno coordinate $x$ diverse.

Ora prendi tre punti distinti $P_1$, $P_2$, $P_3$ di $\ell$. Per l'assioma del righello su $\ell$, uno dei tre è compreso tra gli altri due; numeriamoli in modo che $P_2$ sia compreso tra $P_1$ e $P_3$. Con $t = P_1 P_2 / P_1 P_3$, la @prop:cop-section dà $x_2 - x_1 = t(x_3 - x_1)$ e $y_2 - y_1 = t(y_3 - y_1)$, e anche $x_3 - x_2 = (1 - t)(x_3 - x_1)$ e $y_3 - y_2 = (1 - t)(y_3 - y_1)$. Quindi le coppie $P_1 P_2$, $P_2 P_3$ e $P_1 P_3$ danno lo stesso rapporto. Ora prendi due coppie qualsiasi $PQ$ e $RS$ di punti di $\ell$. Le terne $P, Q, R$ e $Q, R, S$ mostrano che $PQ$, $QR$ e $RS$ danno lo stesso rapporto; se due dei punti coincidono, basta una terna. Quindi tutte le coppie danno lo stesso numero $m$.

Fissa un punto $(x_0, y_0)$ di $\ell$, e poni $k = y_0 - m x_0$. Ogni punto $(x, y)$ di $\ell$ soddisfa $y - y_0 = m(x - x_0)$, quindi $y = mx + k$. Viceversa, sia $y = mx + k$. Il punto di $\ell$ con coordinata $x$ ha coordinata $y$ pari a $mx + k = y$, quindi è il punto $(x, y)$, e $(x, y)$ appartiene a $\ell$.

(c) I punti $(0, k)$ e $(1, m + k)$ stanno su rette verticali diverse, quindi la retta che li unisce non è verticale. Per la (b) il suo coefficiente angolare è $\frac{(m + k) - k}{1 - 0} = m$, e la sua equazione è $y = mx + k$, perché passa per $(0, k)$. Quindi i punti con $y = mx + k$ sono i punti di questa retta.
:::

Una retta verticale non ha coefficiente angolare, perché la variazione orizzontale $x_2 - x_1$ è 0. Ogni retta ha un'equazione $px + qy = r$ con $p$ e $q$ non entrambi nulli: per $x = a$ prendi $p = 1$ e $q = 0$, e per $y = mx + k$ prendi $p = -m$ e $q = 1$.

## Rette parallele e perpendicolari

::: theorem thm:cop-parallel (Rette parallele hanno coefficienti angolari uguali)
Due rette distinte non verticali sono parallele esattamente quando hanno la stesso coefficiente angolare. Due rette verticali distinte sono parallele, e una retta verticale incontra ogni retta non verticale.
:::

::: proof
Siano $y = m_1 x + k_1$ e $y = m_2 x + k_2$ le due rette. Un punto comune soddisfa $m_1 x + k_1 = m_2 x + k_2$. Se $m_1 = m_2$, allora $k_1 \ne k_2$, perché le rette sono diverse, e l'equazione non ha soluzione: le rette sono parallele. Se $m_1 \ne m_2$, l'equazione ha la soluzione $x = \frac{k_2 - k_1}{m_1 - m_2}$, e le rette si incontrano. I fatti sulle rette verticali sono nelle dimostrazioni del @thm:cop-coordinates e della @prop:cop-line.
:::

::: theorem thm:cop-perpendicular (Rette perpendicolari)
Due rette non verticali, con coefficienti angolari $m_1$ e $m_2$, sono perpendicolari esattamente quando
$$ m_1 m_2 = -1 . $$
Una retta verticale è perpendicolare esattamente alle rette orizzontali, le rette con coefficiente angolare 0.
:::

::: proof
Se $m_1 = m_2$, le rette sono parallele o coincidenti, quindi non sono perpendicolari, e $m_1 m_2 = m_1^2 \ge 0$ non è $-1$. Quindi sia $m_1 \ne m_2$. Per il @thm:cop-parallel le rette si incontrano in un punto $P = (p, q)$. Come nella @fig:cop-slopes (b), poni
$$ Q = (p + 1,\ q + m_1) , \qquad R = (p + 1,\ q + m_2) . $$
Il punto $Q$ appartiene alla prima retta, perché sta un passo a destra di $P$ e il coefficiente angolare è $m_1$, e $R$ appartiene alla seconda retta. I punti $Q$ e $R$ stanno su una stessa retta verticale, e $Q \ne R$. Per l'@eq:cop-distance e la @prop:cop-level-distance,
$$ PQ^2 = 1 + m_1^2 , \qquad PR^2 = 1 + m_2^2 , \qquad QR^2 = (m_1 - m_2)^2 = m_1^2 - 2 m_1 m_2 + m_2^2 . $$
Dunque
$$ PQ^2 + PR^2 - QR^2 = 2 + 2 m_1 m_2 . $$
Se $m_1 m_2 = -1$, questa espressione è 0, quindi $PQ^2 + PR^2 = QR^2$, e l'angolo $QPR$ è un angolo retto per l'inverso di Pitagora (@thm:pyt-converse). Se le rette sono perpendicolari, l'angolo $QPR$ è un angolo retto, quindi $PQ^2 + PR^2 = QR^2$ per il teorema di Pitagora (@thm:pyt-similar), e $m_1 m_2 = -1$.

Sia $v$ una retta verticale. Ogni retta orizzontale le è perpendicolare per il @thm:cop-coordinates. Viceversa, sia $\ell \perp v$. La retta $v$ è l'asse $y$ o le è parallela, quindi $\ell$ è perpendicolare all'asse $y$ (@cor:pll-perp-to-parallel), e $\ell$ è orizzontale.
:::

::: figure fig:cop-slopes {fig=s16-cop-slopes width=0.8}
(a) Rette parallele con coefficiente angolare $\tfrac12$: i triangoli di pendenza con variazione orizzontale 2 e variazione verticale 1 sono uguali su entrambe le rette. (b) Rette per $P$ con coefficienti angolari $m_1$ e $m_2$. I punti $Q$ e $R$ stanno un passo a destra di $P$ sulle due rette, e $QR$ è verticale, con lunghezza $|m_1 - m_2|$.
:::

In S14 il numero $-\frac{1}{m}$ era chiamato il reciproco negativo di $m$, e il criterio è stato dimostrato ruotando di un angolo retto un triangolo di pendenza. Qui la dimostrazione usa il teorema di Pitagora e il suo inverso. Le due dimostrazioni si basano su fatti diversi e danno lo stesso criterio.

::: example ex:cop-foot (La distanza da un punto a una retta)
Trova la distanza dal punto $P = (6, 1)$ alla retta $\ell$ con equazione $y = 2x - 1$.

Il segmento più breve da $P$ a $\ell$ è la perpendicolare (@thm:iso-shortest). La retta per $P$ perpendicolare a $\ell$ ha coefficiente angolare $-\frac12$, quindi la sua equazione è $y - 1 = -\frac12 (x - 6)$, oppure $x + 2y = 8$. Il piede $F$ appartiene a entrambe le rette: $x + 2(2x - 1) = 8$ dà $x = 2$ e $y = 3$. Quindi $F = (2, 3)$, e la distanza è $PF = \sqrt{4^2 + 2^2} = 2\sqrt5 \approx 4.47$.
:::

## Dilatazioni

Il Capitolo 6 ha studiato i triangoli simili, e S12 ha costruito figure simili con una dilatazione. Con le coordinate, una dilatazione è una formula breve.

::: proposition prop:cop-enlargement (Una dilatazione in coordinate)
Sia $k > 0$, e sia $E$ la trasformazione che porta ogni punto $(x, y)$ in $(kx, ky)$. Allora $E(P) E(Q) = k \cdot PQ$ per tutti i punti $P$ e $Q$. Quindi $E$ porta ogni triangolo in un triangolo simile con rapporto $k$, e ogni retta in una retta parallela o nella retta stessa.
:::

::: proof
Per l'@eq:cop-distance, $E(P) E(Q)^2 = (k x_2 - k x_1)^2 + (k y_2 - k y_1)^2 = k^2 \cdot PQ^2$. Un triangolo $PQR$ va in un triangolo con tre lati $k$ volte più lunghi, quindi i due triangoli sono simili per il criterio LLL (@thm:smr-sss). La retta $y = mx + c$ va nei punti $(kx, k(mx + c))$, che soddisfano $Y = mX + kc$ con $X = kx$ e $Y = ky$: una retta con la stesso coefficiente angolare. Una retta verticale $x = a$ va nella retta verticale $x = ka$.
:::

Il punto $O$ resta fisso, e ogni punto $P$ si muove lungo la semiretta $OP$ fino a $k$ volte la sua distanza da $O$. Questa è la dilatazione con centro $O$ e fattore $k$ di S12.

::: check chk:cop-lines
1. Trova il coefficiente angolare e l'equazione della retta per $(-1, 4)$ e $(3, -4)$.
2. Le rette $y = \frac23 x + 1$ e $3x + 2y = 5$ sono parallele, perpendicolari o nessuna delle due cose?
3. Nella dimostrazione del @thm:cop-perpendicular, perché abbiamo bisogno di $m_1 \ne m_2$ prima di scegliere $P$?
:::
