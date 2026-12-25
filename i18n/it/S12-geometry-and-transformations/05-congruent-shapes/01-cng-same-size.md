---
title: Stessa forma, stesse dimensioni
source: content/S12-geometry-and-transformations/05-congruent-shapes/01-cng-same-size.md
source_hash: "535ec78e"
translator: agent
reviewed_by: ""
---

Due francobolli da un foglio, due tessere da una scatola, due chiavi tagliate da uno stesso modello: ogni coppia ha la stessa forma e la stessa dimensione. Il ricalco dell'uno si sovrappone esattamente all'altro. In questa sezione rendiamo precisa questa idea con i movimenti del Capitolo 4.

## Figure congruenti

Ricalca un triangolo $ABC$ su carta velina e muovi il foglio. Puoi farlo scorrere, ruotarlo o ribaltarlo. Nella @fig:cng-onto un mezzo giro e poi una simmetria assiale portano il triangolo $ABC$ sul triangolo $DEF$.

::: figure fig:cng-onto {fig=s12-cng-onto width=0.85}
Un mezzo giro attorno a $O$ porta il triangolo $ABC$ sul triangolo tratteggiato. Una simmetria assiale rispetto alla retta $m$ poi mette il triangolo tratteggiato sul triangolo $DEF$.
:::

::: definition def:cng-congruent (Figure congruenti)
Due figure sono **figure congruenti** quando una traslazione, una simmetria assiale, una rotazione, o più di questi movimenti uno dopo l'altro, portano la prima figura sulla seconda. Scriviamo $F \cong G$ e diciamo «$F$ è congruente a $G$».
:::

Ogni movimento conserva lunghezze e angoli, per la @prop:mov-basic. Lo fa anche una catena di movimenti: ogni passo li conserva, e quindi li conserva l'intera catena. Ciò che annulla una catena di movimenti è ancora una catena di movimenti, come mostra la fine della @sec:mov-what-stays. Quindi se $F \cong G$, allora anche $G \cong F$. E se $F \cong G$ e $G \cong H$, allora $F \cong H$: fai prima la prima catena e poi la seconda.

Due figure congruenti non sono la stessa figura. Sono due insiemi di punti diversi in due posizioni diverse. Quindi non scriviamo $F = G$. Per i numeri, come lunghezze e misure degli angoli, scriviamo $=$, come in $AB = DE$. Per le figure scriviamo $\cong$, come in $F \cong G$. Un segmento è congruente a un segmento esattamente quando i due hanno la stessa lunghezza, quindi per i segmenti scriviamo le lunghezze uguali.

## Parti corrispondenti

Quando i movimenti portano $A$ in $D$, $B$ in $E$ e $C$ in $F$, scriviamo
$$
ABC \cong DEF.
$$
L'ordine delle lettere dice quale vertice va in quale: il primo nel primo, il secondo nel secondo e il terzo nel terzo. I vertici $A$ e $D$ sono **parti corrispondenti**. Lo sono anche i lati $AB$ e $DE$, e gli angoli in $B$ e in $E$.

::: proposition prop:cng-parts (I triangoli congruenti hanno parti uguali)
Se $ABC \cong DEF$, allora i lati corrispondenti sono uguali e gli angoli corrispondenti sono uguali:
$$
AB = DE, \quad BC = EF, \quad CA = FD, \quad \angle A = \angle D, \quad \angle B = \angle E, \quad \angle C = \angle F.
$$
:::

::: proof
La catena di movimenti porta $A$ in $D$ e $B$ in $E$, e conserva le lunghezze, quindi $DE = AB$. Gli altri lati sono uguali per lo stesso motivo. Conserva anche gli angoli, e porta l'angolo $BAC$ nell'angolo $EDF$, quindi $\angle A = \angle D$. Gli altri angoli sono uguali per lo stesso motivo.
:::

In una figura segniamo i lati uguali con lo stesso numero di tratti e gli angoli uguali con lo stesso numero di archi. La @fig:cng-letters mostra due triangoli congruenti con questi segni.

::: figure fig:cng-letters {fig=s12-cng-letters width=0.75}
I triangoli $ABC$ e $PQR$ sono congruenti. Uno, due e tre tratti indicano le coppie di lati uguali. Uno, due e tre archi indicano le coppie di angoli uguali.
:::

::: example ex:cng-letters (Leggi le lettere)
Nella @fig:cng-letters, scrivi la congruenza e le parti uguali.

Passo 1. L'angolo con un arco è in $A$ e in $P$. Due archi sono in $B$ e $Q$, e tre archi sono in $C$ e $R$.

Passo 2. Quindi la congruenza è $ABC \cong PQR$.

Passo 3. I lati uguali sono $AB = PQ$ (un tratto), $BC = QR$ (due tratti) e $CA = RP$ (tre tratti).
:::

La stessa congruenza ha altri nomi. $BCA \cong QRP$ dice la stessa cosa, perché $B$ va comunque in $Q$, $C$ in $R$ e $A$ in $P$. Invece $ABC \cong QPR$ è un enunciato diverso, ed è falso.

::: pitfall pit:cng-order (Lettere in ordine sbagliato)
Uno studente vede due triangoli congruenti $ABC$ e $PQR$ e scrive $ABC \cong PQR$ perché le lettere seguono l'ordine dell'alfabeto. Le lettere devono seguire i movimenti. Trova prima le coppie di angoli uguali, oppure le coppie di lati uguali, e poi scrivi le lettere nell'ordine giusto.
:::

## Una congruenza è una dimostrazione di parti uguali

La congruenza è uno strumento per le dimostrazioni. Per dimostrare che due segmenti o due angoli sono uguali, trova due triangoli congruenti che li contengono come parti corrispondenti. Ma come possiamo sapere che due triangoli sono congruenti, se non possiamo muoverli? Ci servono criteri che usino solo poche parti di ogni triangolo. Le prossime sezioni danno tre criteri di questo tipo.

::: check chk:cng-same-size
1. $KLM \cong XYZ$. Quale lato è uguale a $LM$? Quale angolo è uguale all'angolo in $X$?
2. Una traslazione porta il quadrato $F$ sul quadrato $G$, e una rotazione porta $G$ sul quadrato $H$. È vero che $F \cong H$? Perché?
3. Due triangoli hanno la stessa area. Sono per forza congruenti?
:::
