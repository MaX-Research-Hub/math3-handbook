---
title: I primi teoremi
source: content/S16-euclidean-geometry/01-what-is-a-proof/05-prf-first-theorems.md
source_hash: "642c5811"
translator: agent
reviewed_by: ""
---

Ora abbiamo quattro assiomi e possiamo dimostrare i nostri primi teoremi. Una dimostrazione si può scrivere in frasi, come nella @sec:prf-ruler. Mentre impari, una tabella con due colonne mette in vista ogni motivo.

::: definition def:prf-two-column (Dimostrazione su due colonne)
Una **dimostrazione su due colonne** inizia con i dati (Ipotesi), l'enunciato da dimostrare (Tesi) e una figura. Poi segue una tabella. Ogni riga ha un enunciato a sinistra e il suo motivo a destra. Un motivo è un dato, un assioma, una definizione, un teorema già dimostrato, oppure righe precedenti con una regola di logica o di algebra. L'ultima riga è l'enunciato da dimostrare.
:::

## Angoli opposti al vertice

::: figure fig:prf-vertical {fig=s16-prf-vertical width=0.45}
Le rette $AB$ e $CD$ si incontrano in $O$. Gli angoli 1 e 3 sono angoli opposti al vertice, e l'angolo 2 forma con ciascuno di essi una coppia di angoli adiacenti.
:::

::: theorem thm:prf-vertical-angles (Gli angoli opposti al vertice sono uguali)
Se due angoli sono opposti al vertice, allora sono uguali.
:::

::: proof
Ipotesi: le rette $AB$ e $CD$ si incontrano in $O$, con $O$ compreso tra $A$ e $B$ e tra $C$ e $D$, come nella @fig:prf-vertical. Scrivi $\angle 1 = \angle AOC$, $\angle 2 = \angle COB$ e $\angle 3 = \angle BOD$.

Tesi: $\angle 1 = \angle 3$.

| Enunciato | Motivo |
| --- | --- |
| 1. $OA$ e $OB$ sono semirette opposte | Ipotesi, e @def:prf-segment-ray |
| 2. $\angle 1 + \angle 2 = 180^\circ$ | 1, e Assioma 4 (d): una coppia di angoli adiacenti |
| 3. $OC$ e $OD$ sono semirette opposte | Ipotesi, e @def:prf-segment-ray |
| 4. $\angle 2 + \angle 3 = 180^\circ$ | 3, e Assioma 4 (d): una coppia di angoli adiacenti |
| 5. $\angle 1 + \angle 2 = \angle 2 + \angle 3$ | 2 e 4: entrambi valgono $180^\circ$ |
| 6. $\angle 1 = \angle 3$ | 5: sottrai $\angle 2$ da entrambi i membri |

La stessa dimostrazione, con $\angle 3$ al posto di $\angle 1$, mostra che $\angle 2 = \angle AOD$, il quarto angolo in $O$.
:::

Ecco la stessa dimostrazione in frasi: l'angolo 2 forma una coppia di angoli adiacenti con l'angolo 1 e con l'angolo 3, quindi sia $\angle 1$ sia $\angle 3$ valgono $180^\circ - \angle 2$. La dimostrazione in frasi è più breve, ma ha gli stessi motivi. Dal Capitolo 6 in poi, la maggior parte delle dimostrazioni del libro è in frasi.

::: example ex:prf-vertical-numbers (Usare il teorema)
Due rette si incontrano e uno dei quattro angoli è di $38^\circ$. L'angolo opposto al vertice è di $38^\circ$ per il @thm:prf-vertical-angles. Gli altri due angoli formano con esso una coppia di angoli adiacenti, quindi valgono ciascuno $180^\circ - 38^\circ = 142^\circ$, per l'Assioma 4 (d).
:::

## Una dimostrazione per assurdo

Alcuni teoremi dicono che qualcosa non può accadere. Un buon modo per dimostrarli è supporre che accada e arrivare a un enunciato che contraddice un assioma o un teorema. Allora l'ipotesi è falsa. Questa è una dimostrazione per assurdo. Ne hai incontrata una in S12, Capitolo 8, dove si dimostrava che $\sqrt{2}$ non è una frazione.

::: theorem thm:prf-lines-meet-once (Due rette si incontrano al massimo in un punto)
Due rette diverse hanno al massimo un punto in comune.
:::

::: proof
Siano $\ell$ e $m$ rette diverse. Supponi, per assurdo, che abbiano due punti diversi $P$ e $Q$ in comune. Allora $\ell$ è una retta che contiene $P$ e $Q$, e lo è anche $m$. Per l'Assioma 1 (a), esiste una sola retta che contiene $P$ e $Q$, quindi $\ell = m$. Questo contraddice l'ipotesi che $\ell$ e $m$ siano diverse. Quindi l'ipotesi è falsa, e $\ell$ e $m$ hanno al massimo un punto in comune.
:::

Quindi due rette diverse si incontrano in un solo punto, oppure non si incontrano affatto. Nel secondo caso sono parallele; ne parla il Capitolo 3.

## La perpendicolare in un punto di una retta

Il teorema successivo richiede un fatto sulle due parti di una retta.

