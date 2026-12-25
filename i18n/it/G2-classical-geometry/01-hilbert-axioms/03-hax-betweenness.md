---
title: Ordine
source: content/G2-classical-geometry/01-hilbert-axioms/03-hax-betweenness.md
source_hash: "96dee203"
translator: agent
reviewed_by: ""
---

Il secondo gruppo di assiomi riguarda un altro termine non definito: un punto $B$ sta fra i punti $A$ e $C$. D'ora in poi lavoriamo in una geometria di incidenza con una relazione di questo tipo.

::: definition def:hax-betweenness (Assiomi dell'ordine)
Gli **assiomi dell'ordine** sono questi quattro enunciati.

- B1: se $B$ sta fra $A$ e $C$, allora $A$, $B$, $C$ sono tre punti distinti e allineati, e $B$ sta anche fra $C$ e $A$.
- B2: per due punti distinti qualsiasi $A$ e $B$ esiste un punto $C$ tale che $B$ sta fra $A$ e $C$.
- B3: fra tre punti distinti di una retta, esattamente uno sta fra gli altri due.
- B4: l'assioma di Pasch, @def:hax-pasch qui sotto.
:::

::: lean def:hax-betweenness
:::

B2 dice che una retta prosegue oltre ciascuno dei suoi punti, che è il secondo postulato di Euclide. B3 esclude una retta che si chiude come una circonferenza, sulla quale ciascuno di tre punti sta fra gli altri due in un certo senso.

::: definition def:hax-segment (Segmenti e semirette)
Sia $A \ne B$. Il [segmento]{.idx} $AB$ è l'insieme che contiene $A$, $B$ e tutti i punti fra $A$ e $B$. La [semiretta]{.idx} da $A$ per $B$ è l'insieme dei punti $P$ della retta $AB$ tali che $A$ non stia fra $P$ e $B$. Il punto $A$ è il suo vertice.
:::

::: lean def:hax-segment
:::

Quindi la semiretta da $A$ per $B$ contiene $A$, i punti del segmento $AB$ e i punti $P$ tali che $B$ stia fra $A$ e $P$. Siano $A$, $B$, $C$ tre punti non allineati. Il triangolo $ABC$ è l'unione dei segmenti $AB$, $BC$ e $CA$, suoi lati; $A$, $B$ e $C$ sono i suoi vertici.

::: definition def:hax-pasch (Assioma di Pasch)
**L'assioma di Pasch** è l'enunciato B4: siano $ABC$ un triangolo e $\ell$ una retta che non passa per nessuno tra $A$, $B$, $C$. Se $\ell$ incontra il segmento $AB$, allora $\ell$ incontra anche il segmento $AC$ o il segmento $BC$.
:::

::: lean def:hax-pasch
:::

La @fig:hax-pasch mostra l'assioma. Una retta che entra in un triangolo da un lato deve uscire da un altro. Moritz Pasch enunciò questo assioma nel 1882 [@pasch1882]. Euclide lo usa molte volte senza dirlo.

::: figure fig:hax-pasch {fig=g2-hax-pasch width=0.55}
Assioma di Pasch. La retta $\ell$ incontra il lato $AB$ in $D$ e non passa per alcun vertice, quindi incontra uno degli altri due lati; qui incontra $AC$ in $E$.
:::

::: lemma lem:hax-pasch-two-sides (Una retta incontra zero o due lati) {lean="none: the proof is long and is left to a later pass"}
Sia $ABC$ un triangolo e $\ell$ una retta che non passa per alcuno dei suoi vertici. Allora $\ell$ incontra o nessuno dei tre lati o esattamente due.
:::

::: proof
Per l'assioma di Pasch, se $\ell$ incontra un lato, ne incontra un secondo. Supponiamo che $\ell$ li incontri tutti e tre: in $D$ su $AB$, in $E$ su $BC$ e in $F$ su $CA$. Questi punti sono distinti. Per esempio, $D = E$ sarebbe un punto comune delle rette $AB$ e $BC$, che si incontrano solo in $B$, e $\ell$ non passa per $B$. Per B3 uno fra $D$, $E$, $F$ sta fra gli altri due. Cambiamo i nomi ai vertici in modo che $E$ stia fra $D$ e $F$; gli altri casi sono analoghi.

I punti $A$, $D$, $F$ non sono allineati, poiché le rette $AB$ e $AC$ si incontrano solo in $A$. La retta $BC$ non passa per nessuno dei punti $A$, $D$, $F$, e incontra il segmento $DF$ in $E$. Per l'assioma di Pasch applicato al triangolo $ADF$, la retta $BC$ incontra il segmento $AD$ o il segmento $AF$. La retta $BC$ incontra la retta $AB$ solo in $B$, quindi nel primo caso $B$ sta fra $A$ e $D$. Ma $D$ sta fra $A$ e $B$, e B3 ammette solo una di queste due possibilità. Allo stesso modo il secondo caso pone $C$ fra $A$ e $F$, mentre $F$ sta fra $A$ e $C$. Entrambi i casi sono impossibili.
:::

## I due lati di una retta

Sia $\ell$ una retta. Due punti $A$ e $B$ non su $\ell$ stanno dalla stessa parte di $\ell$ quando $A = B$ oppure il segmento $AB$ non incontra $\ell$.

::: theorem thm:hax-plane-separation (Separazione del piano) {lean="none: the proof is long and is left to a later pass"}
Sia $\ell$ una retta. «Stare dalla stessa parte di $\ell$» è una relazione di equivalenza sull'insieme dei punti non su $\ell$, e ha esattamente due classi.
:::

::: definition def:hax-side (I lati di una retta)
Le due classi del @thm:hax-plane-separation sono i **lati della retta** $\ell$. Due punti non su $\ell$ stanno da parti opposte quando appartengono a classi diverse, cioè quando il segmento che li unisce incontra $\ell$.
:::

::: proof
Scriviamo $A \sim B$ quando $A$ e $B$ stanno dalla stessa parte. La relazione è riflessiva e simmetrica per definizione.

Transitività. Siano $A \sim B$ e $B \sim C$, con $A$, $B$, $C$ distinti; gli altri casi sono chiari. Se $A$, $B$, $C$ non sono allineati e $\ell$ incontrasse il segmento $AC$, allora per l'assioma di Pasch $\ell$ incontrerebbe $AB$ o $BC$. Quindi $A \sim C$. Ora siano $A$, $B$, $C$ su una retta $m$. La retta $m$ non è $\ell$, quindi incontra $\ell$ al massimo in un punto, e per I2 esiste un punto $D$ di $\ell$ che non sta su $m$. Per B2 esiste un punto $E$ tale che $A$ stia fra $D$ ed $E$. La retta $AE$ incontra $\ell$ solo in $D$, quindi $E$ non sta su $\ell$. Per B3, $D$ non appartiene al segmento $AE$, quindi $A \sim E$. Il punto $E$ non sta su $m$, poiché la retta $AE$ non è $m$ e incontra $m$ solo in $A$. Ora $A$, $B$, $E$ non sono allineati, quindi il primo caso dà $E \sim B$ da $E \sim A$ e $A \sim B$. Allora $B$, $C$, $E$ non sono allineati, e il primo caso dà $E \sim C$. Infine, $A \sim E$ e $E \sim C$ danno $A \sim C$, di nuovo per il primo caso.

Almeno due classi. Per I3 esiste un punto $A$ che non sta su $\ell$. Sia $D$ un punto di $\ell$; per B2 esiste un punto $E$ tale che $D$ stia fra $A$ ed $E$. Il punto $E$ non sta su $\ell$, poiché la retta $AE$ incontra $\ell$ solo in $D$. Il segmento $AE$ incontra $\ell$ in $D$, quindi $A$ ed $E$ stanno in classi diverse.

Al più due classi. Siano $A \not\sim B$ e $B \not\sim C$; mostriamo che $A \sim C$. Se $A$, $B$, $C$ non sono allineati, $\ell$ incontra i lati $AB$ e $BC$ del triangolo $ABC$, quindi per il @lem:hax-pasch-two-sides non incontra $AC$. Il caso di tre punti allineati è l'@exr:hax-separation-collinear. Quindi un punto non su $\ell$ sta nella classe di $A$ o nella classe di $E$, che sono le uniche classi.
:::

::: lean def:hax-side
:::

## Angoli e teorema della traversa

Un [angolo]{.idx} è l'unione di due semirette con un vertice comune che non stanno su una stessa retta. Per tre punti $A$, $B$, $C$ non allineati, $\angle BAC$ è l'unione della semiretta da $A$ per $B$ e della semiretta da $A$ per $C$. Un punto $D$ è interno a $\angle BAC$ quando valgono due condizioni, come nella @fig:hax-crossbar. Il punto $D$ sta dalla stessa parte della retta $AB$ di $C$, e dalla stessa parte della retta $AC$ di $B$.

::: theorem thm:hax-crossbar (Teorema della traversa) {lean="none: the proof needs plane separation, which this library has not stated yet"}
Se $D$ è interno a $\angle BAC$, allora la semiretta da $A$ per $D$ incontra il segmento $BC$ in un punto fra $B$ e $C$.
:::

::: figure fig:hax-crossbar {fig=g2-hax-crossbar width=0.55}
Teorema della traversa. Il punto $D$ sta nella parte colorata interna a $\angle BAC$, e la semiretta da $A$ per $D$ incontra il segmento $BC$, la traversa, in $F$.
:::

Il nome **teorema della traversa** viene dalla figura, in cui il segmento $BC$ è una sbarra che attraversa l'angolo. La figura fa sembrare il teorema un fatto che non ha bisogno di dimostrazione. La sua dimostrazione usa l'assioma di Pasch per un triangolo con un vertice sul lato opposto rispetto ad $A$, ed è l'@exr:hax-crossbar-proof. Useremo il teorema della traversa nella @sec:hax-neutral per mostrare che una semiretta incontra una retta.

::: check chk:hax-betweenness
1. In $\mathbb{R}^2$, $B$ sta fra $A$ e $C$ quando $B = A + t(C - A)$ con $0 < t < 1$. Quali fra $(1, 1)$, $(3, 3)$, $(-1, -1)$ stanno sulla semiretta da $(0, 0)$ per $(2, 2)$?
2. Trova un triangolo e una retta che incontra tutti e tre i suoi lati. Perché questo non contraddice il @lem:hax-pasch-two-sides?
3. I punti $A$ e $B$ stanno da parti opposte di $\ell$, e così pure $B$ e $C$. Che cosa puoi dire di $A$ e $C$?
:::
