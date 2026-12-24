---
title: Tagliare un poligono per ottenerne un altro
source: content/S16-euclidean-geometry/10-area-of-polygons/06-ara-bolyai.md
source_hash: "ede0f4fa"
translator: agent
reviewed_by: ""
---

Torniamo alla seconda domanda della pagina iniziale. La L si può tagliare in pezzi che formano il quadrato di lato $\sqrt3$?

::: definition def:ara-equidecomposable (Equiscomponibile)
Due regioni poligonali $P$ e $Q$ sono **equiscomponibili** quando $P$ si può tagliare in regioni triangolari $T_1, \dots, T_n$ e $Q$ in regioni triangolari $T_1', \dots, T_n'$, senza sovrapposizioni in nessuna delle due, in modo che $T_k \cong T_k'$ per ogni $k$.
:::

In parole: tagliamo $P$ in pezzi, spostiamo ogni pezzo senza deformarlo e componiamo i pezzi senza sovrapposizioni per ottenere $Q$. I pezzi possono essere poligoni, non solo triangoli, perché ogni pezzo poligonale si può tagliare ulteriormente in triangoli, nello stesso modo in $P$ e in $Q$. L'Assioma 7 (b) e (c) danno subito uno dei due versi.

::: proposition prop:ara-equal-area (Regioni equiscomponibili hanno la stessa area)
Se $P$ e $Q$ sono equiscomponibili, allora $\operatorname{area}(P) = \operatorname{area}(Q)$.
:::

::: proof
Con la notazione della definizione, $\operatorname{area}(P) = \operatorname{area}(T_1) + \dots + \operatorname{area}(T_n)$ per l'Assioma 7 (c), e la stessa somma con i $T_k'$ dà $\operatorname{area}(Q)$. I termini sono uguali a coppie per l'Assioma 7 (b).
:::

L'inverso è la sorpresa. Farkas Bolyai e Paul Gerwien lo dimostrarono negli anni Trenta dell'Ottocento [@ciesielska2018].

::: theorem thm:ara-bolyai (Bolyai e Gerwien)
Due regioni poligonali con la stessa area sono equiscomponibili.
:::

La dimostrazione ha quattro passi. Dimostriamo per intero i primi tre e accenniamo all'ultimo.

## Passo 1: un triangolo in un rettangolo

::: lemma lem:ara-triangle-rectangle (Un triangolo in un rettangolo)
Ogni triangolo è equiscomponibile con un rettangolo che ha come lato il lato maggiore del triangolo e come altro lato metà dell'altezza relativa a quel lato.
:::

::: proof
Sia $AB$ il lato maggiore del triangolo $ABC$ e sia $h$ l'altezza relativa. Gli angoli in $A$ e $B$ sono acuti: se l'angolo in $A$ fosse retto o ottuso, il lato opposto $BC$ sarebbe più lungo di $AB$ per il @cor:iso-longest-side. Siano $M$ e $N$ i punti medi di $CA$ e $CB$. Per il teorema della corda dei punti medi (@thm:pgm-midpoint), $MN \parallel AB$ e $MN = \tfrac12 AB$. Sia $P$ il piede della perpendicolare da $C$ alla retta $MN$ (@fig:ara-triangle-rectangle (a)).

Per prima cosa, $P$ è compreso tra $M$ e $N$. L'angolo $\angle CMN$ è uguale all'angolo acuto $\angle A$, come angoli corrispondenti sulle parallele $MN$ e $AB$ (@thm:pll-parallel-alternate), e nello stesso modo $\angle CNM = \angle B$ è acuto. Se $P = N$, l'angolo $\angle CNM$ è retto. Se $N$ è compreso tra $M$ e $P$, il triangolo $CNP$ ha un angolo retto in $P$, quindi il suo angolo $\angle CNP$ è acuto (@cor:pll-one-obtuse), e $\angle CNM$, che forma con questo una coppia di angoli adiacenti, è ottuso. Entrambi i casi contraddicono $\angle CNM = \angle B$, e i casi dalla parte di $M$ sono analoghi. Quindi il segmento $CP$ taglia il triangolo $CMN$ nei triangoli rettangoli $CMP$ e $CNP$.

