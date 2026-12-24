---
title: I criteri LAL e LLL
source: content/S16-euclidean-geometry/06-similar-triangles/04-smr-sas-sss.md
source_hash: "60e8cc7c"
translator: agent
reviewed_by: ""
---

Per i triangoli congruenti avevamo i criteri LAL, ALA, LLL e AAL. Per i triangoli simili, ALA e AAL si riducono ad AA, perché dei lati serve solo il rapporto, e AA determina tutti i rapporti. Gli altri due criteri hanno versioni con i rapporti al posto dei lati uguali.

::: theorem thm:smr-sas (Il criterio LAL per i triangoli simili)
Se $\angle A = \angle D$ e
$$ \frac{DE}{AB} = \frac{DF}{AC} , $$
allora $\triangle ABC \sim \triangle DEF$.
:::

::: proof
Sia $k = DE / AB = DF / AC$. Se $k = 1$, i triangoli sono congruenti per LAL (@def:cgr-axiom-sas). Altrimenti, come nella dimostrazione del @thm:smr-aa, possiamo dare i nomi ai triangoli in modo che $k < 1$. Sia $B'$ il punto del lato $AB$ tale che $AB' = DE$, e $C'$ il punto del lato $AC$ tale che $AC' = DF$; entrambi esistono per l'assioma del righello, perché $DE < AB$ e $DF < AC$. Allora
$$ \frac{AB'}{AB} = \frac{DE}{AB} = k = \frac{DF}{AC} = \frac{AC'}{AC} , $$
quindi $B'C'$ è parallela a $BC$ per l'inverso di Talete (@thm:smr-intercept-converse). Per il @lem:smr-parallel-similar, $\triangle AB'C' \sim \triangle ABC$.

I triangoli $AB'C'$ e $DEF$ hanno $AB' = DE$, $AC' = DF$ e gli angoli uguali in $A$ e $D$ compresi tra questi lati, quindi $\triangle AB'C' \cong \triangle DEF$ per LAL. Il triangolo $DEF$ ha gli stessi angoli e gli stessi lati di $AB'C'$, e $AB'C'$ è simile ad $ABC$, quindi $\triangle ABC \sim \triangle DEF$.
:::

L'ultimo passo usa un fatto elementare: se un triangolo è congruente a un secondo, e il secondo è simile a un terzo, allora il primo è simile al terzo. I triangoli congruenti hanno angoli uguali e lati uguali, quindi gli angoli e i rapporti della definizione passano subito dall'uno all'altro. L'@exr:smr-equivalence chiede l'elenco completo di fatti di questo tipo.

::: theorem thm:smr-sss (Il criterio LLL per i triangoli simili)
Se
$$ \frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA} , $$
allora $\triangle ABC \sim \triangle DEF$.
:::

::: proof
Sia $k$ il rapporto comune. Se $k = 1$, i triangoli sono congruenti per LLL (@thm:cgr-sss). Altrimenti possiamo dare i nomi  in modo che $k < 1$, e poniamo i punti $B'$ su $AB$ e $C'$ su $AC$ con $AB' = DE$ e $AC' = DF$, come nella dimostrazione del @thm:smr-sas. Di nuovo $AB'/AB = k = AC'/AC$, quindi $B'C'$ è parallela a $BC$, e $\triangle AB'C' \sim \triangle ABC$ con rapporto $k$. In particolare $B'C' = k \cdot BC = EF$. Ora i triangoli $AB'C'$ e $DEF$ hanno tre coppie di lati uguali, quindi sono congruenti per LLL, e come prima $\triangle ABC \sim \triangle DEF$.
:::

In entrambe le dimostrazioni la copia $AB'C'$ è simile ad $ABC$ grazie al taglio parallelo, e poi congruente a $DEF$ grazie a un criterio del Capitolo 2. Questo è l'intero metodo del capitolo.

::: example ex:smr-sss-test
I triangoli con lati 4, 6, 8 e 6, 9, 12 sono simili? Con i lati in ordine crescente, i rapporti sono $6/4 = 9/6 = 12/8 = 1.5$, quindi sono simili per il @thm:smr-sss, facendo corrispondere i lati più corti. I triangoli con lati 4, 6, 8 e 6, 9, 13 non sono simili. Se lo fossero, la corrispondenza manderebbe il lato maggiore nel lato maggiore, perché il lato maggiore è opposto all'angolo maggiore (@thm:iso-larger-side). Ma $13/8 \ne 1.5$.
:::

