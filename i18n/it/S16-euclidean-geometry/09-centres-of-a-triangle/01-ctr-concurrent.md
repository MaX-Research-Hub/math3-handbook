---
title: Rette per un punto
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/01-ctr-concurrent.md
source_hash: "83cebf6f"
translator: agent
reviewed_by: ""
---

Due rette diverse si incontrano in al massimo un punto (@thm:prf-lines-meet-once). Se non sono parallele, si incontrano in esattamente un punto. Con tre rette ci sono più casi. Possono essere tre parallele, oppure due parallele e una retta che le attraversa entrambe. Se nessuna due di loro sono parallele, ogni coppia si incontra, e i tre punti d'incontro possono essere tre punti diversi oppure un solo punto.

::: definition def:ctr-concurrent (Rette concorrenti)
Tre o più rette sono **concorrenti** se un punto appartiene a tutte.
:::

Tre rette disegnate a caso sono quasi mai concorrenti. I tre punti d'incontro formano un piccolo triangolo. Quindi un enunciato che afferma che tre rette di un triangolo sono concorrenti è un enunciato forte, e richiede una dimostrazione.

::: pitfall pit:ctr-drawing (Un disegno che sembra mostrare un punto comune)
Una linea di matita è larga circa 0.3 mm. Tre linee possono mancare un punto di 0.1 mm e su carta sembrano comunque passare per un punto. Disegna un triangolo con $AB = 7$ cm, $BC = 8$ cm e $CA = 9$ cm. Segna il punto medio $D$ di $BC$, il punto medio $E$ di $CA$ e il punto $F$ di $AB$ con $AF = 3.6$ cm. I segmenti $AD$, $BE$ e $CF$ sembrano incontrarsi in un punto. Non lo fanno: formano un piccolo triangolo con lati inferiori a 1 mm. Con $AF = 3.5$ cm si incontrano davvero, per il @thm:ctr-centroid. Un disegno suggerisce un teorema. Solo una dimostrazione lo decide.
:::

## Il metodo

Ogni dimostrazione in questo capitolo ha la stessa struttura.

::: remark rem:ctr-method (Come dimostrare che tre rette sono concorrenti)
Siano $\ell$, $m$ e $n$ le tre rette. Prima dimostra che $\ell$ e $m$ si incontrano, in un punto $P$. Poi dimostra che $P$ appartiene a $n$. Per il secondo passo, usa una proprietà che caratterizza i punti di $n$. Se $n$ è un asse del segmento, dimostra che $P$ è equidistante dai due estremi del segmento. Se $n$ è una bisettrice, dimostra che $P$ è equidistante dai lati dell'angolo. Allora i teoremi del Capitolo 4 pongono $P$ su $n$.
:::

Il primo passo è facile da dimenticare. Due rette in una figura sembrano incontrarsi, ma si incontrano solo se non sono parallele, e in una dimostrazione questo richiede un motivo. Per le rette condotte dai vertici di un triangolo vogliamo anche sapere che si incontrano all'interno del triangolo. I due lemmi seguenti forniscono questo risultato. Usano solo gli assiomi del Capitolo 1, attraverso il teorema di Pasch (@exr:prf-pasch). Puoi accettarli alla prima lettura e tornare alle loro dimostrazioni più tardi.

## Due lemmi sulle rette dentro un triangolo

Il primo lemma afferma che una semiretta interna a un angolo attraversa ogni segmento che unisce i due lati dell'angolo.

::: lemma lem:ctr-crossbar (Una semiretta interna a un angolo)
Sia $ABC$ un triangolo e sia $D$ un punto interno all'angolo $\angle BAC$. Allora la semiretta $AD$ incontra il segmento $BC$ in un punto compreso tra $B$ e $C$.
:::

::: proof
Per l'assioma del righello esiste un punto $E$ sulla retta $AC$ con $A$ compreso tra $C$ ed $E$. La retta $AD$ incontra il lato $CE$ del triangolo $BCE$ in $A$. Non passa per $B$, $C$ né $E$: il punto $D$ non appartiene alle rette $AB$ e $AC$, quindi la retta $AD$ è diversa da entrambe. Per il teorema di Pasch, la retta $AD$ incontra il lato $BC$ oppure il lato $BE$ in un punto $X$.