Ora ruota il triangolo $CMP$ di mezzo giro attorno a $M$. Sia $M'$ il punto sulla semiretta opposta a $MP$ con $MM' = MP$. I triangoli $CMP$ e $AMM'$ hanno $CM = AM$, $MP = MM'$ e angoli opposti al vertice uguali in $M$, quindi sono congruenti per il criterio LAL (@def:cgr-axiom-sas), e $\angle AM'M = \angle CPM = 90^\circ$. Allo stesso modo, $N'$ sulla semiretta opposta a $NP$ con $NN' = NP$ dà $\triangle CNP \cong \triangle BNN'$ con un angolo retto in $N'$.

I segmenti $AM'$ e $BN'$ sono entrambi perpendicolari alla retta $MN$, quindi sono paralleli, e $M'N'$ sta sulla retta $MN$, che è parallela ad $AB$. Quindi $ABN'M'$ è un parallelogramma con angoli retti in $M'$ e $N'$, cioè un rettangolo, e il suo lato $M'N'$ è uguale ad $AB$. L'altro suo lato è $AM' = CP$. La retta $CP$ è perpendicolare anche ad $AB$ (@cor:pll-perp-to-parallel), quindi incontra $AB$ nel piede $H$ dell'altezza, e $CH = CP + PH$. Qui $PH = AM'$ per il @cor:pgm-parallel-segments, perché entrambi sono segmenti perpendicolari tra le rette $MN$ e $AB$. Quindi $h = 2 CP$, e il rettangolo ha per lati $AB$ e $\tfrac12 h$.

Il triangolo $ABC$ è formato dal trapezio $ABNM$ e dai triangoli $CMP$ e $CNP$. Il rettangolo $ABN'M'$ è formato dallo stesso trapezio e dai triangoli $AMM'$ e $BNN'$, che sono congruenti a $CMP$ e $CNP$. Quindi le due regioni sono equiscomponibili.
:::

::: figure fig:ara-triangle-rectangle {fig=s16-ara-triangle-rectangle width=0.8}
(a) Il triangolo $ABC$ viene tagliato lungo la corda dei punti medi $MN$ e la perpendicolare $CP$ in tre pezzi. (b) Mezzo giro attorno a $M$ e mezzo giro attorno a $N$ spostano i due triangolini, e i pezzi formano il rettangolo $ABN'M'$.
:::

Il lemma dà una terza dimostrazione del @thm:ara-triangle: l'area del rettangolo è $AB \cdot \tfrac12 h$, e l'area del triangolo è la stessa per la @prop:ara-equal-area.

## Passo 2: un parallelogramma in un rettangolo

::: lemma lem:ara-shear (Parallelogrammi sulla stessa base)
Due parallelogrammi con la stessa base e compresi tra le stesse parallele sono equiscomponibili.
:::

::: proof
Siano $ABCD$ e $ABEF$ i parallelogrammi, con $C$, $D$, $E$, $F$ su una retta $m$ parallela ad $AB$. I lati $DC$ e $FE$ su $m$ hanno entrambi lunghezza $AB$.

*Caso 1: i lati superiori $DC$ e $FE$ condividono un punto.* Scegliamo i nomi in modo che $F$ appartenga al segmento $DC$, come nella @fig:ara-shear (a). Allora il parallelogramma $ABCD$ è formato dal triangolo $ADF$ e dal trapezio $ABCF$, e il parallelogramma $ABEF$ è formato dallo stesso trapezio e dal triangolo $BCE$. I triangoli $ADF$ e $BCE$ sono congruenti per il criterio LLL: $AD = BC$ e $AF = BE$ sono lati opposti dei due parallelogrammi, e $DF = DC - FC = FE - FC = CE$. Quindi i due parallelogrammi sono equiscomponibili. Se $F = C$, il trapezio è il triangolo $ABC$, e il ragionamento è lo stesso.

