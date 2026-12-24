---
title: Il modo più breve per raggiungere una retta
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/04-iso-shortest.md
source_hash: "be462e22"
translator: agent
reviewed_by: ""
---

Sei in un campo, nel punto $P$, e poco lontano passa una strada rettilinea $\ell$. In che direzione conviene andare per arrivare prima alla strada? Chiunque cammina perpendicolarmente alla strada. Questa sezione dimostra che questa scelta è quella giusta e usa il risultato per definire la distanza da un punto a una retta. Poi dimostra un criterio di congruenza per i triangoli rettangoli che ci servirà nel resto del capitolo.

Per un punto $P$ e una retta $\ell$ esiste esattamente una retta per $P$ perpendicolare a $\ell$: per il @thm:pll-perpendicular-exists quando $P$ non sta su $\ell$, e per il @thm:prf-perpendicular-unique quando ci sta.

::: definition def:iso-foot (Piede della perpendicolare)
Sia $P$ un punto che non sta sulla retta $\ell$. La perpendicolare a $\ell$ per $P$ incontra $\ell$ in un punto $F$, il **piede della perpendicolare** da $P$ a $\ell$. Se $P$ appartiene a $\ell$, il suo piede è $P$ stesso.
:::

Nella @fig:iso-shortest, $F$ è il piede della perpendicolare da $P$ e $Q$ è un altro punto di $\ell$.

::: figure fig:iso-shortest {fig=s16-iso-shortest width=0.55}
$F$ è il piede della perpendicolare da $P$ a $\ell$. Per ogni altro punto $Q$ di $\ell$, il triangolo $PFQ$ ha un angolo retto in $F$, quindi $PQ > PF$.
:::

::: theorem thm:iso-shortest (La perpendicolare è il segmento più breve)
Sia $P$ un punto che non sta sulla retta $\ell$ e sia $F$ il piede della perpendicolare da $P$ a $\ell$. Allora $PQ > PF$ per ogni punto $Q \ne F$ di $\ell$.
:::

::: proof
Sia $Q \ne F$ un punto di $\ell$, come nella @fig:iso-shortest. I punti $P$, $F$ e $Q$ non sono allineati, perché la retta $PF$ incontra $\ell$ solo in $F$ (@thm:prf-lines-meet-once). Nel $\triangle PFQ$ l'angolo in $F$ è retto, quindi $PQ$ è l'ipotenusa e per il @cor:iso-longest-side si ha $PQ > PF$.
:::

Quindi, tra tutti i segmenti da $P$ a un punto di $\ell$, il più breve è $PF$, e solo lui. Questo giustifica una definizione.

::: definition def:iso-distance-to-line (Distanza da un punto a una retta)
La **distanza di un punto da una retta**, di $P$ da $\ell$, è la lunghezza $PF$, dove $F$ è il piede della perpendicolare da $P$ a $\ell$. La chiamiamo anche distanza da $P$ a $\ell$. È 0 quando $P$ appartiene a $\ell$.
:::

::: example ex:iso-road (La strada e il campo)
Una casa $P$ dista 120 m da una strada rettilinea, misurati lungo la perpendicolare $PF$. Un sentiero da $P$ al punto $Q$ della strada che dista 50 m da $F$ è più lungo di 120 m, per il @thm:iso-shortest. Per il teorema di Pitagora (S12) è $\sqrt{120^2 + 50^2} = 130$ m. Il Capitolo 7 dimostra il teorema di Pitagora dai nostri assiomi; qui ci serve solo che sia più lungo.
:::

::: pitfall pit:iso-slanted-distance (Misurare lungo un segmento obliquo)
La distanza da un punto a una retta si misura lungo la perpendicolare. Uno studente che misura la distanza da $P$ a $\ell$ lungo un segmento obliquo $PQ$ ottiene un numero troppo grande, per il @thm:iso-shortest. Allo stesso modo, la distanza tra due rette parallele si misura lungo una perpendicolare comune. L'altezza di un triangolo si misura lungo la perpendicolare da un vertice alla retta del lato opposto, non lungo un lato.
:::

## Triangoli rettangoli con ipotenuse uguali

