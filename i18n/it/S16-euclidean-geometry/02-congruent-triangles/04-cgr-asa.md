---
title: Il criterio ALA
source: content/S16-euclidean-geometry/02-congruent-triangles/04-cgr-asa.md
source_hash: "3b8ff274"
translator: agent
reviewed_by: ""
---

Due angoli di un triangolo hanno un lato in comune. Nel triangolo $ABC$ gli angoli in $A$ e in $B$ hanno tutti e due $AB$ come lato. Chiamiamo $AB$ il **lato compreso** tra gli angoli $\angle A$ e $\angle B$.

Supponi di conoscere un lato di un triangolo e gli angoli ai suoi due estremi. Disegna il lato, e disegna i due angoli ai suoi estremi, dalla stessa parte. Gli altri due lati degli angoli si incontrano in un punto, il terzo vertice. Quindi anche questa volta sembra che i dati determinino il triangolo. Questa volta possiamo dimostrarlo a partire da LAL.

::: theorem thm:cgr-asa (ALA)
Siano $ABC$ e $DEF$ triangoli con
$$ \angle A = \angle D, \qquad AB = DE, \qquad \angle B = \angle E. $$
Allora $\triangle ABC \cong \triangle DEF$.
:::

L'idea della dimostrazione è nella @fig:cgr-asa. Non sappiamo che $AC = DF$, quindi introduciamo un punto $C'$ con questa proprietà, e poi mostriamo che $C'$ è il punto $F$.

::: figure fig:cgr-asa {fig=s16-cgr-asa width=0.87}
La dimostrazione del criterio ALA. (a) I dati: il lato $AB$ e gli angoli ai suoi estremi. (b) Il punto $C'$ sulla semiretta $DF$ con $DC' = AC$. La dimostrazione mostra che $C'$ non può trovarsi lontano da $F$ come appare nel disegno: $C' = F$.
:::

::: proof
Guarda la @fig:cgr-asa.

| Enunciato | Motivo |
| --- | --- |
| 1. Esiste un punto $C'$ sulla semiretta $DF$ con $DC' = AC$ | l'assioma del righello, @def:prf-axiom-ruler |
| 2. $\angle EDC' = \angle EDF = \angle BAC$ | $C'$ sta sulla semiretta $DF$; ipotesi |
| 3. $DE = AB$ | ipotesi |
| 4. $\triangle ABC \cong \triangle DEC'$ | LAL, @def:cgr-axiom-sas, con 1, 2 e 3 |
| 5. $\angle DEC' = \angle ABC = \angle DEF$ | parti corrispondenti del punto 4; ipotesi |
| 6. $C'$ e $F$ stanno dalla stessa parte della retta $DE$ | stanno su un'unica semiretta da $D$, @lem:prf-ray-one-side |
| 7. Le semirette $EC'$ ed $EF$ sono la stessa semiretta | punti 5 e 6: da una parte della retta $DE$ una sola semiretta da $E$ forma questo angolo con $ED$, @def:prf-axiom-protractor |
| 8. $C' = F$ | $C'$ e $F$ stanno sulla retta $DF$ e sulla retta $EF$, che si incontrano in un solo punto, @thm:prf-lines-meet-once |
| 9. $\triangle ABC \cong \triangle DEF$ | punti 4 e 8 |
:::

Al punto 8 le rette $DF$ ed $EF$ sono rette diverse, perché $D$, $E$ e $F$ sono i vertici di un triangolo.

Quindi LAL, insieme agli assiomi del Capitolo 1, dimostra il criterio ALA. D'ora in poi usiamo il criterio ALA liberamente, come LAL.

::: example ex:cgr-river
Un soldato si trova nel punto $S$ sulla riva di un fiume e vuole conoscere la larghezza $ST$ fino a un punto $T$ sulla riva opposta. Non ha strumenti. Sta dritto in piedi, con gli occhi nel punto $E$ sopra $S$, e abbassa il berretto finché il bordo della visiera è allineato con $T$. Poi si gira senza cambiare l'inclinazione della testa, e osserva il punto $U$ della sua riva che ora è allineato con il bordo della visiera. Misura a passi la distanza $SU$: è la larghezza del fiume.

Perché funziona? Il terreno è piano e il soldato sta dritto, quindi $\angle EST = \angle ESU = 90^\circ$. La sua inclinazione è la stessa, quindi $\angle SET = \angle SEU$. Il lato $ES$ è comune, ed è il lato compreso tra i due angoli in $E$ e in $S$. Per il criterio ALA, $\triangle EST \cong \triangle ESU$, con $E \to E$, $S \to S$ e $T \to U$. Quindi $ST = SU$.
:::

Esiste un quarto criterio, AAL, con due angoli e un lato che non è compreso tra i due. Anche questo è vero, ma la sua dimostrazione richiede la somma degli angoli di un triangolo, e il Capitolo 3 la dimostra. Per ora, un lato non compreso non ci basta.

::: check chk:cgr-asa
1. Nel triangolo $KLM$, indica il lato compreso tra gli angoli $\angle K$ e $\angle M$.
2. Nei triangoli $ABC$ e $PQR$ sappiamo che $\angle B = \angle Q$, $BC = QR$ e $\angle C = \angle R$. Scrivi la congruenza che il criterio ALA fornisce.
3. Nella dimostrazione del criterio ALA, perché abbiamo bisogno di $C'$ sulla semiretta $DF$, e non in un punto qualsiasi della retta $DF$?
:::