::: lemma lem:prf-ray-one-side (Una semiretta che parte da una retta sta da una parte sola)
Sia $P$ un punto di una retta $\ell$, e sia $X$ un punto non su $\ell$. Allora tutti i punti della semiretta $PX$ diversi da $P$ stanno dalla parte di $\ell$ che contiene $X$. La semiretta opposta a $PX$, senza $P$, sta dalla parte opposta.
:::

::: proof
Le rette $\ell$ e $PX$ sono diverse, perché $X$ sta su una e non sull'altra, quindi per il @thm:prf-lines-meet-once si incontrano solo in $P$. Sia $Y \ne P$ un punto della semiretta $PX$. Se $Y = X$ non c'è nulla da dimostrare. Altrimenti il segmento $XY$ giace sulla retta $PX$ e non contiene $P$, perché $P$ non è compreso tra $X$ e $Y$ (è l'origine della semiretta). Quindi il segmento $XY$ non incontra $\ell$, e per l'Assioma 3 (b), $X$ e $Y$ stanno dalla stessa parte. Per un punto $Z \ne P$ della semiretta opposta, $P$ è compreso tra $X$ e $Z$. Quindi il segmento $XZ$ incontra $\ell$ in $P$, e per l'Assioma 3 (a), $Z$ sta dall'altra parte.
:::

::: theorem thm:prf-perpendicular-unique (Una sola perpendicolare in un punto)
Sia $P$ un punto di una retta $\ell$. Esiste esattamente una retta per $P$ perpendicolare a $\ell$.
:::

::: proof
Scegli un punto $A \ne P$ su $\ell$ (Assioma 1 (b)), e scegli una delle due parti di $\ell$.

Esiste. Per l'Assioma 4 (b), esiste una semiretta $PQ$ con $Q$ nella parte scelta e $\angle APQ = 90^\circ$. Quindi la retta $PQ$ incontra $\ell$ in $P$ con un angolo retto, ed è perpendicolare a $\ell$.

È unica. Supponi, per assurdo, che $m$ e $n$ siano due rette diverse per $P$, entrambe perpendicolari a $\ell$, come nella @fig:prf-perpendicular. Per il @lem:prf-ray-one-side, ciascuna di esse ha una semiretta da $P$ nella parte scelta: una semiretta $PQ$ su $m$ e una semiretta $PR$ su $n$. Ciascuna retta forma quattro angoli con $\ell$ in $P$, e per il @thm:prf-vertical-angles e l'Assioma 4 (d), se uno di essi è di $90^\circ$, allora lo sono tutti e quattro. Quindi $\angle APQ = 90^\circ$ e $\angle APR = 90^\circ$. Queste sono due semirette nella parte scelta con lo stesso angolo rispetto a $PA$, e l'Assioma 4 (b) dice che di semirette così ce n'è una sola. Quindi le semirette $PQ$ e $PR$ coincidono, e $m = n$ per l'Assioma 1 (a). Questo contraddice l'ipotesi che $m$ e $n$ siano diverse.
:::

::: figure fig:prf-perpendicular {fig=s16-prf-perpendicular width=0.49}
Se $m$ e $n$ fossero entrambe perpendicolari a $\ell$ in $P$, le semirette $PQ$ e $PR$ dalla stessa parte di $\ell$ formerebbero entrambe un angolo di $90^\circ$ con $PA$. L'Assioma 4 (b) ammette una sola semiretta di questo tipo.
:::

Rileggi la dimostrazione: la figura mostra due rette che non possono esistere. In una dimostrazione per assurdo una figura spesso sembra sbagliata, ed è giusto che sia così: disegna l'ipotesi che la dimostrazione mostra essere falsa.

::: pitfall pit:prf-circular (Una dimostrazione che suppone ciò che deve dimostrare)
Ecco una «dimostrazione» del @thm:prf-vertical-angles.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle 1 = \angle 3$ | angoli opposti al vertice |
| 2. $\angle 1 + \angle 2 = \angle 3 + \angle 2$ | aggiungi $\angle 2$ a entrambi i membri di 1 |
| 3. $\angle 1 + \angle 2 = 180^\circ$ e $\angle 3 + \angle 2 = 180^\circ$ | coppie di angoli adiacenti |
| 4. Quindi $\angle 1 = \angle 3$ | 2 e 3 |

Ogni passo segue dal precedente, e l'ultima riga è vera. Ma la riga 1 è già l'enunciato da dimostrare, e il suo motivo «angoli opposti al vertice» è il teorema stesso. Il ragionamento gira in tondo: è corretta solo se il teorema è vero. Questo errore si chiama ragionamento circolare. Per individuarlo, leggi ogni motivo e chiediti: è un dato, un assioma, una definizione o un teorema già dimostrato? Se un motivo è il teorema stesso, o un teorema che lo richiede, la dimostrazione non vale.
:::

Un altro motivo difettoso frequente è «dalla figura». Una figura può mostrare che due rette si incontrano, o che un punto è interno a un angolo, ma solo nel caso disegnato. In questo libro un fatto di questo tipo richiede un assioma o un teorema, come il @lem:prf-ray-one-side.

::: check chk:prf-first-theorems
1. Nella @fig:prf-vertical, $\angle 2 = 3 \angle 1$. Trova tutti e quattro gli angoli in $O$.
2. Scrivi la dimostrazione del @thm:prf-lines-meet-once su due colonne.
3. Due rette si incontrano in $O$, e uno dei quattro angoli in $O$ è un angolo retto. Perché anche gli altri tre sono angoli retti?
:::
