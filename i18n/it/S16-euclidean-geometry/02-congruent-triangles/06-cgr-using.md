---
title: Usare i triangoli congruenti
source: content/S16-euclidean-geometry/02-congruent-triangles/06-cgr-using.md
source_hash: "4e322443"
translator: agent
reviewed_by: ""
---

Ora abbiamo tre criteri: LAL, ALA e LLL. Nella maggior parte delle dimostrazioni dei prossimi capitoli li usiamo nello stesso modo. Per dimostrare che due segmenti o due angoli sono uguali, troviamo due triangoli che li contengono, dimostriamo che i triangoli sono congruenti e ricaviamo le parti.

::: remark rem:cgr-method (Un metodo per le dimostrazioni con triangoli congruenti)
1. Trova due triangoli che contengono le due parti che vuoi dimostrare uguali. Segnale sulla figura.
2. Scrivi la corrispondenza tra i vertici. Le due parti che ti interessano devono essere parti corrispondenti.
3. Trova tre coppie di parti uguali che danno LAL, ALA o LLL. Dai un motivo per ogni coppia: dato, lato comune, angoli opposti al vertice, un fatto già dimostrato.
4. Enuncia la congruenza, con i vertici nell'ordine di corrispondenza, e il criterio.
5. Ricava le parti che ti interessano.
:::

Un lato che due triangoli hanno in comune è uguale a sé stesso. Questo fatto semplice fornisce una delle tre coppie in molte dimostrazioni, come nel @cor:cgr-isosceles-half. Nei due esempi seguenti usiamo le figure della @fig:cgr-examples.

::: figure fig:cgr-examples {fig=s16-cgr-examples width=0.83}
(a) Un aquilone $ABCD$ con $AB = AD$ e $CB = CD$, e la sua diagonale $AC$. (b) Un triangolo $ABC$ con $AB = AC$, i punti $D$ su $AB$ ed $E$ su $AC$ con $AD = AE$, e i segmenti $BE$ e $CD$.
:::

::: example ex:cgr-kite
Nella @fig:cgr-examples (a), $AB = AD$ e $CB = CD$. Dimostra che $\angle ABC = \angle ADC$ e che la diagonale $AC$ divide a metà l'angolo $\angle BAD$.

Gli angoli $\angle ABC$ e $\angle ADC$ appartengono ai triangoli $ABC$ e $ADC$. La corrispondenza è $A \to A$, $B \to D$, $C \to C$, per cui $B$ e $D$ corrispondono.

| Enunciato | Motivo |
| --- | --- |
| 1. $AB = AD$ | ipotesi |
| 2. $BC = DC$ | ipotesi |
| 3. $CA = CA$ | lo stesso segmento |
| 4. $\triangle ABC \cong \triangle ADC$ | LLL, @thm:cgr-sss, da 1, 2 e 3 |
| 5. $\angle ABC = \angle ADC$ | parti corrispondenti del punto 4 |
| 6. $\angle BAC = \angle DAC$ | parti corrispondenti del punto 4 |

La riga 6 dice che $AC$ divide a metà $\angle BAD$. Allo stesso modo $\angle BCA = \angle DCA$, quindi $AC$ divide a metà anche $\angle BCD$.
:::

Una dimostrazione può essere scritta anche in forma discorsiva. Deve dare le stesse motivi, ma può unire i passi e omettere la numerazione. L'esempio seguente usa questa forma. I triangoli si sovrappongono, quindi sono più difficili da vedere.

::: example ex:cgr-overlap
Nella @fig:cgr-examples (b), $AB = AC$ e $AD = AE$. Dimostra che $BE = CD$.

Il segmento $BE$ è un lato del triangolo $ABE$, e $CD$ è un lato del triangolo $ACD$. Questi due triangoli si sovrappongono e hanno in comune l'angolo in $A$. La corrispondenza è $A \to A$, $B \to C$, $E \to D$, per cui $BE$ corrisponde a $CD$.

Dimostrazione. Nei triangoli $ABE$ e $ACD$ abbiamo $AB = AC$ e $AE = AD$, dall'ipotesi. L'angolo $\angle BAE$ coincide con l'angolo $\angle CAD$, perché $E$ sta sulla semiretta $AC$ e $D$ sta sulla semiretta $AB$. Questo angolo è compreso tra le due coppie di lati. Quindi per il criterio LAL, $\triangle ABE \cong \triangle ACD$, e i lati corrispondenti $BE$ e $CD$ sono uguali.
:::

## Due criteri che non funzionano

Vengono in mente altre due combinazioni di tre parti: due lati e un angolo non compreso (LLA) e tre angoli (AAA). Nessuna delle due è un criterio.

