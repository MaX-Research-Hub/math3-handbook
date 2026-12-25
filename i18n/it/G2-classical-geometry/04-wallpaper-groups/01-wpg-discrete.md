---
title: Gruppi discreti di isometrie
source: content/G2-classical-geometry/04-wallpaper-groups/01-wpg-discrete.md
source_hash: "50957a0d"
translator: agent
reviewed_by: ""
---

Prendi un pavimento di piastrelle quadrate di lato $1$, colorate di nero e di bianco come una scacchiera. Le isometrie che mandano il pavimento su sé stesso, colori compresi, formano un gruppo. La traslazione di vettore $(1, 0)$ non c'è, perché sposta ogni piastrella nera su una bianca. La traslazione di vettore $(1, 1)$ c'è, e così il quarto di giro attorno al centro di una piastrella. Il gruppo è grande, ma non troppo grande: un punto del pavimento va solo in un numero finito di punti di ogni disco. In questa sezione diamo un nome alle parti di un gruppo di questo tipo.

Scriviamo ogni isometria come $g(x) = Ax + b$ con $A$ in $O(2)$, per il @thm:ipl-affine. La matrice $A$ è la [parte lineare]{.idx} di $g$. Per due isometrie la regola
$$g g'(x) = A(A'x + b') + b = AA'x + (Ab' + b)$$
mostra che la parte lineare di $gg'$ è $AA'$.

::: definition def:wpg-discrete (Gruppo discreto di isometrie)
Un sottogruppo $G$ di $E(2)$ è un **gruppo discreto di isometrie** se per ogni punto $P$ e ogni disco $D$, solo un numero finito dei punti $g(P)$ con $g \in G$ appartiene a $D$.
:::

::: lean def:wpg-discrete
:::

I gruppi finiti del @thm:ipl-leonardo sono discreti. Il gruppo della scacchiera è discreto. Sia $X$ una piastrella che contiene $P$. Ogni $g$ del gruppo manda $X$ su una piastrella, e solo un numero finito di piastrelle interseca un disco $D$. Al massimo otto isometrie mandano $X$ su una data piastrella: una simmetria del quadrato, poi un'applicazione fissa da una piastrella all'altra. Quindi solo un numero finito di punti $g(P)$ appartiene a $D$. Un controesempio è il gruppo di tutte le rotazioni attorno a $O$. Le immagini di $(1, 0)$ riempiono la circonferenza unitaria. Un altro controesempio è il gruppo generato da $\tau_{(1, 0)}$ e $\tau_{(\sqrt{2}, 0)}$: i numeri $m + n\sqrt{2}$ con $m, n$ in $\mathbb{Z}$ si avvicinano a $0$ quanto vogliamo. Quindi il disco di raggio $1$ attorno a $O$ contiene un numero infinito di immagini di $O$.

::: definition def:wpg-translation-subgroup (Sottogruppo delle traslazioni)
Sia $G$ un sottogruppo di $E(2)$. Il **sottogruppo delle traslazioni** di $G$ è l'insieme $T$ delle traslazioni in $G$. I vettori di queste traslazioni formano l'insieme $\Lambda = \{\mathbf{v} : \tau_{\mathbf{v}} \in G\}$.
:::

::: lean def:wpg-translation-subgroup
:::

Poiché $\tau_{\mathbf{v}} \tau_{\mathbf{w}} = \tau_{\mathbf{v} + \mathbf{w}}$, l'applicazione $\mathbf{v} \mapsto \tau_{\mathbf{v}}$ è un isomorfismo dal gruppo additivo $\Lambda$ su $T$. Per la scacchiera, $\Lambda$ è l'insieme delle coppie $(m, n)$ in $\mathbb{Z}^2$ con $m + n$ pari.

::: definition def:wpg-point-group (Gruppo puntuale)
Sia $G$ un sottogruppo di $E(2)$. Il **gruppo puntuale** di $G$ è l'insieme $G_0$ delle parti lineari degli elementi di $G$.
:::

::: lean def:wpg-point-group
:::

::: proposition prop:wpg-exact-sequence (Il gruppo puntuale è un quoziente)
Sia $G$ un sottogruppo di $E(2)$. L'applicazione $p \colon G \to O(2)$ che manda ogni elemento nella sua parte lineare è un omomorfismo. La sua immagine è $G_0$ e il suo nucleo è $T$. Quindi $T$ è un sottogruppo normale di $G$, $G_0$ è un sottogruppo di $O(2)$, e $G/T \cong G_0$.
:::

::: proof
La regola $p(gg') = AA' = p(g)p(g')$ qui sopra dice che $p$ è un omomorfismo. La sua immagine è $G_0$ per definizione. Un'isometria $x \mapsto Ax + b$ ha parte lineare $I$ esattamente quando è una traslazione, quindi il nucleo è $T$. Il nucleo di un omomorfismo è un sottogruppo normale, l'immagine è un sottogruppo, e il teorema dell'omomorfismo (@thm:hom-first-isomorphism) dà $G/T \cong G_0$.
:::

::: lean prop:wpg-exact-sequence
:::

Quindi $G$ è un'unione di classi laterali $gT$, una per ogni matrice $A$ in $G_0$. Ogni classe laterale è l'insieme di tutte le applicazioni $x \mapsto Ax + b + \mathbf{v}$ con $\mathbf{v}$ in $\Lambda$, per un $b$ fissato. Se $G_0$ è finito, allora $G$ è generato da $T$ e da un elemento per ogni matrice di $G_0$.

::: proposition prop:wpg-point-group-acts (Il gruppo puntuale conserva le traslazioni)
Sia $G$ un sottogruppo di $E(2)$. Se $A \in G_0$ e $\mathbf{v} \in \Lambda$, allora $A\mathbf{v} \in \Lambda$. Quindi ogni matrice di $G_0$ manda $\Lambda$ su $\Lambda$.
:::

::: proof
Sia $g$ in $G$ con parte lineare $A$. Per la @prop:ipl-conjugation, $g \tau_{\mathbf{v}} g^{-1} = \tau_{A\mathbf{v}}$, e questa è in $G$. Quindi $A\mathbf{v} \in \Lambda$. Allora $A \Lambda \subseteq \Lambda$ e $A^{-1}\Lambda \subseteq \Lambda$, poiché $A^{-1}$ è anch'essa in $G_0$, quindi $A\Lambda = \Lambda$.
:::

::: lean prop:wpg-point-group-acts
:::

Ora usiamo la condizione della @def:wpg-discrete. Le immagini di $O$ sotto $T$ sono i punti di $\Lambda$, quindi per un $G$ discreto ogni disco contiene solo un numero finito di vettori di $\Lambda$.

::: lemma lem:wpg-discrete-translations (Gruppi discreti di vettori) {lean="none: the proof is long and is left to a later pass"}
Sia $\Lambda$ un sottogruppo di $\mathbb{R}^2$ tale che ogni disco contenga solo un numero finito di punti di $\Lambda$. Allora vale esattamente una di queste condizioni:

1. $\Lambda = \{0\}$;
2. $\Lambda = \mathbb{Z}\mathbf{u}$ per un vettore $\mathbf{u} \ne 0$;
3. $\Lambda = \mathbb{Z}\mathbf{u} + \mathbb{Z}\mathbf{v}$ per due vettori linearmente indipendenti $\mathbf{u}$ e $\mathbf{v}$.
:::

::: proof
Sia $\Lambda \ne \{0\}$. Un disco attorno a $O$ che contiene un vettore non nullo di $\Lambda$ ne contiene solo un numero finito, quindi $\Lambda$ ha un vettore non nullo $\mathbf{u}$ di lunghezza minima.

Supponiamo prima che $\Lambda$ stia sulla retta $\mathbb{R}\mathbf{u}$. Sia $\mathbf{w} = t\mathbf{u}$ in $\Lambda$, e scriviamo $t = k + r$ con $k$ in $\mathbb{Z}$ e $0 \le r < 1$. Allora $r\mathbf{u} = \mathbf{w} - k\mathbf{u}$ è in $\Lambda$ ed è più corto di $\mathbf{u}$, quindi $r = 0$. Questo dà il caso 2.

Altrimenti, tra i vettori di $\Lambda$ che non stanno su $\mathbb{R}\mathbf{u}$, prendiamone uno, $\mathbf{v}$, di lunghezza minima. Allora $\lVert \mathbf{u} \rVert \le \lVert \mathbf{v} \rVert$. Sia $\mathbf{w}$ in $\Lambda$ e scriviamo $\mathbf{w} = s\mathbf{u} + t\mathbf{v}$. Siano $m$ e $n$ gli interi più vicini a $s$ e $t$, così che $a = s - m$ e $b = t - n$ soddisfino $|a|, |b| \le 1/2$. Il vettore $\mathbf{w}' = a\mathbf{u} + b\mathbf{v} = \mathbf{w} - m\mathbf{u} - n\mathbf{v}$ è in $\Lambda$. Se $b \ne 0$, allora $\mathbf{w}'$ non sta su $\mathbb{R}\mathbf{u}$, e
$$\lVert \mathbf{w}' \rVert \le |a| \lVert \mathbf{u} \rVert + |b| \lVert \mathbf{v} \rVert \le \lVert \mathbf{v} \rVert.$$
L'uguaglianza in tutti e due i passi richiede $|a| = |b| = 1/2$ e $a\mathbf{u}$, $b\mathbf{v}$ nella stessa direzione, il che è falso per $\mathbf{u}$ e $\mathbf{v}$ indipendenti. Quindi $\mathbf{w}'$ è più corto di $\mathbf{v}$, in contraddizione con la scelta di $\mathbf{v}$. Perciò $b = 0$, e allora $\lVert \mathbf{w}' \rVert \le \lVert \mathbf{u} \rVert / 2$ dà $a = 0$. Quindi $\mathbf{w} = m\mathbf{u} + n\mathbf{v}$, che è il caso 3. I tre casi si escludono a vicenda, poiché generano sottospazi di dimensione $0$, $1$ e $2$.
:::

Il lemma classifica i gruppi discreti in tre tipi. I gruppi con $\Lambda = \{0\}$ comprendono i gruppi finiti del @thm:ipl-leonardo; in effetti sono tutti finiti, ma non ci serve. I gruppi con $\Lambda = \mathbb{Z}\mathbf{u}$ sono i gruppi di simmetria dei fregi, nella @sec:wpg-frieze. I gruppi con due traslazioni indipendenti sono i gruppi di simmetria dei motivi da carta da parati, dalla @sec:wpg-lattices in poi.

::: example ex:wpg-chessboard (La scacchiera)
Troviamo $\Lambda$ e $G_0$ per la scacchiera, con le piastrelle $[m, m + 1] \times [n, n + 1]$, nere quando $m + n$ è pari. Una traslazione di vettore $(a, b)$ manda piastrelle su piastrelle solo se $a$ e $b$ sono interi, e conserva i colori esattamente quando $a + b$ è pari. Quindi $\Lambda = \mathbb{Z}(1, 1) + \mathbb{Z}(1, -1)$. Il quarto di giro attorno al centro $(1/2, 1/2)$ di una piastrella e la riflessione rispetto alla retta $x = 1/2$ conservano il pavimento e i colori. Le loro parti lineari $R_{\pi/2}$ e $S_{\pi/2}$ generano il gruppo diedrale $D_4$ del quadrato. Nessun'altra matrice può comparire, poiché una matrice di $G_0$ manda i vettori più corti $(\pm 1, \pm 1)$ di $\Lambda$ su sé stessi. Quindi $G_0 = D_4$.
:::

::: pitfall pit:wpg-point-group-not-subgroup
Il gruppo puntuale è un gruppo di matrici, e in generale non è un sottogruppo di $G$. Il secondo fregio della @fig:wpg-friezes ha una glissoriflessione, quindi il suo gruppo puntuale contiene una matrice di riflessione. Ma nessuna riflessione manda il motivo su sé stesso. Il gruppo puntuale registra le direzioni degli specchi e degli assi di glissoriflessione, non le loro posizioni.
:::

::: check chk:wpg-discrete
1. Il gruppo di tutte le traslazioni $\tau_{(t, 0)}$ con $t$ reale è discreto?
2. Un gruppo $G$ contiene $g(x) = -x + (1, 0)$ e $\tau_{(2, 0)}$. Trova $g \tau_{(2, 0)} g^{-1}$.
3. Per la scacchiera, il mezzo giro attorno al vertice $(0, 0)$ sta in $G$? La traslazione $\tau_{(2, 0)}$?
:::
