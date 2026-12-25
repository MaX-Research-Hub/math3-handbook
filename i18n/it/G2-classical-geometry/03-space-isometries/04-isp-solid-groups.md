---
title: I gruppi dei solidi
source: content/G2-classical-geometry/03-space-isometries/04-isp-solid-groups.md
source_hash: "b1179f43"
translator: agent
reviewed_by: ""
---

Un cubo si può rimettere nella sua scatola in $24$ modi. In questa sezione troviamo le rotazioni che mandano ogni solido platonico in sé, le contiamo e identifichiamo i gruppi. Sono il gruppo alternato $A_4$, il gruppo simmetrico $S_4$ e il gruppo alternato $A_5$ del Capitolo 3.

Sia $P$ un poliedro convesso. Il suo gruppo di simmetrie $\operatorname{Sym}(P)$ è il gruppo delle isometrie $g$ con $g(P) = P$, come nella @def:grp-symmetry, e il suo gruppo di rotazioni $\operatorname{Rot}(P)$ è il sottogruppo di quelle dirette. Una simmetria manda i vertici nei vertici, poiché i vertici sono i punti di $P$ che non stanno fra altri due punti di $P$. Quindi fissa il baricentro dei vertici. Per i modelli del @thm:isp-five-solids questo baricentro è $0$, quindi ogni simmetria è una matrice in $O(3)$ e ogni rotazione è una matrice in $SO(3)$.

::: lemma lem:isp-conjugate (Rotazioni coniugate) {lean="none: this library has not stated it yet"}
Se $g$ sta in $SO(3)$, allora $g R_{\mathbf{u}, \theta} g^{-1} = R_{g\mathbf{u}, \theta}$.
:::

::: proof
L'applicazione $g$ manda la base $\mathbf{v}, \mathbf{w}, \mathbf{u}$ nella base ortonormale $g\mathbf{v}, g\mathbf{w}, g\mathbf{u}$, e $g\mathbf{v} \times g\mathbf{w} = g\mathbf{u}$ poiché $\det g = 1$. La matrice di $g R_{\mathbf{u}, \theta} g^{-1}$ nella nuova base è la matrice di $R_{\mathbf{u}, \theta}$ nella vecchia.
:::

Quindi rotazioni coniugate hanno lo stesso angolo, e le coniugate di una rotazione sono le rotazioni dello stesso angolo attorno alle immagini del suo asse.

## Contare con gli spigoli orientati

Uno spigolo orientato di $P$ è uno spigolo con una scelta del primo estremo. Un poliedro con $E$ spigoli ha $2E$ spigoli orientati, e una rotazione di $P$ manda spigoli orientati in spigoli orientati.

