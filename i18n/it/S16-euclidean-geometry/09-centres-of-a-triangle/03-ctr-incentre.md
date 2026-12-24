---
title: L'incentro
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/03-ctr-incentre.md
source_hash: "6440b117"
translator: agent
reviewed_by: ""
---

Un agricoltore ha un campo a forma di triangolo e vuole scavarci lo stagno rotondo più grande possibile. Il centro di uno stagno così deve essere equidistante dai tre lati. Per il teorema della bisettrice del Capitolo 4 (@thm:iso-angle-bisector), un punto equidistante da due lati sta sulla bisettrice dell'angolo che formano. Ci chiediamo allora se le tre bisettrici di un triangolo si incontrino (@fig:ctr-incentre). Il Capitolo 4 ha avviato questa dimostrazione nell'@ex:iso-incentre-preview, e ha lasciato aperto un passo: la condizione sui piedi nella parte (b) del teorema.

::: theorem thm:ctr-incentre (Le bisettrici sono concorrenti)
Le bisettrici dei tre angoli di un triangolo $ABC$ si incontrano in un punto $I$ interno al triangolo. I piedi $X$, $Y$, $Z$ delle perpendicolari da $I$ alle rette $BC$, $CA$, $AB$ stanno sui lati $BC$, $CA$, $AB$, e $IX = IY = IZ$.
:::

::: figure fig:ctr-incentre {fig=s16-ctr-incentre width=0.57}
Le bisettrici degli angoli, tratteggiate, si incontrano in $I$. I piedi $X$, $Y$, $Z$ delle perpendicolari da $I$ stanno sui lati, e la circonferenza di centro $I$ che passa per questi piedi tocca ogni lato in un punto.
:::

::: proof
Un triangolo ha al massimo un angolo non acuto (@cor:pll-one-obtuse). Diamo i nomi ai vertici in modo che $\angle A < 90^\circ$. Possiamo farlo, perché l'enunciato non cambia se scambiamo i nomi.

La bisettrice di $\angle B$ è una semiretta interna all'angolo $\angle ABC$, quindi incontra il lato $AC$ in un punto $D$ compreso tra $A$ e $C$ (@lem:ctr-crossbar). Allo stesso modo, la bisettrice di $\angle C$ incontra il lato $AB$ in un punto $E$ compreso tra $A$ e $B$. Per il @lem:ctr-cevians-cross, i segmenti $BD$ e $CE$ si incontrano in un punto $I$ interno all'angolo $\angle BAC$, compreso tra $B$ e $D$ e tra $C$ ed $E$.

Il punto $I$ sta sulla bisettrice di $\angle B$ e $I \ne B$. Per il @thm:iso-angle-bisector (a), il piede $Z$ sta sulla semiretta $BA$, il piede $X$ sta sulla semiretta $BC$, e $IZ = IX$. Allo stesso modo, al vertice $C$, il piede $X$ sta sulla semiretta $CB$, il piede $Y$ sta sulla semiretta $CA$, e $IX = IY$. Quindi $IY = IZ$.

Ora guardiamo il vertice $A$. Il punto $I$ è interno all'angolo $\angle BAC$, e $\angle BAC < 90^\circ$. Per l'@exr:iso-feet-on-arms, i piedi $Z$ e $Y$ stanno sulle semirette $AB$ e $AC$ e sono diversi da $A$. Queste sono le condizioni del @thm:iso-angle-bisector (b), e $IY = IZ$, quindi $I$ sta sulla bisettrice di $\angle A$.

Infine, $X$ sta sulla semiretta $BC$ e sulla semiretta $CB$, quindi sta sul segmento $BC$. Allo stesso modo, $Y$ sta sul lato $CA$ e $Z$ sul lato $AB$. Il punto $I$ è compreso tra $B$ e $D$, quindi sta dalla parte di $BC$ che contiene $A$ (@lem:prf-ray-one-side), e analogamente per gli altri due lati: $I$ è interno al triangolo.
:::