Supponi che $X$ appartenga al lato $BE$. Allora $X \ne E$, perché la retta $AD$ incontra la retta $AC$ solo in $A$. Per il @lem:prf-ray-one-side, applicato in $E$ sulla retta $AC$, il punto $X$ sta dalla parte di $AC$ che contiene $B$. Anche il punto $D$ sta da quel lato, quindi $X$ appartiene alla semiretta $AD$. Il punto $E$ appartiene alla semiretta opposta rispetto ad $AC$, quindi per lo stesso lemma applicato in $A$ sta dal lato opposto rispetto ad $AB$ rispetto a $C$. Per il lemma applicato in $B$, il punto $X$ del segmento $BE$ sta pure da quel lato. Ma la semiretta $AD$ sta dalla parte di $AB$ che contiene $C$. Questo è una contraddizione.

Quindi $X$ appartiene al lato $BC$, e $X \ne B, C$. Per il @lem:prf-ray-one-side applicato in $B$, il punto $X$ sta dalla parte di $AB$ che contiene $C$, e lo stesso valgono per i punti della semiretta $AD$. I punti della semiretta opposta stanno dal lato opposto. Quindi $X$ appartiene alla semiretta $AD$.
:::

La bisettrice dell'angolo $B$ di un triangolo $ABC$ è una semiretta interna all'angolo $\angle ABC$. Per il lemma essa incontra il lato opposto $AC$ in un punto compreso tra $A$ e $C$. Il teorema della bisettrice del Capitolo 6 (@thm:smr-angle-bisector) ha usato questo fatto senza dimostrarlo.

Il secondo lemma afferma che due segmenti condotti da due vertici da parti opposte si attraversano (@fig:ctr-cevians).

::: lemma lem:ctr-cevians-cross (Due segmenti condotti da due vertici si attraversano)
Sia $ABC$ un triangolo, sia $D$ un punto compreso tra $A$ e $C$ e sia $E$ un punto compreso tra $A$ e $B$. Allora i segmenti $BD$ e $CE$ si incontrano in un punto $I$ che è compreso tra $B$ e $D$ e tra $C$ ed $E$. Il punto $I$ è interno all'angolo $\angle BAC$.
:::

::: figure fig:ctr-cevians {fig=s16-ctr-cevians width=0.49}
$D$ appartiene al lato $AC$ ed $E$ appartiene al lato $AB$. I segmenti $BD$ e $CE$ si attraversano nel punto $I$ interno al triangolo.
:::

::: proof
La retta $CE$ incontra il lato $AB$ del triangolo $ABD$ in $E$. Non passa per $A$ né per $B$, perché incontra la retta $AB$ solo in $E$, e non passa per $D$, perché incontra la retta $AC$ solo in $C$. Per il teorema di Pasch, essa incontra il lato $AD$ oppure il lato $BD$. Il lato $AD$ appartiene alla retta $AC$, che incontra la retta $CE$ solo in $C$, e $C$ non è compreso tra $A$ e $D$. Quindi la retta $CE$ incontra il segmento $BD$ in un punto $I$ compreso tra $B$ e $D$.

Lo stesso ragionamento per il triangolo $ACE$ e la retta $BD$ dà un punto $I'$ compreso tra $C$ ed $E$ sulla retta $BD$. Sia $I$ che $I'$ appartengono alle rette $BD$ e $CE$, che sono rette diverse. Per il @thm:prf-lines-meet-once, $I = I'$.

Per l'ultima affermazione, $D$ sta dalla parte di $AB$ che contiene $C$ (@lem:prf-ray-one-side), e il segmento $DI$ non incontra la retta $AB$. Quindi $I$ sta dalla parte di $AB$ che contiene $C$. Allo stesso modo, $I$ è compreso tra $C$ ed $E$, quindi sta dalla parte di $AC$ che contiene $B$. Per la @def:prf-angle, $I$ è interno all'angolo $\angle BAC$.
:::

::: check chk:ctr-concurrent
1. Sono date tre rette e nessuna due di loro è parallela. Quanti punti possono appartenere a due delle rette?
2. Nel @rem:ctr-method, perché non basta mostrare in un disegno che il punto $P$ comune a $\ell$ e $m$ appartiene a $n$?
3. In un triangolo $ABC$, $E$ è il punto medio di $AB$ e $D$ è il punto medio di $AC$. Perché i segmenti $BD$ e $CE$ si attraversano?
4. Nel sistema di Hilbert l'enunciato di Pasch è un assioma. Da quale assioma di questo libro il Capitolo 1 lo ha dimostrato?
:::
