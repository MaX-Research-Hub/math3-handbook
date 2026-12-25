---
title: Due criteri, LAL e ALA
source: content/S12-geometry-and-transformations/05-congruent-shapes/02-cng-sas-asa.md
source_hash: "88886762"
translator: agent
reviewed_by: ""
---

Nel Capitolo 3 due lati e l'angolo compreso determinavano un triangolo. Lo stesso valeva per un lato e gli angoli ai suoi estremi. Ora dimostriamo che queste parti fissano un triangolo a meno di movimenti.

## Due lati e l'angolo compreso

::: theorem thm:cng-sas (Il criterio LAL)
Siano $ABC$ e $DEF$ triangoli con
$$
AB = DE, \qquad AC = DF, \qquad \angle A = \angle D.
$$
Allora $ABC \cong DEF$.
:::

Il nome LAL sta per «lato, angolo, lato»: l'angolo è compreso tra i due lati. L'enunciato del @thm:cng-sas è il **criterio LAL**. La @fig:cng-sas-proof mostra i movimenti della dimostrazione.

::: figure fig:cng-sas-proof {fig=s12-cng-sas-proof width=0.85}
I segni mostrano le parti date su $DEF$. (a) Una traslazione e una rotazione portano $A$ su $D$ e $B$ su $E$, e $C$ va in $C'$. (b) Se $C'$ sta dal lato opposto rispetto a $DE$, la simmetria assiale rispetto alla retta $DE$ lo porta in $F$.
:::

::: proof
Muoviamo il triangolo $ABC$ in tre passi.

Passo 1. La traslazione che porta $A$ su $D$ esiste: il suo vettore è la differenza delle coordinate dei due punti.

Passo 2. Ruota attorno a $D$ finché l'immagine della semiretta $AB$ non cade sulla semiretta $DE$. L'immagine di $B$ sta su questa semiretta e la sua distanza da $D$ è $AB$, perché le isometrie conservano le lunghezze. Poiché $AB = DE$, l'immagine di $B$ è $E$.

Passo 3. Sia ora $C'$ l'immagine di $C$. Non sta sulla retta $DE$, perché $ABC$ è un triangolo. Se $C'$ sta dalla parte opposta della retta $DE$ rispetto a $F$, fai la simmetria assiale rispetto alla retta $DE$. Questa simmetria lascia $D$ ed $E$ dove sono e porta $C'$ dalla stessa parte di $F$.

Ora $C'$ e $F$ stanno dalla stessa parte della retta $DE$. L'angolo $EDC'$ è uguale all'angolo $A$, perché le isometrie conservano gli angoli, e $\angle A = \angle D$. Per il fatto del goniometro della @sec:apl-crossing, esiste una sola semiretta uscente da $D$ da questa parte della retta $DE$ con questo angolo. Quindi $C'$ sta sulla semiretta $DF$. Inoltre $DC' = AC = DF$. Quindi $C' = F$.

I movimenti portano $A$, $B$, $C$ in $D$, $E$, $F$. Per il @thm:mov-line portano ogni lato sul lato corrispondente. Quindi $ABC \cong DEF$.
:::

Il Passo 3 è il motivo per cui le simmetrie assiali sono isometrie in questo libro. Senza la simmetria assiale, un triangolo e la sua immagine simmetrica avrebbero gli stessi lati e gli stessi angoli, ma non conterebbero come congruenti. Con la simmetria assiale, la dimostrazione funziona in entrambi i casi. Il ricalco di un triangolo si può ribaltare prima di sovrapporlo all'altro triangolo.

La dimostrazione mostra anche dove si usa l'angolo compreso tra i due lati. L'angolo fissa la semiretta $DF$, e il secondo lato fissa il punto $F$ su quella semiretta. Se l'angolo uguale fosse in un altro vertice, non fisserebbe la semiretta $DF$ e la dimostrazione non funzionerebbe. La @sec:cng-sss mostra che LLA in realtà non è un criterio.

Un triangolo rettangolo ha un angolo retto tra i suoi due lati più corti, i cateti. Quindi il criterio LAL dà una regola breve.

::: proposition prop:cng-legs (Triangoli rettangoli con gli stessi cateti)
Se due triangoli rettangoli hanno i due cateti dell'uno uguali ai due cateti dell'altro, allora sono congruenti.
:::

