---
title: I gruppi cristallografici piani e i loro gruppi puntuali
source: content/G2-classical-geometry/04-wallpaper-groups/04-wpg-wallpaper.md
source_hash: "eb42cb8f"
translator: agent
reviewed_by: ""
---

Il motivo della @fig:wpg-opening si ripete in due direzioni indipendenti. Il suo gruppo è discreto, e le sue traslazioni hanno i vettori di un reticolo quadrato. Per la @prop:wpg-point-group-acts ogni matrice del suo gruppo puntuale manda questo reticolo in sé. In questa sezione usiamo questo fatto per trovare tutti i gruppi puntuali possibili.

::: definition def:wpg-wallpaper-group (Gruppo cristallografico piano)
Un **gruppo cristallografico piano** è un sottogruppo discreto $G$ di $E(2)$ il cui sottogruppo delle traslazioni contiene due traslazioni con vettori linearmente indipendenti.
:::

::: lean def:wpg-wallpaper-group
:::

Sia $G$ un gruppo cristallografico piano. L'orbita di $O$ rispetto a $T$ è l'insieme $\Lambda$, quindi ogni disco contiene solo un numero finito di vettori di $\Lambda$. Per il @lem:wpg-discrete-translations, $\Lambda$ è un reticolo piano, il reticolo di $G$. Il gruppo della scacchiera nell'@ex:wpg-chessboard è un gruppo cristallografico piano. Un gruppo di fregio non lo è, perché i suoi vettori stanno su una retta. I gruppi finiti del @thm:ipl-leonardo non sono nemmeno loro gruppi cristallografici piani.

::: theorem thm:wpg-ten-point-groups (I dieci gruppi puntuali) {lean="none: the proof is long and is left to a later pass"}
Sia $G$ un gruppo cristallografico piano con reticolo $\Lambda$.

1. Il gruppo puntuale $G_0$ è finito. È il gruppo ciclico $C_n$ oppure un gruppo diedrale $D_n$ di ordine $2n$, con $n \in \{1, 2, 3, 4, 6\}$.
2. Se $G_0$ ha una rotazione di ordine $3$ o $6$, allora $\Lambda$ è esagonale. Se $G_0$ ha una rotazione di ordine $4$, allora $\Lambda$ è quadrato. Se $G_0$ ha una riflessione, allora $\Lambda$ non è obliquo.
:::

::: proof
Per la @prop:wpg-point-group-acts, $G_0 \subseteq H(\Lambda)$, e per il @thm:wpg-five-lattices, $H(\Lambda)$ è uno tra $C_2$, $D_2$, $D_4$ e $D_6$. Quindi $G_0$ è un sottogruppo finito di $O(2)$. I suoi elementi sono isometrie che fissano $O$, quindi per il @thm:ipl-leonardo è ciclico, generato da una rotazione di un certo ordine $n$, oppure diedrale con $n$ rotazioni. Una rotazione in $G_0$ lascia invariato $\Lambda$, quindi per il @thm:wpg-crystallographic $n$ vale $1$, $2$, $3$, $4$ o $6$. Questo dimostra (1). Per (2), guardiamo la tabella del @thm:wpg-five-lattices. Solo $D_6$ ha rotazioni di ordine $3$ e $6$, solo $D_4$ ha una rotazione di ordine $4$, e $C_2$ non ha riflessioni.
:::

I dieci gruppi $C_1$, $C_2$, $C_3$, $C_4$, $C_6$, $D_1$, $D_2$, $D_3$, $D_4$ e $D_6$ sono i [gruppi puntuali cristallografici]{.idx} del piano. La @fig:wpg-point-groups mostra ciascuno di essi come gruppo di simmetria di una rosetta. Tutti e dieci compaiono. I gruppi generati da $T = \{\tau_{\mathbf{v}} : \mathbf{v} \in \Lambda\}$ e $G_0$, per un reticolo $\Lambda$ di un tipo adatto, hanno gruppo puntuale $G_0$. Ma gruppi cristallografici piani diversi possono avere lo stesso gruppo puntuale. I gruppi pm e pg della @sec:wpg-seventeen hanno entrambi gruppo puntuale $D_1$ e un reticolo rettangolare.

