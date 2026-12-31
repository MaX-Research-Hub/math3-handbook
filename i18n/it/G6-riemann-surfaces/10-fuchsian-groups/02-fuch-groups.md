---
title: Gruppi fuchsiani
source: content/G6-riemann-surfaces/10-fuchsian-groups/02-fuch-groups.md
source_hash: "7b439f25"
translator: agent
reviewed_by: ""
---

Il gruppo di un rivestimento $\mathbb{D} \to X$ agisce senza punti fissi. I gruppi delle tassellazioni possono contenere anche rotazioni di una piastrella, quindi ora ammettiamo punti fissi. Lavoriamo con $H$ e scriviamo
$$ \operatorname{PSL}(2, \mathbb{R}) = \operatorname{SL}(2, \mathbb{R}) / \{ \pm I \} \cong \operatorname{Aut}(H) , $$
dove $\pm M$ indica l'applicazione $z \mapsto \frac{az + b}{cz + d}$ (@prop:conf-half-plane-automorphisms). Per $z = x + iy$ useremo spesso
$$ \operatorname{Im}(Mz) = \frac{\operatorname{Im} z}{|cz + d|^2} . $$ {#eq:fuch-imaginary-part}

## Tre tipi di automorfismi

Per il @thm:conf-types un'applicazione di Möbius è parabolica, ellittica, iperbolica o lossodromica, a seconda della sua traccia. Qui le matrici sono reali, quindi l'ultimo tipo non si presenta.

::: proposition prop:fuch-trace-types (Tipi in $H$)
Sia $T \neq 1$ in $\operatorname{PSL}(2, \mathbb{R})$ con traccia $\pm \tau$.
1. Se $|\tau| < 2$, allora $T$ è ellittica. Ha esattamente un punto fisso $p$ in $H$, e in una coordinata di disco $w$ con $w(p) = 0$ è una rotazione $w \mapsto e^{i \theta} w$.
2. Se $|\tau| = 2$, allora $T$ è parabolica. Ha esattamente un punto fisso all'infinito e nessuno in $H$, ed è coniugata in $\operatorname{PSL}(2, \mathbb{R})$ a $z \mapsto z + 1$ oppure a $z \mapsto z - 1$.
3. Se $|\tau| > 2$, allora $T$ è iperbolica. Ha esattamente due punti fissi all'infinito e nessuno in $H$, ed è coniugata a $z \mapsto \lambda z$ con $\lambda > 1$ e $\sqrt{\lambda} + 1/\sqrt{\lambda} = |\tau|$.
:::

::: proof
I punti fissi sono le soluzioni di $cz^2 + (d - a) z - b = 0$, con $z = \infty$ soluzione se $c = 0$. Il discriminante è $(d - a)^2 + 4bc = \tau^2 - 4$. Quindi ci sono due punti fissi coniugati, uno reale o infinito, oppure due di questo tipo.

Nel primo caso sia $w = \frac{z - p}{z - \bar{p}}$. Allora $T$ diventa un automorfismo di $\mathbb{D}$ che fissa $0$, quindi è una rotazione (@thm:conf-disc-automorphisms). Nel secondo caso un elemento di $\operatorname{PSL}(2, \mathbb{R})$ porta il punto fisso in $\infty$. Allora $T(z) = \lambda z + b$, e $\lambda = 1$, poiché $\infty$ è l'unico punto fisso. Un'applicazione $z \mapsto \mu z$ con $\mu > 0$ rende $b = \pm 1$. Nel terzo caso portiamo i punti fissi in $0$ e $\infty$, scambiati da $- 1/z$ se necessario. Allora $T(z) = \lambda z$ con $\lambda > 1$, e la sua matrice ha elementi $\sqrt{\lambda}$ e $1/\sqrt{\lambda}$.
:::

::: lean prop:fuch-trace-types
:::

Per esempio, $z \mapsto 2z$ è iperbolica, $z \mapsto z + 1$ è parabolica e $z \mapsto - 1/z$ è ellittica con punto fisso $i$ e $\theta = \pi$. La @fig:fuch-types mostra come si muovono i punti.

::: figure fig:fuch-types {fig=g6-fuch-types width=1.0}
I punti $T^n(z)$ per un punto $z$ in $H$. (a) Ellittica: i punti stanno su una circonferenza iperbolica attorno al punto fisso, qui con $T^6 = 1$. (b) Parabolica: $T(z) = z + 1$ si muove lungo le rette orizzontali. (c) Iperbolica: $T(z) = \frac{3}{2} z$ si muove lungo i raggi da $0$, allontanandosi da $0$ verso $\infty$.
:::

## Gruppi discreti

::: definition def:fuch-fuchsian (Gruppo fuchsiano)
Un **gruppo fuchsiano** è un sottogruppo $\Gamma$ di $\operatorname{PSL}(2, \mathbb{R})$ che è discreto: esiste un intorno $W$ di $\{ I, - I \}$ in $\operatorname{SL}(2, \mathbb{R}) \subset \mathbb{R}^4$ tale che nessun $\pm M \neq 1$ in $\Gamma$ ha una matrice in $W$. Il punto fisso in $H$ di un elemento ellittico di $\Gamma$ è un **punto ellittico del gruppo fuchsiano** $\Gamma$. Il numero di elementi del suo stabilizzatore $\Gamma_p$ è il suo *ordine*.
:::

::: lean def:fuch-fuchsian
:::

Con $C(z) = \frac{z - i}{z + i}$ le stesse parole valgono per i gruppi di automorfismi di $\mathbb{D}$.

::: theorem thm:fuch-discrete (I gruppi discreti agiscono in modo propriamente discontinuo)
Sia $\Gamma$ un sottogruppo di $\operatorname{PSL}(2, \mathbb{R})$. Allora $\Gamma$ è discreto se e solo se per ogni compatto $K \subset H$ ci sono solo un numero finito di $g \in \Gamma$ con $gK \cap K \neq \varnothing$. In questo caso:
1. ogni stabilizzatore $\Gamma_p$ con $p \in H$ è un gruppo ciclico finito;
2. ogni $p \in H$ ha intorni $U$ piccoli quanto si vuole, che sono dischi aperti, con $gU = U$ per $g \in \Gamma_p$ e $gU \cap U = \varnothing$ per gli altri $g \in \Gamma$.
:::

::: proof
Sia $K$ un compatto, con $|z| \leq R$ e $\operatorname{Im} z \geq \varepsilon > 0$ su $K$. Sia $M$ una matrice con $z \in K$ e $Mz \in K$. Per l'@eq:fuch-imaginary-part si ha $|cz + d|^2 \leq R/\varepsilon$, e $|az + b| = |Mz| \, |cz + d|$ è anche limitato. Le parti immaginarie $c \operatorname{Im} z$ e $a \operatorname{Im} z$ sono limitate, quindi lo sono $a$ e $c$, e poi $b$ e $d$. Quindi tutte queste $M$ stanno in un insieme limitato di $\mathbb{R}^4$.

Sia $\Gamma$ discreto e supponi che infiniti $g$ soddisfino $gK \cap K \neq \varnothing$. Le loro matrici hanno una successione convergente $M_n \to M$ con $\pm M_n$ distinti, e $\det M = 1$. Quindi $M_n^{-1} M_{n+1} \to I$, e questi elementi non sono $1$. Contraddizione.

Sia $\Gamma$ un gruppo che soddisfa la condizione sui compatti. Se $\Gamma$ non è discreto, ci sono infiniti $g_n \in \Gamma$ distinti con matrici $M_n \to I$. Allora $g_n i \to i$. Quindi $g_n K$ incontra $K$ per un disco chiuso $K$ attorno a $i$ e per tutti gli $n$ abbastanza grandi, il che è una contraddizione.

1. Con $K = \{ p \}$ si vede che $\Gamma_p$ è finito. In una coordinata di disco $w$ in $p$ è un gruppo finito di rotazioni $w \mapsto \zeta w$. Se ha $m$ elementi, i numeri $\zeta$ sono le $m$-esime radici dell'unità.
2. Sia $K$ un disco iperbolico chiuso attorno a $p$. Solo un numero finito di $g \notin \Gamma_p$ soddisfa $gK \cap K \neq \varnothing$. Prendi un raggio $r$ minore di quello di $K$ con $2r < d(p, gp)$ per questi $g$. Il disco aperto $U$ con questo raggio soddisfa $gU \cap U = \varnothing$ per ogni $g \notin \Gamma_p$, e $\Gamma_p$ lo lascia invariante.
:::

::: lean thm:fuch-discrete
:::

Quindi i punti ellittici non hanno punti di accumulazione in $H$, e ogni orbita è un insieme chiuso senza punti di accumulazione in $H$. All'infinito le orbite possono accumularsi. Se $\Gamma$ non ha elementi ellittici, allora la parte 2 dice che $\Gamma$ agisce come azione di rivestimento (@def:covr-action). Viceversa, sia $\Gamma$ un gruppo che agisce su $H$ come azione di rivestimento, e sia $V$ un intorno di $i$ le cui immagini sono disgiunte. Se $\Gamma$ non fosse discreto, allora $g_n i \in V$ per qualche $g_n \neq 1$. Quindi per il @thm:unfm-quotients ogni superficie di Riemann iperbolica è un quoziente $H/\Gamma$ per un gruppo fuchsiano senza elementi ellittici. La Sezione 10.6 mostra che ogni quoziente di questo tipo è una superficie di Riemann.

## Esempi

::: example ex:fuch-modular-groups (Il gruppo modulare e i suoi sottogruppi)
Le matrici a elementi interi formano un sottoinsieme discreto di $\mathbb{R}^4$. Quindi l'immagine $\Gamma(1) = \operatorname{PSL}(2, \mathbb{Z})$ del gruppo modulare è fuchsiana, e lo è ogni suo sottogruppo. Per $N \geq 1$ sia
$$ \Gamma_0(N) = \{ M \in \operatorname{SL}_2(\mathbb{Z}) : c \equiv 0 \bmod N \} , \qquad \Gamma(N) = \{ M \in \operatorname{SL}_2(\mathbb{Z}) : M \equiv I \bmod N \} . $$
Questi sono gruppi di matrici. Quando agiscono su $H$ usiamo gli stessi nomi per le loro immagini in $\operatorname{PSL}(2, \mathbb{Z})$. Questo conta per l'indice. La matrice $- I$ sta in $\Gamma_0(N)$, quindi l'indice di $\Gamma_0(N)$ è lo stesso per matrici e per applicazioni. Ma $- I \notin \Gamma(N)$ per $N \geq 3$, quindi l'indice per le applicazioni è la metà di quello per le matrici. Per un primo $p$ il gruppo $\operatorname{SL}_2(\mathbb{F}_p)$ ha $p (p^2 - 1)$ elementi. È generato da $\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$ e $\begin{pmatrix} 1 & 0 \\ t & 1 \end{pmatrix}$, quindi la riduzione $\operatorname{SL}_2(\mathbb{Z}) \to \operatorname{SL}_2(\mathbb{F}_p)$ è suriettiva. Quindi $\Gamma(p)$ ha indice $\frac{p(p^2 - 1)}{2}$ in $\operatorname{PSL}(2, \mathbb{Z})$ per $p \geq 3$, e
$$ \operatorname{PSL}(2, \mathbb{Z}) / \Gamma(7) \cong \operatorname{PSL}(2, \mathbb{F}_7) $$ {#eq:fuch-level-seven}
ha $168$ elementi. Per la @prop:fuch-trace-types un elemento ellittico di $\operatorname{PSL}(2, \mathbb{Z})$ ha traccia $0$ o $\pm 1$. Una matrice $M \equiv \pm I \bmod 7$ ha traccia $\pm 2 \bmod 7$. Quindi $\Gamma(7)$ non ha elementi ellittici.
:::

Il gruppo dell'ottagono della Sezione 10.1 è un secondo esempio. Che è discreto seguirà dalla tassellazione. In generale è difficile vedere da generatori se un gruppo è discreto. Per esempio, una rotazione di un angolo che non è multiplo razionale di $2\pi$ genera un gruppo che non è discreto.

::: check chk:fuch-groups
1. Di che tipo è $z \mapsto \frac{2z + 1}{z + 1}$? Trova i suoi punti fissi.
2. Per quali $\lambda > 0$ le applicazioni $z \mapsto z + 1$ e $z \mapsto \lambda z$ generano un gruppo fuchsiano?
3. Dimostra che il gruppo abeliano $\{ z \mapsto z + b : b \in \mathbb{Q} \}$ non è fuchsiano.
:::