::: proof
Gli angoli retti sono compresi tra i cateti e sono uguali. Quindi i due triangoli hanno uguali due lati e l'angolo compreso, e si applica il @thm:cng-sas.
:::

La @fig:cng-legs mostra due triangoli così su una griglia. I cateti di ciascuno sono 3 e 2, quindi anche i lati lunghi sono uguali, anche se i triangoli puntano in direzioni diverse.

::: figure fig:cng-legs {fig=s12-cng-legs width=0.5}
Due triangoli rettangoli con cateti 3 e 2. Un quarto di giro e una traslazione portano il primo sul secondo.
:::

## Un lato e i due angoli ai suoi estremi

::: theorem thm:cng-asa (Il criterio ALA)
Siano $ABC$ e $DEF$ triangoli con
$$
AB = DE, \qquad \angle A = \angle D, \qquad \angle B = \angle E.
$$
Allora $ABC \cong DEF$.
:::

Il nome ALA sta per «angolo, lato, angolo»: il lato è compreso tra i due angoli. L'enunciato del @thm:cng-asa è il **criterio ALA**.

::: proof
Esegui i Passi da 1 a 3 della dimostrazione del @thm:cng-sas. Usano solo $AB = DE$. Ora $A$ è su $D$, $B$ è su $E$, e $C'$ sta dalla stessa parte di $F$ rispetto alla retta $DE$.

L'angolo $EDC'$ è uguale a $\angle A$, e quindi a $\angle D$. Per il fatto del goniometro, $C'$ sta sulla semiretta $DF$. Allo stesso modo, l'angolo $DEC'$ è uguale a $\angle B$, e quindi a $\angle E$, e $C'$ sta sulla semiretta $EF$. Le due semirette stanno su rette diverse, e due rette diverse si incontrano al massimo in un punto. Sia $C'$ sia $F$ stanno su entrambe le semirette, quindi $C' = F$, come nella @fig:cng-asa-proof.
:::

::: figure fig:cng-asa-proof {fig=s12-cng-asa-proof width=0.45}
La semiretta da $D$ con l'angolo di $A$ e la semiretta da $E$ con l'angolo di $B$ si incontrano solo in $F$. Quindi il terzo vertice del triangolo mosso deve essere $F$.
:::

## Misurare con triangoli congruenti

Una congruenza ti permette di trovare una lunghezza che non puoi raggiungere. Costruisci una copia congruente di un triangolo dal tuo lato e misuri la copia. La @fig:cng-river mostra un metodo antico per la larghezza di un fiume.

::: figure fig:cng-river {fig=s12-cng-river width=0.5}
Il topografo pianta il paletto $M$ a metà tra $A$ e $C$, e si ferma in $D$ dove $M$ e l'albero $T$ sono allineati. I triangoli $MAT$ e $MCD$ sono congruenti, quindi $CD$ è la larghezza del fiume.
:::

::: example ex:cng-river (La larghezza di un fiume)
Un topografo si trova in $A$ su una sponda di un fiume, di fronte a un albero $T$ sull'altra sponda. Il topografo cammina 40 m lungo la sponda, perpendicolarmente ad $AT$, e lì pianta un paletto $M$. Poi prosegue per 40 m fino a $C$, gira di un angolo retto allontanandosi dal fiume e cammina finché $M$ e $T$ non sono allineati. Il topografo si ferma in $D$ e trova $CD = 35$ m. Quanto è largo il fiume?

Passo 1. Confronta i triangoli $MAT$ e $MCD$. I lati $MA$ e $MC$ misurano entrambi 40 m.

Passo 2. Gli angoli in $A$ e $C$ sono angoli retti. Gli angoli in $M$ sono opposti al vertice, quindi sono uguali per il @thm:apl-vertically-opposite.

Passo 3. Per il @thm:cng-asa, $MAT \cong MCD$. Quindi $AT = CD = 35$ m. Il fiume è largo 35 m.
:::

::: check chk:cng-sas-asa
1. Nei triangoli $PQR$ e $XYZ$, $PQ = XY$, $QR = YZ$ e $\angle Q = \angle Y$. Quale criterio mostra che sono congruenti?
2. Due triangoli rettangoli hanno cateti 5 e 12. Sono congruenti? Perché?
3. Nella dimostrazione del @thm:cng-asa, perché le due semirette si incontrano in un solo punto?
:::
