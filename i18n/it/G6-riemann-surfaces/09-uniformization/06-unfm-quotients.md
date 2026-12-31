---
title: Quozienti dei tre modelli
source: content/G6-riemann-surfaces/09-uniformization/06-unfm-quotients.md
source_hash: "6fb8fc97"
translator: agent
reviewed_by: ""
---

Ogni superficie di Riemann ha un rivestimento semplicemente connesso, e questo è uno dei tre modelli. Quindi ogni superficie di Riemann è un quoziente di $\mathbb{P}^1$, $\mathbb{C}$ o $\mathbb{D}$ per un gruppo di automorfismi.

## Il rivestimento con un modello

::: lemma lem:unfm-cover (Rivestimenti di superfici di Riemann) {lean="none: Mathlib has covering maps but does not lift a complex manifold structure along them"}
Sia $X$ una superficie di Riemann e $\pi \colon Y \to X$ un'applicazione di rivestimento con $Y$ connesso. Allora $Y$ ha esattamente una struttura complessa per cui $\pi$ è olomorfa. Con essa $Y$ è una superficie di Riemann, $\pi$ è localmente biolomorfa, e ogni sollevamento continuo a $Y$ di un'applicazione olomorfa in $X$ è olomorfo.
:::

::: proof
Siano $U_1, U_2, \dots$ una quantità numerabile di dischi di carta uniformemente rivestiti che ricoprono $X$, con carte $z_n$. Su ogni foglio $V$ sopra $U_n$ prendi la carta $z_n \circ \pi$. Un cambio di carte è localmente $z_m \circ z_n^{-1}$, quindi è olomorfo. Le ultime due affermazioni seguono, poiché $\pi$ è localmente l'identità in queste carte. La struttura è unica: se $\pi$ è olomorfa per qualche struttura, allora è localmente iniettiva, quindi le applicazioni $z_n \circ \pi$ sono carte di questa struttura.

Due punti di $Y$ con immagini diverse hanno intorni disgiunti, poiché $X$ è di Hausdorff, e due punti con la stessa immagine appartengono a fogli disgiunti. Resta da trovare una base numerabile. Ogni foglio ne ha una, quindi basta mostrare che i fogli sono in quantità numerabile. Un dato foglio $V$ incontra al più una quantità numerabile di fogli sopra $U_m$, poiché tagliano da $V$ insiemi aperti disgiunti. Quindi i fogli che si possono raggiungere da un foglio con una catena finita in cui ogni foglio incontra il successivo sono una quantità numerabile. La loro unione è aperta, e aperta è anche l'unione degli altri fogli. Poiché $Y$ è connesso, non ce ne sono altri.
:::

::: theorem thm:unfm-quotients (Superfici di Riemann come quozienti) {lean="none: the proof uses the uniformization theorem and the lifted structure on a covering, which Mathlib does not have"}
Sia $X$ una superficie di Riemann.
1. Esiste un'applicazione di rivestimento olomorfa $\pi \colon M \to X$, dove $M$ è uno tra $\mathbb{P}^1$, $\mathbb{C}$ e $\mathbb{D}$. Il modello $M$ è determinato da $X$.
2. Sia $\Gamma$ il gruppo degli automorfismi $g$ di $M$ tali che $\pi \circ g = \pi$. Agisce come azione di rivestimento, quindi nessun $g \neq 1$ in $\Gamma$ ha un punto fisso. L'applicazione $\pi$ induce un omeomorfismo $M/\Gamma \to X$, e $\Gamma \cong \pi_1(X)$.
3. Sia $\pi' \colon M' \to X'$ e $\Gamma'$ relativi a una seconda superficie di Riemann $X'$. Allora $X$ e $X'$ sono biolomorfe se e solo se $M = M'$ e $\Gamma' = g \Gamma g^{-1}$ per qualche $g \in \operatorname{Aut}(M)$.
:::