::: example ex:smr-sas-crossed
In un triangolo $ABC$, $AB = 12$ e $AC = 9$. Il punto $D$ sta su $AC$ con $AD = 3$, ed $E$ sta su $AB$ con $AE = 4$. I triangoli $ADE$ e $ABC$ condividono l'angolo in $A$. Con la corrispondenza $D \to B$, $E \to C$ i rapporti dei lati in $A$ sono $AD / AB = 3/12$ e $AE / AC = 4/9$, che sono diversi. Con la corrispondenza $D \to C$, $E \to B$ sono $AD / AC = 3/9 = 1/3$ e $AE / AB = 4/12 = 1/3$. L'angolo in $A$ è comune, quindi $\triangle ADE \sim \triangle ACB$ per il @thm:smr-sas, con rapporto $\tfrac{1}{3}$. Quindi $DE = \tfrac{1}{3} BC$, benché $DE$ non sia parallelo a $BC$.
:::

## Criteri che non funzionano

Non ogni insieme di condizioni è un criterio. Per i triangoli congruenti, due lati e un angolo non compreso tra loro non determinano il triangolo (@pit:cgr-ssa). Lo stesso esempio invalida la versione con i rapporti.

::: pitfall pit:smr-ssa (LLA non è un criterio per i triangoli simili)
Sia $D$ un punto di $AB$ nella @fig:smr-converse-fail. I triangoli $ADE$ e $ADE'$ hanno il lato comune $AD$, l'angolo comune in $A$, e $DE = DE'$. Quindi i due lati $AD$, $DE$ e l'angolo in $A$, non compreso tra questi, coincidono, e i rapporti di questi lati sono 1. Ma $AE \ne AE'$, quindi i triangoli non sono congruenti. Non sono nemmeno simili con la corrispondenza $A \to A$, $D \to D$, $E \to E'$, perché quella corrispondenza ha rapporto $AD / AD = 1$, e triangoli simili con rapporto 1 sono congruenti.
:::

Per i triangoli, gli angoli determinano i rapporti dei lati (@thm:smr-aa), e i rapporti determinano gli angoli (@thm:smr-sss). Per i poligoni con più lati, nessuna delle due affermazioni è vera.

::: pitfall pit:smr-polygons (Angoli uguali non rendono i poligoni simili)
Due poligoni sono simili quando i loro vertici corrispondono in modo che gli angoli corrispondenti siano uguali e i lati corrispondenti stiano nello stesso rapporto. Nella @fig:smr-not-similar (a) il quadrato e il rettangolo hanno angoli uguali, ma i lati del quadrato sono $1, 1, 1, 1$ e quelli del rettangolo $2, 1, 2, 1$, quindi i rapporti non sono uguali. In (b) il quadrato e il rombo hanno lati uguali, ma gli angoli del rombo sono $60^\circ$ e $120^\circ$. Un triangolo è rigido: tre aste unite agli estremi formano un telaio che non può cambiare forma. Quattro aste a forma di quadrato, invece, si possono spingere fino a farne un rombo. Ecco perché cancelli e tetti hanno barre diagonali.
:::

::: figure fig:smr-not-similar {fig=s16-smr-not-similar width=0.75}
(a) Un quadrato e un rettangolo che non è un quadrato hanno gli stessi angoli, tutti angoli retti. (b) Un quadrato e un rombo hanno tutti e quattro i lati nello stesso rapporto, ma i loro angoli sono diversi.
:::

::: check chk:smr-sas-sss
1. Un triangolo ha lati 5, 7, 10. È simile al triangolo con lati 15, 21, 30? Al triangolo con lati 10, 14, 21?
2. Nei triangoli $ABC$ e $DEF$, $\angle B = \angle E$, $AB = 4$, $BC = 6$, $DE = 6$ ed $EF = 9$. Sono simili? Quale criterio si applica?
3. Due rettangoli misurano 3 per 5 e 6 per 10. Sono simili? E 3 per 5 e 5 per 7?
4. Quale criterio del Capitolo 2 usa la dimostrazione del @thm:smr-sss?
:::