*Caso 2: i lati superiori non si incontrano.* Fai scorrere il lato superiore $DC$ lungo $m$ verso $FE$ in passi di lunghezza $AB$. Si ottengono segmenti $D_k C_k$ su $m$, con $D_0 C_0 = DC$, ciascuno di lunghezza $AB$, e ciascuno che condivide un estremo con il successivo. I parallelogrammi $AB C_k D_k$ sono tutti compresi tra le stesse parallele. Poiché anche $FE$ ha lunghezza $AB$, dopo un numero sufficientemente grande di passi il lato superiore $D_k C_k$ condivide un punto con $FE$ (@fig:ara-shear (b)). Il Caso 1 si applica a ogni coppia di elementi consecutivi di questa catena e all'ultimo elemento con $ABEF$. Il Passo 4 qui sotto mostra che l'equiscomponibilità si trasmette lungo una catena, quindi $ABCD$ e $ABEF$ sono equiscomponibili.
:::

::: figure fig:ara-shear {fig=s16-ara-shear width=0.95}
(a) Quando i lati superiori si sovrappongono, il triangolo colorato $ADF$ si sposta in $BCE$. (b) Quando non lo fanno, una catena di parallelogrammi con la stessa base, ciascuno più avanti di un passo $AB$, li collega.
:::

Un rettangolo è un parallelogramma, quindi ogni parallelogramma è equiscomponibile con il rettangolo sulla stessa base e compreso tra le stesse parallele.

## Passo 3: un rettangolo con un lato assegnato

::: lemma lem:ara-given-side (Un rettangolo con un lato assegnato)
Sia $c > 0$. Ogni rettangolo è equiscomponibile con un rettangolo che ha un lato $c$.
:::

::: proof
Il rettangolo abbia lati $x$ e $y$. Se $y > c$, taglialo in due metà di lati $x$ e $\tfrac12 y$, e mettile affiancate per ottenere un rettangolo di lati $2x$ e $\tfrac12 y$ (@fig:ara-given-side (a)). Le due metà sono rettangoli congruenti, quindi basta un taglio e uno spostamento. Ripeti finché il lato minore $y$ è al massimo $c$.

Ora sia $ABCD$ il rettangolo con $AB = x$ e $BC = y \le c$. Segna il punto $F$ sulla retta $DC$ con $DF = \sqrt{c^2 - y^2}$. Per il teorema di Pitagora, $AF^2 = AD^2 + DF^2 = c^2$, quindi $AF = c$. Sia $E$ il punto della retta $DC$ con $FE = DC$ nel verso da $D$ a $C$. Allora $ABEF$ è un parallelogramma con il lato $AF = c$, sulla stessa base $AB$ del rettangolo e compreso tra le stesse parallele, quindi i due sono equiscomponibili per il @lem:ara-shear (@fig:ara-given-side (b)). Ora guarda il parallelogramma $ABEF$ con base $AF$, compreso tra le parallele $AF$ e $BE$. Di nuovo per il @lem:ara-shear, è equiscomponibile con il rettangolo di base $AF$ compreso tra le stesse rette. Quel rettangolo ha il lato $c$ (@fig:ara-given-side (c)). Con il Passo 4, il primo rettangolo è equiscomponibile con l'ultimo.
:::

::: figure fig:ara-given-side {fig=s16-ara-given-side width=0.95}
(a) Un rettangolo tagliato a metà e ricomposto, lungo il doppio e alto la metà. (b) Il rettangolo $ABCD$ e il parallelogramma $ABEF$ con il lato $AF = c$. (c) Il parallelogramma $ABEF$ visto con base $AF$, e il rettangolo con lato $c$ su quella base.
:::