::: figure fig:wpg-point-groups {fig=g2-wpg-point-groups width=1}
I dieci gruppi puntuali, ciascuno come gruppo di una rosetta fatta di copie di un'unica bandiera. La riga superiore ha i gruppi ciclici $C_1$, $C_2$, $C_3$, $C_4$ e $C_6$. La riga inferiore ha i gruppi diedrali $D_1$, $D_2$, $D_3$, $D_4$ e $D_6$.
:::

I gruppi formati da $T$ e $G_0$ in questo modo sono i più semplici. Per essi, un punto è fissato da un elemento con ciascuna matrice di $G_0$.

::: definition def:wpg-symmorphic (Gruppo simmorfico)
Un gruppo cristallografico piano $G$ è **simmorfico** se esiste un punto $P$ tale che per ogni $A$ in $G_0$ un elemento di $G$ con parte lineare $A$ fissa $P$.
:::

::: lean def:wpg-symmorphic
:::

::: proposition prop:wpg-symmorphic-split (I gruppi simmorfici si spezzano)
Sia $G$ simmorfico, con il punto $P$ come nella definizione, e sia $G_P$ lo stabilizzatore di $P$. Allora $p$ manda $G_P$ isomorficamente su $G_0$, e $G$ è il prodotto semidiretto $T \rtimes G_P$.
:::

::: proof
Un'isometria che fissa $P$ e ha parte lineare $I$ è l'identità, quindi $p$ è iniettiva su $G_P$. È suriettiva su $G_0$ per definizione. Sia $g \in G$ e sia $h \in G_P$ con la stessa parte lineare. Allora $p(gh^{-1}) = I$, quindi $gh^{-1} \in T$ e $g \in T G_P$. Inoltre $T \cap G_P = \{1\}$, perché una traslazione con un punto fisso è l'identità, e $T$ è normale per la @prop:wpg-exact-sequence. Quindi $G = T \rtimes G_P$ per la @def:sdp-semidirect.
:::

::: lean prop:wpg-symmorphic-split
:::

::: example ex:wpg-symmorphic (Simmorfici e non simmorfici)
Il gruppo della scacchiera è simmorfico. Il centro $P$ di un quadrato è fissato dalle otto simmetrie di quel quadrato, una per ciascuna matrice di $D_4$. Ora sia $G$ generato da $\tau_{(1, 0)}$, $\tau_{(0, 1)}$ e dalla glissoriflessione $g(x, y) = (-x, y + 1/2)$. Il suo gruppo puntuale è $D_1 = \{I, S_{\pi/2}\}$, e il suo reticolo è $\mathbb{Z}^2$, perché $g^2 = \tau_{(0, 1)}$. Ogni elemento con matrice $S_{\pi/2}$ ha la forma $(x, y) \mapsto (-x + m, y + n + 1/2)$ con $m$ e $n$ interi. Sposta ogni punto verticalmente di $n + 1/2 \ne 0$, quindi non fissa alcun punto. Perciò $G$ non è simmorfico.
:::

Il gruppo di questo esempio è pg. Nella @sec:wpg-seventeen troviamo che esattamente quattro dei diciassette gruppi cristallografici piani non sono simmorfici: pg, pmg, pgg e p4g.

::: pitfall pit:wpg-symmorphic-mirror
Un gruppo con specchi può non essere simmorfico. Il gruppo p4g della @fig:wpg-opening ha specchi e quarti di giro, ma nessuno specchio passa per il centro di una rotazione di un quarto di giro. Quindi nessun punto è fissato da un elemento con matrice $R_{\pi/2}$ e da uno con una matrice di riflessione. Per dimostrare che un gruppo è simmorfico, trova un punto che funzioni per tutto $G_0$ insieme.
:::

::: check chk:wpg-wallpaper
1. Il gruppo puntuale di un gruppo cristallografico piano può avere $10$ elementi?
2. Il gruppo puntuale di un gruppo cristallografico piano è $C_4$. Qual è il tipo del suo reticolo?
3. Sia $G$ generato da $\tau_{(1, 0)}$, $\tau_{(0, 1)}$ e dal mezzo giro $x \mapsto -x$. È simmorfico?
:::