::: pitfall pit:cgr-ssa (LLA non è un criterio)
Due lati e un angolo non compreso non determinano un triangolo. Nella @fig:cgr-ssa i triangoli $ABC$ e $ABC'$ hanno in comune il lato $AB$, l'angolo in $A$ e $BC = BC'$. Ma non sono congruenti: il lato $AC$ è più lungo di $AC'$. La circonferenza di centro $B$ e raggio $BC$ incontra la semiretta da $A$ in due punti, e ogni punto determina un triangolo. Quindi non puoi usare «LLA» in una dimostrazione. Controlla che l'angolo sia compreso tra i due lati prima di usare il criterio LAL.
:::

::: figure fig:cgr-ssa {fig=s16-cgr-ssa width=0.57}
I triangoli $ABC$ e $ABC'$ hanno due lati uguali e un angolo non compreso, ma non sono congruenti.
:::

Anche tre angoli non funzionano. Ingrandisci un triangolo con fattore di scala 2, come in S12, Capitolo 6. Gli angoli restano gli stessi e i lati raddoppiano, quindi i due triangoli hanno angoli uguali ma non sono congruenti. Angoli uguali danno la stessa forma: il Capitolo 6 dimostra che i triangoli sono simili. Il Capitolo 3 dimostra il criterio AAL: due angoli e un lato non compreso. Il Capitolo 4 dimostra il criterio IC per i triangoli rettangoli: l'ipotenusa e un cateto. IC è un caso di LLA che funziona, perché l'angolo dato è un angolo retto.

## Una dimostrazione che si basa su un disegno

I criteri sono corretti, e ogni passo della dimostrazione seguente usa un criterio corretto. Eppure dimostra un enunciato falso. Trova l'errore prima di leggere la fine del riquadro.

::: pitfall pit:cgr-all-isosceles (Ogni triangolo è isoscele)
Ecco una «dimostrazione» che ogni triangolo $ABC$ ha $AB = AC$. Guarda la @fig:cgr-all-isosceles (a). La bisettrice dell'angolo $\angle A$ incontra l'asse del segmento $BC$ in $P$. Qui $D$ è il punto medio di $BC$, ed $E$ e $F$ sono i piedi delle perpendicolari da $P$ alle rette $AB$ e $AC$.

1. I triangoli $AEP$ e $AFP$ hanno $\angle EAP = \angle FAP$, angoli retti in $E$ e $F$, e il lato $AP$ in comune. Per il criterio AAL (Capitolo 3) sono congruenti, quindi $AE = AF$ e $PE = PF$.
2. I triangoli $PDB$ e $PDC$ hanno $DB = DC$, angoli retti in $D$, e il lato $PD$ in comune. Per il criterio LAL sono congruenti, quindi $PB = PC$.
3. I triangoli $PEB$ e $PFC$ hanno angoli retti in $E$ e $F$, $PB = PC$ e $PE = PF$. Per il criterio IC (Capitolo 4) sono congruenti, quindi $EB = FC$.
4. Quindi $AB = AE + EB = AF + FC = AC$.

L'errore sta nel disegno. Quando la figura è disegnata con precisione, come nella @fig:cgr-all-isosceles (b), il punto $P$ sta fuori dal triangolo. Un piede sta sul lato, e l'altro sta sul prolungamento del lato. Qui $F$ è compreso tra $A$ e $C$, ma $E$ è oltre $B$. Quindi $AC = AF + FC$, mentre $AB = AE - EB$. I passi da 1 a 3 sono corretti, e il passo 4 è falso. Se $AB \ne AC$, questo accade sempre. La spiegazione usa le circonferenze: $P$ sta sulla circonferenza per $A$, $B$ e $C$, e il Capitolo 8 fornisce gli strumenti. Una dimostrazione non deve ricavare da un disegno quale punto è compreso tra altri due. Ogni volta che lo affermi, serve un motivo che venga dagli assiomi.
:::

::: figure fig:cgr-all-isosceles {fig=s16-cgr-all-isosceles width=0.9}
La falsa dimostrazione che ogni triangolo è isoscele. (a) La figura come viene di solito disegnata, con $P$ dentro il triangolo. (b) La stessa costruzione disegnata con precisione: $P$ è fuori dal triangolo sotto $BC$, $F$ sta sul lato $AC$, ed $E$ sta sulla retta $AB$ oltre $B$.
:::

::: check chk:cgr-using
1. Nella @fig:cgr-examples (a), quale criterio mostra che $\triangle ABC \cong \triangle ADC$, e quale coppia di lati è comune?
2. Due triangoli hanno $PQ = XY$, $QR = YZ$ e $\angle P = \angle X$. Puoi concludere che sono congruenti?
3. Nella falsa dimostrazione della @pit:cgr-all-isosceles, quale passo non funziona, e perché?
:::