::: proof
1. Una superficie è localmente un disco, quindi $X$ ha un rivestimento semplicemente connesso (@thm:covr-universal). Per il @lem:unfm-cover è una superficie di Riemann semplicemente connessa, e per il @thm:unfm-uniformization è biolomorfa a un modello. Per il @thm:covr-universal due rivestimenti semplicemente connessi qualsiasi di $X$ sono isomorfi. L'isomorfismo è un sollevamento, quindi è biolomorfo per il @lem:unfm-cover. Quindi $M$ è determinato.
2. Una trasformazione di rivestimento è un sollevamento di $\pi$, quindi è olomorfa, e $\Gamma$ è il gruppo delle trasformazioni di rivestimento. Quindi $\Gamma \cong \pi_1(X)$ per il @thm:covr-deck-group. Sia $\pi(y) = \pi(y')$. Per il @cor:covr-simply-connected-lift esiste un sollevamento $g \colon M \to M$ di $\pi$ tale che $g(y) = y'$. Il sollevamento che manda $y' \mapsto y$ è il suo inverso per la @prop:covr-unique-lift. Quindi $\Gamma$ agisce transitivamente su ogni fibra. L'applicazione di rivestimento $\pi$ è aperta e suriettiva, quindi induce un omeomorfismo $M/\Gamma \to X$. Sia $V$ un foglio connesso sopra un insieme uniformemente rivestito. Se $gV$ incontra $V$, allora $g$ fissa un punto di $V$, poiché $\pi$ è iniettiva su $V$, e $g = 1$ per la @prop:covr-unique-lift. Quindi l'azione è un'azione di rivestimento.
3. Sia $F \colon X \to X'$ biolomorfa. Per il @cor:covr-simply-connected-lift le applicazioni $F \circ \pi$ e $F^{-1} \circ \pi'$ hanno sollevamenti $g \colon M \to M'$ e $g' \colon M' \to M$ che sono uno l'inverso dell'altro, se i punti base scelti si corrispondono. Sono olomorfi. Quindi $M = M'$, e $g$ è un automorfismo con $\pi' \circ g = F \circ \pi$. Quindi $g \Gamma g^{-1} = \Gamma'$. Viceversa, se $g \Gamma g^{-1} = \Gamma'$, allora $g$ manda le orbite di $\Gamma$ sulle orbite di $\Gamma'$. Quindi induce una biiezione $X \to X'$, e in fogli locali questa applicazione è $\pi' \circ g \circ \pi^{-1}$, che è olomorfa, e olomorfa è anche la sua inversa.
:::

::: definition def:unfm-hyperbolic-surface (Superficie di Riemann iperbolica)
Una **superficie di Riemann iperbolica** è una superficie di Riemann il cui rivestimento semplicemente connesso è biolomorfo a $\mathbb{D}$.
:::

::: lean def:unfm-hyperbolic-surface
:::

## L'elenco

::: proposition prop:unfm-list (L'elenco delle superfici di Riemann) {lean="none: the proof uses that each Riemann surface is a quotient of its universal cover, which rests on the uniformization theorem that Mathlib does not have"}
Sia $X$ una superficie di Riemann.
1. Se $X$ non è iperbolica, allora è biolomorfa a $\mathbb{P}^1$, a $\mathbb{C}$, a $\mathbb{C} \setminus \{ 0 \}$ o a un toro $\mathbb{C}/\Lambda$.
2. Se $X$ è iperbolica e $\pi_1(X)$ è abeliano, allora $\pi_1(X)$ è banale o ciclico infinito.
3. Se $X$ è compatta di genere $g$, allora $X \cong \mathbb{P}^1$ per $g = 0$, $X$ è un toro $\mathbb{C}/\Lambda$ per $g = 1$, e $X$ è iperbolica per $g \geq 2$.
4. La superficie $\mathbb{C} \setminus \{ 0, 1 \}$ è iperbolica.
:::

::: proof
Usiamo $\pi \colon M \to X$ e $\Gamma$ del @thm:unfm-quotients.

1. Se $M = \mathbb{P}^1$, allora $\Gamma$ è banale per la @prop:unfm-models, e $X \cong \mathbb{P}^1$. Sia $M = \mathbb{C}$. Per la stessa proposizione $\Gamma$ è formato da traslazioni $z \mapsto z + b$. I numeri $b$ formano un sottogruppo di $\mathbb{C}$. Poiché $\Gamma$ agisce come azione di rivestimento, non esiste nessun $b \neq 0$ vicino a $0$, quindi il sottogruppo è discreto. È $\{ 0 \}$, un gruppo $\mathbb{Z} b$, o un reticolo $\Lambda$ (@exr:ell-period-group). Nel primo caso $X \cong \mathbb{C}$. Nel secondo caso $z \mapsto e^{2 \pi i z / b}$ dà $X \cong \mathbb{C} \setminus \{ 0 \}$, come nell'@ex:rsurf-cylinder. Nel terzo caso $X \cong \mathbb{C}/\Lambda$.
2. Prendi $H$ al posto di $\mathbb{D}$. Per la @prop:conf-half-plane-automorphisms gli elementi di $\Gamma$ sono $T(z) = \frac{az + b}{cz + d}$ con coefficienti reali e $ad - bc = 1$. Sia $T \in \Gamma$, $T \neq 1$. Un punto fisso soddisfa $c z^2 + (d - a) z - b = 0$. Questa equazione non ha soluzione in $H$, quindi non ha due soluzioni coniugate. Quindi $T$ ha uno o due punti fissi su $\mathbb{R} \cup \{ \infty \}$ e nessuno altrove. Dopo una coniugazione in $\operatorname{Aut}(H)$ sono $\infty$, oppure $0$ e $\infty$. Ogni $S \in \Gamma$ commuta con $T$, quindi permuta i punti fissi di $T$.

Se $T$ fissa solo $\infty$, allora $T(z) = z + b$ con $b \neq 0$ reale, e $S(z) = \lambda z + \mu$ con $\lambda > 0$. Da $ST = TS$ ottieni $\lambda b = b$, quindi $S$ è una traslazione reale. Se $T$ fissa $0$ e $\infty$, allora $T(z) = \kappa z$ con $\kappa > 0$ e $\kappa \neq 1$. Se $S$ scambiasse $0$ e $\infty$, sarebbe $- \mu / z$ con $\mu > 0$ e fisserebbe $i \sqrt{\mu}$. Quindi $S(z) = \mu z$ con $\mu > 0$. In tutti e due i casi $\Gamma$ è isomorfo a un sottogruppo di $\mathbb{R}$, con $\mu \mapsto \log \mu$ nel secondo caso. È discreto, poiché $\Gamma$ agisce come azione di rivestimento. Quindi è $\mathbb{Z} b$ (@exr:ell-period-group).
3. Se $g = 0$, allora $X$ è omeomorfa a $S^2$, quindi è semplicemente connessa e compatta, e $X \cong \mathbb{P}^1$ per il @thm:unfm-uniformization. Se $g = 1$, allora $\pi_1(X) \cong \mathbb{Z}^2$ (@prop:svk-surfaces). Per la parte 2, $X$ non è iperbolica, e nell'elenco della parte 1 solo un toro ha questo gruppo. Se $g \geq 2$, allora $\pi_1(X)$ non è abeliano (@exr:svk-genus-onto-free), ma tutte le superfici della parte 1 hanno gruppi abeliani.
4. Il gruppo $\pi_1(\mathbb{C} \setminus \{ 0, 1 \})$ è libero su due generatori (@ex:svk-figure-eight), quindi non è abeliano. Procedi come nella parte 3.
:::

Quindi la maggior parte delle superfici di Riemann è iperbolica. La @fig:unfm-quotient-list mostra l'elenco.

::: figure fig:unfm-quotient-list {fig=g6-unfm-quotient-list width=1.0}
Superfici di Riemann secondo il loro rivestimento semplicemente connesso. Riga superiore: la sfera ricopre solo se stessa. Riga centrale: il piano ricopre se stesso, il piano privato di un punto e i tori. Riga inferiore: il disco ricopre se stesso, le corone, e tra molte altre il piano privato di due punti e ogni superficie compatta di genere $g \geq 2$. È disegnato il genere $2$.
:::

::: example ex:unfm-running (Le superfici guida nell'elenco)
La sfera $\mathbb{P}^1$ è il proprio rivestimento, e un toro $\mathbb{C}/\Lambda$ è ricoperto da $\mathbb{C}$. La superficie di $y^2 = x^5 - 1$ ha genere $2$ e la quartica di Klein ha genere $3$ (@prop:brc-klein-automorphisms), quindi tutte e due sono $\mathbb{D}/\Gamma$. La curva di Fermat di grado $d$ ha genere $\frac{(d - 1)(d - 2)}{2}$ (@prop:brc-plane-curve-genus). Quindi è $\mathbb{P}^1$ per $d = 1$ e $d = 2$, un toro per $d = 3$, e iperbolica per $d \geq 4$. Il teorema dice che esiste un gruppo $\Gamma$. Non dà i generatori. Il Capitolo 10 trova questi gruppi a partire da tassellazioni del disco.
:::

::: example ex:unfm-rings (Corone circolari)
Per $\lambda > 1$ sia $\Gamma$ il gruppo delle applicazioni $z \mapsto \lambda^n z$ di $H$. Sia $\log$ il ramo su $H$ con $0 < \operatorname{Im} \log z < \pi$, e poni
$$ w = \exp \Big( \! - \frac{2 \pi i}{\log \lambda} \log z \Big) , \qquad |w| = \exp \Big( \frac{2 \pi \arg z}{\log \lambda} \Big) . $$ {#eq:unfm-ring}
Due punti hanno lo stesso $w$ esattamente quando i loro logaritmi differiscono di un multiplo di $\log \lambda$, cioè quando appartengono alla stessa orbita. Quindi $H/\Gamma$ è la corona $1 < |w| < R$ con $R = e^{2 \pi^2 / \log \lambda}$. Gruppi coniugati hanno generatori con la stessa traccia a meno di segno, $\sqrt{\lambda} + 1/\sqrt{\lambda}$, quindi $\lambda$ è determinato da $\Gamma$. Per la parte 3 del @thm:unfm-quotients, corone con $R$ diversi non sono biolomorfe. Il gruppo delle applicazioni $z \mapsto z + n$ dà $w = e^{2 \pi i z}$ e il disco privato di un punto $0 < |w| < 1$.
:::

::: check chk:unfm-quotients
1. Quale modello ricopre $\mathbb{C}$ privato di tre punti? Quale ricopre un toro privato di un punto?
2. Perché non esiste una superficie di Riemann con $\pi_1(X) \cong \mathbb{Z}/2$?
3. Trova $\lambda$ per la corona $1 < |w| < 2$.
:::