Nella scelta dei nomi abbiamo usato l'osservazione del Capitolo 4 (@rem:iso-feet). Per un angolo ottuso, i piedi di un punto interno possono cadere fuori dai lati. In un triangolo, due dei tre angoli sono acuti, e la dimostrazione applica la parte (b) solo a un angolo acuto.

::: definition def:ctr-incentre (Incentro e circonferenza inscritta)
Il punto $I$ del @thm:ctr-incentre è l'**incentro** del triangolo $ABC$. La circonferenza di centro $I$ e raggio $r = IX$ è la **circonferenza inscritta** del triangolo, e $r$ è il raggio della circonferenza inscritta.
:::

La circonferenza inscritta tocca ogni lato in un punto, e il resto del lato sta fuori. Consideriamo il lato $BC$. Il suo punto $X$ sta sulla circonferenza. Per ogni altro punto $P$ della retta $BC$ si ha $IP > IX$ per il @thm:iso-shortest, quindi $P$ è esterno alla circonferenza. Quindi la retta $BC$ incontra la circonferenza inscritta in un punto solo: è una tangente alla circonferenza (@def:cir-tangent). La circonferenza inscritta risponde alla domanda dell'agricoltore: nessuna circonferenza più grande entra nel triangolo (@exr:ctr-largest-circle).

## Il raggio della circonferenza inscritta e l'area

L'incentro divide il triangolo in tre triangoli $IBC$, $ICA$ e $IAB$. Ciascuno ha per base un lato di $ABC$ e altezza $r$, perché i piedi $X$, $Y$, $Z$ stanno sui lati. Scrivi $a = BC$, $b = CA$ e $c = AB$. L'area di $ABC$ è la somma delle tre aree (S7; il Capitolo 10 lo dimostra dagli assiomi dell'area), quindi
$$ \operatorname{area}(ABC) = \tfrac{1}{2} a r + \tfrac{1}{2} b r + \tfrac{1}{2} c r = \tfrac{1}{2} (a + b + c)\, r . $$
Con il semiperimetro $s = \tfrac{1}{2}(a + b + c)$ questa si scrive $\operatorname{area}(ABC) = r s$.

::: example ex:ctr-inradius (Il raggio della circonferenza inscritta di un triangolo rettangolo)
Il triangolo di lati 3, 4 e 5 cm ha un angolo retto fra i lati 3 e 4, quindi la sua area è $\tfrac{1}{2} \cdot 3 \cdot 4 = 6\ \text{cm}^2$. Il suo semiperimetro è $s = 6$ cm, quindi $r = 6 / 6 = 1$ cm. La circonferenza inscritta ha diametro 2 cm.
:::

::: example ex:ctr-angle-bic (L'angolo nell'incentro)
Nel triangolo $ABC$, sia $\angle A = 50^\circ$. Nel triangolo $IBC$, gli angoli in $B$ e $C$ sono $\tfrac{1}{2} \angle B$ e $\tfrac{1}{2} \angle C$, quindi
$$ \angle BIC = 180^\circ - \tfrac{1}{2} (\angle B + \angle C) = 180^\circ - \tfrac{1}{2} (180^\circ - 50^\circ) = 115^\circ . $$
Per ogni triangolo, gli stessi passi danno $\angle BIC = 90^\circ + \tfrac{1}{2} \angle A$.
:::

::: check chk:ctr-incentre
1. Un triangolo ha area $30\ \text{cm}^2$ e perimetro 30 cm. Trova il suo raggio della circonferenza inscritta.
2. Nella dimostrazione del @thm:ctr-incentre, perché scegliamo il vertice $A$ in modo che $\angle A < 90^\circ$?
3. Se $\angle A = 80^\circ$, trova $\angle BIC$.
4. La circonferenza inscritta e la circonferenza circoscritta di un triangolo: quale passa per i vertici, e quale tocca i lati?
:::
