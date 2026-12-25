---
title: La geometria come gruppo
source: content/G2-classical-geometry/12-erlangen/01-erl-program.md
source_hash: "1dbbec01"
translator: agent
reviewed_by: ""
---

Ogni capitolo di questo volume ha fissato un insieme di punti e un gruppo di applicazioni di quell'insieme. Poi i teoremi parlavano solo delle proprietà che le applicazioni conservano: le lunghezze nel Capitolo 2, i rapporti su una retta nel Capitolo 5, il birapporto nel Capitolo 9. Klein ha trasformato questa abitudine in una definizione.

::: definition def:erl-klein-geometry (Geometria di Klein)
Una **geometria di Klein** è una coppia $(X, G)$ formata da un insieme $X$ e un gruppo $G$ che agisce su $X$ (@def:act-action) in modo transitivo (@def:act-fixed-points). Gli elementi di $X$ sono i suoi punti e una figura è un sottoinsieme di $X$. Due figure $F$ e $F'$ sono congruenti quando $F' = g \cdot F$ per un certo $g$ in $G$.
:::

::: lean def:erl-klein-geometry
:::

Poiché $G$ è un gruppo, la congruenza è una relazione di equivalenza: l'identità dà $F = 1 \cdot F$, l'inverso rovescia $F' = g \cdot F$ e i prodotti concatenano due congruenze. Le classi sono le orbite di $G$ sull'insieme delle figure. Richiediamo che $G$ porti ogni punto in ogni punto, così che nessun punto sia speciale.

::: definition def:erl-invariant (Invariante)
Sia $(X, G)$ una geometria di Klein e sia $\mathcal{F}$ un insieme di figure, o di liste di punti, tale che $g \cdot F$ appartiene a $\mathcal{F}$ per ogni $F$ in $\mathcal{F}$ e ogni $g$ in $G$. Un **invariante** su $\mathcal{F}$ è un'applicazione $f$ da $\mathcal{F}$ a un certo insieme tale che $f(g \cdot F) = f(F)$ per ogni $g$ e ogni $F$. È un **invariante completo** quando $f(F) = f(F')$ implica che $F$ e $F'$ sono congruenti. Una proprietà delle figure è invariante quando l'applicazione su $\{\text{vero}, \text{falso}\}$ definita dalla proprietà è un invariante.
:::

::: lean def:erl-invariant
:::

Un invariante completo classifica le figure: è costante su ogni orbita e assume valori diversi su orbite diverse.

::: example ex:erl-triangles (Triangoli in quattro geometrie)
Sia $\mathcal{F}$ l'insieme delle terne $(A, B, C)$ di punti del piano che non sono allineati.

1. Per $\mathrm{E}(2)$, le tre lunghezze dei lati formano un invariante completo, per il @cor:ipl-triangles.
2. Per le similitudini della @def:ipl-similarity, i tre angoli formano un invariante completo: una similitudine con rapporto $|A'B'| / |AB|$ manda $ABC$ in un triangolo con i lati di $A'B'C'$ quando gli angoli coincidono.
3. Per il gruppo affine $\mathrm{AGL}_2(\mathbb{R})$ due triangoli qualsiasi sono congruenti, per il @thm:afg-maps-basis. Solo le applicazioni costanti sono invarianti su $\mathcal{F}$.
4. Per $\mathrm{PGL}_3(\mathbb{R})$ che agisce su $\mathbb{RP}^2$, sono congruenti anche due liste qualsiasi di quattro punti a tre a tre non allineati, per il @thm:pmap-frame.
:::

Più grande è il gruppo, meno invarianti ci sono. La tabella raccoglie le geometrie di questo volume. Ogni gruppo agisce in modo transitivo sul proprio insieme: per la sfera questo è il @thm:sph-isometries, e per $\mathbf{H}^2$ è il @lem:hyb-transitive.

| Geometria | Punti $X$ | Gruppo $G$ | Alcuni invarianti |
| --- | --- | --- | --- |
| euclidea | $\mathbb{R}^2$ | $\mathrm{E}(2)$ | distanza, angolo, area |
| delle similitudini | $\mathbb{R}^2$ | $\mathrm{Sim}(2)$ | angolo, rapporto di due distanze |
| affine | $\mathbb{R}^2$ | $\mathrm{AGL}_2(\mathbb{R})$ | parallelismo, rapporto su una retta, rapporto di due aree |
| proiettiva | $\mathbb{RP}^2$ | $\mathrm{PGL}_3(\mathbb{R})$ | incidenza, birapporto |
| sferica | $S^2$ | $\mathrm{O}(3)$ | distanza sferica, angolo, area |
| ellittica | $\mathbb{RP}^2$ | $\mathrm{O}(3) / \{\pm I\}$ | distanza ellittica, angolo |
| iperbolica | $\mathbf{H}^2$ | $\mathrm{O}^+(2,1)$ | distanza iperbolica, angolo, area |

Qui $\mathrm{Sim}(2)$ è il gruppo delle similitudini del piano. Un invariante può anche distinguere le geometrie. In ciascuno dei tre piani metrici la somma degli angoli di un triangolo è un invariante, poiché le isometrie conservano gli angoli. In $\mathrm{E}^2$ vale $\pi$ per ogni triangolo, su $S^2$ vale più di $\pi$ (@thm:sph-girard), e in $\mathbf{H}^2$ vale meno di $\pi$ (@thm:hyb-angle-sum). La @fig:erl-three-geometries mostra i tre casi.

::: figure fig:erl-three-geometries {fig=g2-erl-three-geometries width=1.0}
Tre triangoli con lati $1$, $1$ e $1.2$. A sinistra: sulla sfera unitaria la somma degli angoli è $3.70 > \pi$. Al centro: nel piano vale $\pi$. A destra: in $\mathbf{H}^2$, disegnato nel modello di Klein della @sec:erl-cayley-klein, vale $2.72 < \pi$.
:::

Klein enunciò il programma nel 1872, per la sua ammissione alla facoltà di Erlangen [@klein1872], ed è noto come il **programma di Erlangen**. Nelle parole di questo capitolo, il suo problema è questo: dati un insieme e un gruppo che agisce sull'insieme, studiare le proprietà delle figure che il gruppo conserva. Klein propose anche di confrontare due geometrie confrontandone i gruppi. Le due sezioni seguenti seguono questo piano: la @sec:erl-hierarchy confronta gruppi contenuti l'uno nell'altro, e la @sec:erl-homogeneous ricostruisce l'insieme $X$ a partire dal gruppo.

::: check chk:erl-program
1. La lunghezza di un segmento è un invariante della geometria delle similitudini? Il punto medio di un segmento è conservato dalle trasformazioni affini?
2. Una circonferenza e un'ellisse sono congruenti nella geometria affine? In quella euclidea?
3. Indica un invariante che mostri che nessuna isometria di $S^2$ manda un triangolo con angoli $\pi/2$, $\pi/2$, $\pi/2$ in un triangolo con angoli minori.
:::