## Passo 4: il resto della dimostrazione

::: lemma lem:ara-chain (L'equiscomponibilità è transitiva)
Se $P$ è equiscomponibile con $Q$, e $Q$ con $R$, allora $P$ è equiscomponibile con $R$.
:::

::: proof
Diamo solo l'idea. La regione $Q$ ha due tagli in triangoli: uno da $P$ e uno da $R$. Disegna entrambi i tagli insieme. Ogni triangolo del primo taglio incontra ogni triangolo del secondo in un poligono convesso oppure non lo incontra affatto, e questi piccoli poligoni convessi scompongono $Q$ in pezzi più piccoli per entrambi i tagli. Taglia ogni piccolo poligono in triangoli. Ogni piccolo triangolo sta in un triangolo del primo taglio, che è una copia spostata di un triangolo di $P$. Quindi ha una copia in $P$, e allo stesso modo una copia in $R$. Queste copie scompongono $P$ e $R$ in triangoli congruenti a due a due.
:::

::: proof
Ora la dimostrazione del @thm:ara-bolyai. Siano $P$ e $Q$ due regioni con la stessa area $S$. Taglia $P$ in triangoli. Per i Passi 1 e 3, ogni triangolo è equiscomponibile con un rettangolo che ha il lato 1, e l'altro lato di quel rettangolo è uguale all'area del triangolo, per la @prop:ara-equal-area. Impila questi rettangoli uno sull'altro: formano un rettangolo di lati 1 e $S$. Mettendo insieme i tagli di tutti i triangoli, e usando il @lem:ara-chain, vediamo che $P$ è equiscomponibile con il rettangolo di lati 1 e $S$. Lo stesso vale per $Q$, con lo stesso rettangolo. Usando ancora una volta il @lem:ara-chain, da $P$ al rettangolo e dal rettangolo a $Q$, si conclude la dimostrazione.
:::

Quindi la risposta alla domanda iniziale è sì. La L e il quadrato di lato $\sqrt3$ hanno la stessa area, quindi un certo taglio della L in un numero finito di triangoli dà pezzi che formano il quadrato. La dimostrazione dice perfino come trovare i pezzi, ma ne usa molti. Chi costruisce puzzle ha trovato tagli con pochi pezzi per molte coppie di figure.

::: remark rem:ara-hilbert-third (Il terzo problema di Hilbert)
La stessa cosa vale nello spazio? Due solidi formati da facce piane, con lo stesso volume: si può sempre tagliare l'uno in un numero finito di pezzi che formano l'altro? Nel 1900 David Hilbert pose questa domanda al terzo posto nella sua lista di 23 problemi per il nuovo secolo [@hilbert1902b]. Si aspettava che la risposta fosse no. Il suo allievo Max Dehn lo dimostrò nello stesso anno [@oconnor2014d; @dehn1901]. Un cubo e un tetraedro regolare con lo stesso volume non sono equiscomponibili. Dehn associò a ogni solido un secondo numero, costruito a partire dalle lunghezze degli spigoli e dagli angoli tra le facce, che tagliare e spostare non modifica. È zero per il cubo e diverso da zero per il tetraedro. Quindi nello spazio il volume non si può costruire solo con tagli e spostamenti, e il volume di una piramide richiede un limite o un assioma aggiuntivo.
:::

::: check chk:ara-bolyai
1. Un rettangolo di lati 8 cm e 2 cm viene tagliato in due metà che formano un quadrato. Quale taglio, e quanto è il lato del quadrato?
2. Nel @lem:ara-triangle-rectangle il triangolo abbia il lato maggiore di 10 cm e l'altezza relativa di 6 cm. Quanto valgono i lati del rettangolo?
3. Perché un quadrato di lato 2 cm non è equiscomponibile con un triangolo di area 5 cm²?
:::
