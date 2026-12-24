---
title: L'assioma LAL
source: content/S16-euclidean-geometry/02-congruent-triangles/02-cgr-sas.md
source_hash: "bb24ba65"
translator: agent
reviewed_by: ""
---

Due lati di un triangolo si incontrano in un vertice, e lì formano un angolo. Nel triangolo $ABC$ i lati $AB$ e $AC$ si incontrano in $A$, e l'angolo $\angle BAC$ è compreso tra loro. Si chiama **angolo compreso** tra i lati $AB$ e $AC$. L'angolo $\angle B$ non è compreso tra $AB$ e $AC$: tocca solo un estremo di $AB$.

Supponi di conoscere due lati di un triangolo e l'angolo tra loro. Disegna l'angolo e segna le due lunghezze sui suoi lati. I due punti segnati sono gli altri due vertici, e il segmento che li unisce è il terzo lato. Quindi sembra che due lati e l'angolo compreso determinino il triangolo. Il nostro primo enunciato dice esattamente questo, e la prendiamo come assioma.

::: definition def:cgr-axiom-sas (Assioma 5: LAL)
Siano $ABC$ e $DEF$ triangoli con
$$ AB = DE, \qquad \angle A = \angle D, \qquad AC = DF. $$
Allora $\triangle ABC \cong \triangle DEF$.
:::

Il nome LAL elenca le parti nel loro ordine attorno al triangolo: un lato, l'angolo al suo estremo e il lato successivo. La @fig:cgr-sas mostra i segni.

::: figure fig:cgr-sas {fig=s16-cgr-sas width=0.83}
I dati di LAL: $AB = DE$ (un segno), $AC = DF$ (due segni), e gli angoli compresi in $A$ e $D$ sono uguali. L'assioma dice che i triangoli sono congruenti, quindi anche $BC = EF$, $\angle B = \angle E$ e $\angle C = \angle F$.
:::

## Perché un assioma?

Euclide dimostrò LAL. La sua dimostrazione, la quarta proposizione del suo primo libro, sovrappone il triangolo $ABC$ al triangolo $DEF$, con $A$ su $D$ e $AB$ lungo $DE$, e poi afferma che il resto deve combaciare [@heath1908]. Questo metodo si chiama sovrapposizione. Sposta un triangolo e suppone che il triangolo conservi le sue lunghezze e i suoi angoli durante lo spostamento. Nessuno dei postulati di Euclide afferma che spostamenti del genere esistano, e nessuno dei nostri quattro assiomi del Capitolo 1 lo afferma.

In effetti, gli Assiomi 1-4 non possono dimostrare LAL. L'osservazione seguente fornisce un mondo in cui valgono gli Assiomi 1-4 ma non vale LAL. Quindi dobbiamo aggiungere LAL, o un assioma sugli spostamenti, all'elenco. La maggior parte dei sistemi moderni, a partire da Hilbert [@hilbert1902], sceglie LAL o una sua parte.

::: remark rem:cgr-taxicab
Nel piano cartesiano, misura la distanza da $(x_1, y_1)$ a $(x_2, y_2)$ come $|x_1 - x_2| + |y_1 - y_2|$, come si muove un taxi su una griglia di strade. Conserva le rette e la misura usuale degli angoli. Si può verificare che gli Assiomi da 1 a 4 valgono ancora. Ora prendi $A = (0, 0)$, $B = (2, 0)$, $C = (0, 2)$ e $D = (0, 0)$, $E = (1, 1)$, $F = (-1, 1)$. Con la distanza del taxi $AB = 2 = DE$ e $AC = 2 = DF$, e gli angoli in $A$ e in $D$ sono entrambi angoli retti. Ma $BC = 2 + 2 = 4$, mentre $EF = 2 + 0 = 2$. Quindi il criterio LAL non vale in questo mondo.
:::

## Un primo uso di LAL

L'assioma è uno strumento per le dimostrazioni. Ecco la prima dimostrazione con esso, su due colonne come nella @def:prf-two-column. Guarda la @fig:cgr-bisect.

::: figure fig:cgr-bisect {fig=s16-cgr-bisect width=0.45}
I segmenti $AB$ e $CD$ hanno lo stesso punto medio $M$. I triangoli $AMC$ e $BMD$ sono congruenti per LAL.
:::

::: example ex:cgr-bisect
Due segmenti $AB$ e $CD$ si intersecano in un punto $M$ che è il punto medio di entrambi, come nella @fig:cgr-bisect. Dimostriamo che $AC = BD$.

Prima scegliamo la corrispondenza. I lati uguali in $M$ sono $AM$ con $BM$, e $CM$ con $DM$. Quindi $A \to B$, $M \to M$ e $C \to D$, e confrontiamo $\triangle AMC$ con $\triangle BMD$.

| Enunciato | Motivo |
| --- | --- |
| 1. $AM = BM$ | $M$ è il punto medio di $AB$ |
| 2. $\angle AMC = \angle BMD$ | angoli opposti al vertice, @thm:prf-vertical-angles |
| 3. $CM = DM$ | $M$ è il punto medio di $CD$ |
| 4. $\triangle AMC \cong \triangle BMD$ | LAL, @def:cgr-axiom-sas, con 1, 2 e 3 |
| 5. $AC = BD$ | parti corrispondenti del 4 |

La stessa congruenza dà anche $\angle MAC = \angle MBD$ e $\angle MCA = \angle MDB$, senza altro lavoro.
:::

Guarda la riga 2. L'angolo $\angle AMC$ è compreso tra i lati $AM$ e $CM$ delle righe 1 e 3, quindi è l'angolo compreso, come richiede LAL. Prima di usare LAL, controlla che l'angolo sia compreso tra i due lati, nel vertice dove si incontrano. La @sec:cgr-using mostra cosa può andare storto quando non è così.

::: check chk:cgr-sas
1. Nel triangolo $PQR$, quale angolo è compreso tra i lati $PQ$ e $QR$?
2. Nei triangoli $ABC$ e $XYZ$ sappiamo che $AB = XY$, $BC = YZ$ e $\angle B = \angle Y$. LAL dà una congruenza? Se sì, scrivila con le lettere nell'ordine giusto.
3. Negli stessi triangoli sappiamo che $AB = XY$, $BC = YZ$ e $\angle A = \angle X$. LAL dà una congruenza?
:::