::: proposition prop:isp-order (L'ordine di un gruppo di rotazioni) {lean="none: the statement uses the edges of a convex polyhedron, which this library has not defined yet"}
Sia $P$ un poliedro convesso con $E$ spigoli e con $0$ al suo interno. Se un gruppo $G$ di rotazioni di $P$ manda ogni spigolo orientato in ogni altro, allora $G = \operatorname{Rot}(P)$ e $|G| = 2E$.
:::

::: proof
Sia $g$ in $\operatorname{Rot}(P)$ un elemento che fissa lo spigolo orientato da $v$ a $w$. Allora $g$ fissa $v$ e $w$. La retta per $v$ e $w$ non passa per il punto interno $0$, quindi $v$ e $w$ sono linearmente indipendenti. Una rotazione $g \ne I$ fissa solo i vettori sul suo asse, per il @thm:isp-euler, quindi $g = I$. Perciò lo stabilizzatore di uno spigolo orientato in $\operatorname{Rot}(P)$ è banale e, per il @thm:act-orbit-stabilizer, ogni orbita ha $|\operatorname{Rot}(P)|$ elementi. L'orbita sotto $G$ contiene tutti gli $2E$ spigoli orientati, quindi $2E \le |G| \le |\operatorname{Rot}(P)| = 2E$.
:::

Un gruppo $G$ di rotazioni di $P$ manda ogni spigolo orientato in ogni altro quando ha due proprietà. La prima: manda ogni vertice in ogni altro vertice. La seconda: per un vertice $v$ con $q$ spigoli, contiene una rotazione attorno all'asse per $v$ che permuta in un ciclo i $q$ spigoli in $v$. Per mandare lo spigolo orientato $(v, w)$ in $(v', w')$, manda $v$ in $v'$, poi ruota attorno a $v'$ finché l'immagine di $w$ è $w'$.

::: proposition prop:isp-dual-group (Un solido e il suo duale) {lean="none: the statement uses regular polyhedra, which this library has not defined yet"}
Sia $P$ un poliedro regolare con centro $0$ e duale $P^*$. Una rotazione di $P$ è una rotazione di $P^*$. Se un gruppo $G$ di rotazioni di $P$ manda ogni spigolo orientato di $P$ in ogni altro, allora $G$ fa lo stesso per $P^*$, e $\operatorname{Rot}(P) = \operatorname{Rot}(P^*)$.
:::

::: proof
Una rotazione $g$ di $P$ manda facce in facce e conserva le lunghezze, quindi manda il centro di una faccia nel centro della faccia immagine. Permuta quindi i vertici di $P^*$, e $g(P^*) = P^*$. Uno spigolo di $P^*$ unisce i centri delle due facce di $P$ che si incontrano in uno spigolo $e$ di $P$. Guardiamo $P$ da fuori lungo uno spigolo orientato $(v, w)$ di $P$, e sia $f$ la faccia a sinistra. L'applicazione $(v, w) \mapsto$ (lo spigolo di $P^*$ che attraversa $e$, orientato dal centro di $f$) è una biiezione dagli spigoli orientati di $P$ a quelli di $P^*$. Una rotazione conserva sinistra e destra, quindi questa biiezione commuta con $G$, e $G$ manda ogni spigolo orientato di $P^*$ in ogni altro. Ora la @prop:isp-order dà $\operatorname{Rot}(P) = G = \operatorname{Rot}(P^*)$.
:::

## Il gruppo tetraedrico

::: theorem thm:isp-tetrahedral (Le rotazioni del tetraedro) {lean="none: the statement uses the rotation group of a polyhedron, which this library has not defined yet"}
Il gruppo di rotazioni del tetraedro ha $12$ elementi ed è isomorfo ad $A_4$. È il **gruppo tetraedrico** $\mathcal{T}$.
:::

::: proof
Siano $v_1 = (1, 1, 1)$, $v_2 = (1, -1, -1)$, $v_3 = (-1, 1, -1)$, $v_4 = (-1, -1, 1)$. La matrice ciclica $C$ dell'@ex:isp-cyclic fissa $v_1$ e manda $v_2 \mapsto v_3 \mapsto v_4 \mapsto v_2$, quindi permuta ciclicamente i tre spigoli in $v_1$. I mezzi giri $\operatorname{diag}(1, -1, -1)$, $\operatorname{diag}(-1, 1, -1)$ e $\operatorname{diag}(-1, -1, 1)$ mandano $v_1$ rispettivamente in $v_2$, $v_3$ e $v_4$, e mandano in sé l'insieme dei quattro vertici. Per l'osservazione dopo la @prop:isp-order, il gruppo $\mathcal{T}$ generato da queste rotazioni manda ogni spigolo orientato in ogni altro, quindi $|\mathcal{T}| = 2 \cdot 6 = 12$ e $\mathcal{T}$ è tutto il gruppo delle rotazioni.

Il gruppo $\mathcal{T}$ agisce sui quattro vertici. Una rotazione che fissa tutti e quattro fissa tre vettori linearmente indipendenti, quindi è $I$. Quindi l'azione dà un omomorfismo iniettivo $\mathcal{T} \to S_4$, e la sua immagine è un sottogruppo di ordine $12$. Per il @lem:cls-s4-twelve l'immagine è $A_4$.
:::

La @fig:isp-tetrahedron-axes mostra gli assi. Le $12$ rotazioni sono l'identità, le rotazioni di $\pm 2\pi/3$ attorno alle quattro rette per un vertice e il centro della faccia opposta, e tre mezzi giri. Gli assi dei mezzi giri sono le rette per i punti medi di spigoli opposti. Infatti $1 + 8 + 3 = 12$. In $A_4$ queste sono l'identità, gli otto $3$-cicli e i tre prodotti di due trasposizioni disgiunte.

::: figure fig:isp-tetrahedron-axes {fig=g2-isp-tetrahedron-axes width=0.9}
Gli assi del gruppo tetraedrico. (a) Un asse passante per un vertice e il centro della faccia opposta, rispetto al quale le rotazioni di $\pm 2\pi/3$ mandano il tetraedro in sé. (b) Un asse passante per i punti medi di due spigoli opposti, per un mezzo giro. Il tetraedro ha quattro assi del primo tipo e tre del secondo.
:::

## Il gruppo ottaedrico

::: theorem thm:isp-octahedral (Le rotazioni del cubo) {lean="none: the statement uses the rotation group of a polyhedron, which this library has not defined yet"}
Il gruppo di rotazioni del cubo ha $24$ elementi ed è isomorfo a $S_4$. È anche il gruppo di rotazioni dell'ottaedro. È il **gruppo ottaedrico** $\mathcal{O}$.
:::

::: proof
Le rotazioni di $\pi/2$ attorno ai tre assi coordinati mandano il cubo $(\pm 1, \pm 1, \pm 1)$ in sé e mandano ogni vertice in ogni altro vertice. La matrice $C$ fissa $(1, 1, 1)$ e permuta in un ciclo i tre spigoli in quel vertice. Quindi per la @prop:isp-order il gruppo di rotazioni ha $2 \cdot 12 = 24$ elementi, e per la @prop:isp-dual-group è anche il gruppo di rotazioni dell'ottaedro.

Il cubo ha quattro diagonali, le rette per $0$ e $v_1$, $v_2$, $v_3$, $v_4$ della dimostrazione precedente. Una rotazione del cubo le permuta, e questo dà un omomorfismo $\mathcal{O} \to S_4$. Sia $g$ nel suo nucleo. Allora $g v_i = \varepsilon_i v_i$ con segni $\varepsilon_i = \pm 1$. Poiché $v_1 + v_2 + v_3 + v_4 = 0$, si ha $v_4 = -(v_1 + v_2 + v_3)$. Applichiamo $g$:
$$-\varepsilon_4 (v_1 + v_2 + v_3) = \varepsilon_4 v_4 = g v_4 = -(\varepsilon_1 v_1 + \varepsilon_2 v_2 + \varepsilon_3 v_3).$$
I vettori $v_1, v_2, v_3$ sono linearmente indipendenti, quindi tutti e quattro i segni sono uguali e $g = \pm I$. Poiché $\det(-I) = -1$, si ha $g = I$. L'omomorfismo è iniettivo, e $|\mathcal{O}| = 24 = |S_4|$, quindi è un isomorfismo.
:::

Le $24$ rotazioni sono l'identità e $9$ rotazioni di $\pi/2$, $\pi$ o $3\pi/2$ attorno alle tre rette per i centri delle facce opposte. Le altre sono $8$ rotazioni di $\pm 2\pi/3$ attorno alle quattro diagonali e $6$ rotazioni di $180°$ attorno alle rette per i punti medi di spigoli opposti. La @fig:isp-cube-diagonals mostra come un quarto di giro muove le diagonali. In $S_4$ il quarto di giro è un ciclo di lunghezza $4$.

::: figure fig:isp-cube-diagonals {fig=g2-isp-cube-diagonals width=0.9}
Le quattro diagonali del cubo, la diagonale passante per $v_i$ contrassegnata con $i$. (a) Il cubo. (b) Dopo un quarto di giro attorno all'asse verticale, le diagonali si spostano secondo il $4$-ciclo $(1\,2\,4\,3)$.
:::

## Il gruppo icosaedrico

Il dodecaedro del @thm:isp-five-solids contiene il cubo $(\pm 1, \pm 1, \pm 1)$, poiché questi otto punti sono fra i suoi vertici. Ogni spigolo di questo cubo è una diagonale di una faccia pentagonale. La @fig:isp-icosahedron-cubes mostra i cinque cubi che troviamo così.

::: theorem thm:isp-icosahedral (Le rotazioni dell'icosaedro) {lean="none: the statement uses the rotation group of a polyhedron, which this library has not defined yet"}
Il gruppo di rotazioni dell'icosaedro ha $60$ elementi ed è isomorfo ad $A_5$. È anche il gruppo di rotazioni del dodecaedro. È il **gruppo icosaedrico** $\mathcal{I}$.
:::

::: proof
La matrice $C$ e i tre mezzi giri $\operatorname{diag}(\pm 1, \pm 1, \pm 1)$ con due segni meno mandano icosaedro e dodecaedro in sé stessi. Portano il vertice $a = (0, 1, \varphi)$ dell'icosaedro in ciascuno dei dodici vertici. La rotazione di $2\pi/5$ attorno ad $a$ è
$$R = \frac{1}{2} \begin{pmatrix} \varphi^{-1} & -\varphi & 1 \\ \varphi & 1 & \varphi^{-1} \\ -1 & \varphi^{-1} & \varphi \end{pmatrix},$$
come conferma la @prop:isp-trace-angle: la sua traccia è $(\varphi^{-1} + 1 + \varphi)/2 = \varphi = 1 + 2\cos(2\pi/5)$. Manda entrambi i solidi in sé stessi e permuta in un ciclo i cinque vicini di $a$. Per la @prop:isp-order il gruppo delle rotazioni $\mathcal{I}$ dell'icosaedro ha $2 \cdot 30 = 60$ elementi e, per la @prop:isp-dual-group, è anche quello del dodecaedro.

I $60$ elementi sono l'identità, $24$ rotazioni di ordine $5$ attorno ai $6$ assi per vertici opposti e $20$ rotazioni di ordine $3$ attorno ai $10$ assi per i centri delle facce opposte. Le altre $15$ sono le rotazioni di $180°$ attorno agli assi per i punti medi di spigoli opposti. Il gruppo $\mathcal{I}$ manda ogni vertice, faccia e spigolo in ogni altro. Quindi per il @lem:isp-conjugate le classi di coniugio hanno dimensioni $1$, $12$, $12$, $20$ e $15$. Le rotazioni di $\pm 2\pi/5$ formano una classe, e quelle di $\pm 4\pi/5$ l'altra classe di $12$. Un sottogruppo normale $N$ è unione di classi, compresa quella di $I$, e $|N|$ divide $60$. Tra le somme di $1$ con alcuni dei numeri $12$, $12$, $15$, $20$, solo $1$ e $60$ dividono $60$. Quindi $\mathcal{I}$ è semplice.

Lo stabilizzatore del cubo $(\pm 1, \pm 1, \pm 1)$ in $\mathcal{I}$ contiene $\mathcal{T}$, generato da $C$ e dai mezzi giri. È un sottogruppo del gruppo delle rotazioni $\mathcal{O}$ del cubo. Non è tutto $\mathcal{O}$, poiché la rotazione di un quarto di giro $(x, y, z) \mapsto (-y, x, z)$ porta il vertice $(0, \varphi, \varphi^{-1})$ del dodecaedro in $(-\varphi, 0, \varphi^{-1})$, che non è un vertice. Quindi lo stabilizzatore è $\mathcal{T}$, di ordine $12$, e l'orbita del cubo contiene $60 / 12 = 5$ cubi. L'azione su di essi dà un omomorfismo $\mathcal{I} \to S_5$. Il suo nucleo è un sottogruppo normale, non tutto $\mathcal{I}$, quindi è banale poiché $\mathcal{I}$ è semplice. L'immagine ha ordine $60$ e indice $2$ in $S_5$, quindi è normale (@prop:hom-index-two), e per il @cor:alt-normal-sn è $A_5$.
:::

La dimostrazione dà una seconda dimostrazione che $A_5$ è semplice, oltre al @thm:alt-a5-simple. La geometria trova le dimensioni delle classi, e le dimensioni delle classi concludono il lavoro.

::: figure fig:isp-icosahedron-cubes {fig=g2-isp-icosahedron-cubes width=1}
I cinque cubi nel dodecaedro. Ogni pannello disegna il dodecaedro e uno dei suoi cinque cubi inscritti, i cui spigoli sono diagonali delle facce pentagonali. Ogni vertice del dodecaedro appartiene a due dei cubi.
:::

::: check chk:isp-solid-groups
1. Quante rotazioni mandano un ottaedro regolare in sé stesso, e quale gruppo è?
2. Una rotazione del tetraedro fissa un vertice e non è $I$. Qual è il suo ordine?
3. Perché il gruppo icosaedrico ha esattamente $15$ mezzi giri?
:::