Due lati e un angolo non compreso tra loro non determinano sempre un triangolo: LLA non è un criterio di congruenza (@pit:cgr-ssa). Esiste un'eccezione importante. Quando l'angolo è retto, il lato opposto è l'ipotenusa e i dati determinano il triangolo.

::: theorem thm:iso-rhs (Criterio ipotenusa-cateto)
Siano $ABC$ e $DEF$ triangoli con angoli retti in $C$ e $F$. Se $AB = DE$ e $AC = DF$, allora $\triangle ABC \cong \triangle DEF$, con $A \leftrightarrow D$, $B \leftrightarrow E$, $C \leftrightarrow F$.
:::

Il criterio si chiama IC, da «ipotenusa-cateto». La @fig:iso-rhs mostra la costruzione nella sua dimostrazione.

::: figure fig:iso-rhs {fig=s16-iso-rhs width=0.85}
(a) Il triangolo rettangolo $ABC$. (b) Il triangolo rettangolo $DEF$, con $DE = AB$ e $DF = AC$. Il punto $G$ sulla semiretta opposta a $FE$ soddisfa $FG = CB$, quindi $\triangle DFG$ è una copia di $\triangle ACB$ e $\triangle DEG$ è isoscele.
:::

::: proof
Sulla semiretta opposta a $FE$ scegli il punto $G$ con $FG = CB$ (Assioma 2), come nella @fig:iso-rhs. Gli angoli $\angle DFE$ e $\angle DFG$ formano una coppia di angoli adiacenti, e $\angle DFE = 90^\circ$, quindi $\angle DFG = 90^\circ$.

| Enunciato | Motivo |
| --- | --- |
| 1. $DF = AC$, $\angle DFG = \angle ACB$, $FG = CB$ | Ipotesi, angoli retti e scelta di $G$ |
| 2. $\triangle DFG \cong \triangle ACB$ | 1 e LAL (@def:cgr-axiom-sas) |
| 3. $DG = AB = DE$ | 2 e l'ipotesi $AB = DE$ |
| 4. $\angle G = \angle E$ | 3 e il @thm:cgr-base-angles nel $\triangle DEG$ |
| 5. $\triangle DFG \cong \triangle DFE$ | 4, gli angoli retti in $F$ e $DG = DE$: AAL (@thm:pll-aas) |
| 6. $\triangle ABC \cong \triangle DEF$ | 2 e 5, con $A \leftrightarrow D$, $C \leftrightarrow F$, $B \leftrightarrow G \leftrightarrow E$ |
:::

La riga 5 usa il criterio AAL del Capitolo 3: due angoli, $\angle G$ e l'angolo retto, e il lato $DG$ opposto all'angolo retto. Quando il Capitolo 7 avrà dimostrato il teorema di Pitagora, si avrà una seconda dimostrazione del criterio IC: i terzi lati sono $\sqrt{AB^2 - AC^2}$ e $\sqrt{DE^2 - DF^2}$, quindi sono uguali, e il criterio LLL dà la congruenza.

::: example ex:iso-rhs-use (Distanze uguali da un punto)
Due punti $F$ e $G$ della retta $\ell$ sono equidistanti da un punto $P$ non appartenente a $\ell$: $PF = PG$. Sia $H$ il piede della perpendicolare da $P$. Allora $\triangle PHF$ e $\triangle PHG$ hanno angoli retti in $H$, ipotenuse uguali $PF = PG$ e il lato comune $PH$. Per il @thm:iso-rhs sono congruenti, quindi $HF = HG$. Il piede della perpendicolare è il punto medio di $FG$.
:::

::: check chk:iso-shortest
1. Un punto $P$ dista 5 cm da una retta $\ell$. Un segmento da $P$ a un punto di $\ell$ può essere lungo 4 cm? Due segmenti diversi da $P$ a $\ell$ possono essere lunghi 5 cm?
2. Due triangoli rettangoli hanno ipotenuse di 13 cm e un cateto di 5 cm ciascuno. Sono congruenti? Indica il criterio.
3. Due triangoli rettangoli hanno cateti di 5 cm e 12 cm e di 12 cm e 5 cm. Sono congruenti? Indica il criterio.
:::
