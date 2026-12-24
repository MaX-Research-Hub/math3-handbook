---
title: Il teorema di Talete
source: content/S16-euclidean-geometry/06-similar-triangles/01-smr-intercept.md
source_hash: "71a5a802"
translator: agent
reviewed_by: ""
---

Disegna un triangolo $ABC$ e una retta parallela a $BC$ che taglia il lato $AB$ in $D$ e il lato $AC$ in $E$ (@fig:smr-intercept (a)). Misura i quattro pezzi. Trovi che $AD : DB$ e $AE : EC$ sono uguali, a parte l'errore del righello. Questa sezione lo dimostra.

::: figure fig:smr-intercept {fig=s16-smr-intercept width=0.79}
(a) La retta $DE$ è parallela a $BC$. (b) I triangoli $BDE$ e $CDE$ hanno la stessa base $DE$, e $B$ e $C$ stanno su una retta parallela alla base, quindi hanno la stessa area.
:::

## Una prima dimostrazione con le frazioni

Supponi che $AD : DB = 2 : 3$. Dividi $AB$ in 5 parti uguali, in modo che $D$ sia la fine della seconda parte, e traccia per ciascun punto di divisione una retta parallela a $BC$. Per il teorema del fascio di parallele (@thm:pgm-equal-intercepts), queste parallele dividono anche $AC$ in 5 parti uguali. La parallela per $D$ è la retta $DE$, perché esiste una sola retta parallela a $BC$ per $D$ (@def:pll-axiom-parallel). Quindi $E$ è la fine della seconda parte su $AC$, e $AE : EC = 2 : 3$.

Lo stesso ragionamento funziona quando $AD : DB = m : n$ per numeri interi qualsiasi $m$ e $n$: dividi $AB$ in $m + n$ pezzi uguali. Ma il rapporto $AD : DB$ non deve essere una frazione. Se $AD$ è la diagonale di un quadrato e $DB$ è il suo lato, allora $AD : DB = \sqrt{2} : 1$, e $\sqrt{2}$ non è una frazione. Allora nessun pezzo entra un numero intero di volte sia in $AD$ sia in $DB$, e il ragionamento non ha un pezzo da usare. Serve una dimostrazione che funzioni per ogni rapporto. Euclide ne trovò una con le aree.

## Aree dei triangoli

Scriviamo $\operatorname{area}(ABC)$ per l'area del triangolo $ABC$. Da S7, Capitolo 7, usiamo due fatti sull'area. L'area di un triangolo è metà della sua base per la sua altezza, e l'area di una figura suddivisa in due parti è la somma delle aree delle parti. Il Capitolo 10 prende il secondo fatto come assioma dell'area e dimostra il primo a partire dagli assiomi. Quella dimostrazione non usa questo capitolo, quindi possiamo usare la formula qui senza cadere in un circolo vizioso.

La prima conseguenza confronta due triangoli con la stessa altezza.

::: lemma lem:smr-same-height (Triangoli con la stessa altezza)
Se i triangoli $PQR$ e $PQ'R'$ hanno le basi $QR$ e $Q'R'$ su una retta $\ell$, e $P$ non sta su $\ell$, allora
$$ \frac{\operatorname{area}(PQR)}{\operatorname{area}(PQ'R')} = \frac{QR}{Q'R'} . $$
:::

::: proof
Sia $h$ la distanza da $P$ a $\ell$. È l'altezza di entrambi i triangoli, quindi $\operatorname{area}(PQR) = \tfrac{1}{2} \cdot QR \cdot h$ e $\operatorname{area}(PQ'R') = \tfrac{1}{2} \cdot Q'R' \cdot h$. Dividi la prima equazione per la seconda, e il fattore $\tfrac{1}{2} h$ si semplifica.
:::

La seconda conseguenza è quella che S7 ha mostrato con tre triangoli inclinati: i triangoli con la stessa base e con i vertici opposti su una retta parallela alla base hanno la stessa area. Le altezze sono uguali perché le due perpendicolari dai vertici opposti alla retta di base insieme alle due parallele formano un rettangolo, e i lati opposti di un rettangolo sono uguali (@thm:pgm-properties).

## Il teorema

::: theorem thm:smr-intercept (Teorema di Talete)
Sia $ABC$ un triangolo, sia $D$ un punto del lato $AB$ ed $E$ un punto del lato $AC$, diversi dai vertici. Se $DE$ è parallela a $BC$, allora
$$ \frac{AD}{AB} = \frac{AE}{AC} \quad \text{e} \quad \frac{AD}{DB} = \frac{AE}{EC} . $$
:::

::: proof
Guarda i triangoli $ADE$ e $ABE$. Le loro basi $AD$ e $AB$ stanno sulla retta $AB$, e hanno il vertice comune $E$, quindi il @lem:smr-same-height dà
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ABE)} = \frac{AD}{AB} . $$
 Allo stesso modo i triangoli $ADE$ e $ACD$ hanno le loro basi $AE$ e $AC$ sulla retta $AC$ e il vertice comune $D$, quindi
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ACD)} = \frac{AE}{AC} . $$
 Ora mostriamo che i due denominatori sono uguali. Il segmento $DE$ divide il triangolo $ABE$ nei triangoli $ADE$ e $BDE$, e divide il triangolo $ACD$ nei triangoli $ADE$ e $CDE$. I triangoli $BDE$ e $CDE$ nella @fig:smr-intercept (b) hanno la stessa base $DE$, e i loro vertici opposti $B$ e $C$ stanno sulla retta $BC$, che è parallela a $DE$. Quindi hanno la stessa altezza e la stessa area. Allora
$$ \operatorname{area}(ABE) = \operatorname{area}(ADE) + \operatorname{area}(BDE) = \operatorname{area}(ADE) + \operatorname{area}(CDE) = \operatorname{area}(ACD) . $$
 Le due frazioni hanno lo stesso numeratore e lo stesso denominatore, quindi $AD / AB = AE / AC$.

Per la seconda uguaglianza, scrivi $AB = AD + DB$ e $AC = AE + EC$; questo usa che $D$ è compreso tra $A$ e $B$, ed $E$ tra $A$ e $C$. Prendi i reciproci nella prima uguaglianza: $(AD + DB)/AD = (AE + EC)/AE$, cioè $1 + DB/AD = 1 + EC/AE$. Sottrai 1 e prendi di nuovo i reciproci.
:::

Niente in questa dimostrazione chiede se il rapporto sia una frazione. Le aree sono numeri, e noi dividiamo solo un numero per un altro.

::: remark rem:smr-not-fractions (Rapporti che non sono frazioni)
Perché ci interessano rapporti come $\sqrt{2}$, se nessun righello può distinguere $\sqrt{2}$ da $1.4142$? Perché il teorema è un enunciato valido per tutti i triangoli, e una dimostrazione deve coprirli tutti. La prima dimostrazione copre i rapporti che sono frazioni. Si può completare stringendo il rapporto tra frazioni. Se $AD : DB$ è compreso tra due frazioni, allora $AE : EC$ è compreso tra le stesse due frazioni. Con frazioni sempre più vicine tra loro, i due rapporti devono essere uguali. Il matematico greco Eudosso rese precisa questa idea, ed è la teoria del Libro V degli *Elementi* di Euclide [@joyce1996v]. La dimostrazione con le aree nasconde questo passaggio dentro la formula dell'area. Per un triangolo le cui misure non sono frazioni di un'unità, la formula $\tfrac{1}{2} \cdot \text{base} \cdot \text{altezza}$ richiede già i numeri reali, e il Capitolo 10 la dimostra a partire dagli assiomi dell'area.
:::

## Il terzo lato

Il teorema riguarda i due lati che la parallela taglia. La parallela $DE$ stessa sta nello stesso rapporto con il terzo lato.

::: corollary cor:smr-intercept-third (Il terzo lato)
Nel @thm:smr-intercept vale anche
$$ \frac{DE}{BC} = \frac{AD}{AB} . $$
:::

::: proof
Disegna la retta per $E$ parallela ad $AB$: incontra $BC$ in $F$ (@fig:smr-third-ratio). Il quadrilatero $BDEF$ ha tutte e due le coppie di lati opposti paralleli, quindi è un parallelogramma, e $BF = DE$ per il @thm:pgm-properties. Nel triangolo $CAB$ la retta $EF$ è parallela al lato $AB$, quindi il @thm:smr-intercept, con $C$ come vertice comune, dà $CE / CA = CF / CB$. Sottrai i due membri da 1: $(CA - CE)/CA = (CB - CF)/CB$, cioè $AE / AC = BF / BC$. Ora $AE / AC = AD / AB$ per il @thm:smr-intercept, e $BF = DE$, quindi $DE / BC = AD / AB$.
:::

::: figure fig:smr-third-ratio {fig=s16-smr-third-ratio width=0.49}
La retta $EF$ è parallela ad $AB$. Allora $BDEF$ è un parallelogramma, e $BF = DE$.
:::

::: example ex:smr-intercept-lengths
Nella @fig:smr-intercept (a), siano $AD = 4$ cm, $DB = 6$ cm, $AE = 5$ cm e $BC = 15$ cm. Per il @thm:smr-intercept, $AE / EC = AD / DB = 4/6$, quindi $EC = 5 \cdot 6 / 4 = 7.5$ cm. Per il @cor:smr-intercept-third, $DE / 15 = AD / AB = 4 / 10$, quindi $DE = 6$ cm.
:::

::: example ex:smr-intercept-equation
In un triangolo $ABC$ con $DE$ parallelo a $BC$, i pezzi sono $AD = x$, $DB = 3$, $AE = x + 2$ ed $EC = 5$, in centimetri. Allora $x / 3 = (x + 2)/5$, quindi $5x = 3x + 6$ e $x = 3$. Verifica: $AD : DB = 3 : 3$ e $AE : EC = 5 : 5$, entrambi $1 : 1$. Infatti $D$ ed $E$ sono punti medi, e $DE$ è la corda dei punti medi del Capitolo 5.
:::

::: pitfall pit:smr-wrong-ratio (Il rapporto sbagliato per il terzo lato)
Con $AD = 4$, $DB = 6$ e $BC = 15$, un errore comune è $DE / BC = AD / DB$, che dà $DE = 10$. Il terzo lato sta in rapporto con il lato intero: $DE / BC = AD / AB = 4 / 10$, quindi $DE = 6$. I pezzi $AD$ e $DB$ danno un rapporto solo con i pezzi $AE$ ed $EC$. Una verifica rapida: $DE$ deve essere più corto di $BC$, perché il triangolo piccolo sta dentro quello grande.
:::

Il teorema vale anche quando la parallela taglia le rette $AB$ e $AC$ oltre $B$ e $C$. Allora $BC$ è la parallela al lato $DE$ del triangolo $ADE$, e applichiamo il teorema a quel triangolo. L'@exr:smr-x-shape tratta il caso di una parallela dall'altra parte di $A$.

::: check chk:smr-intercept
1. In un triangolo $ABC$, $DE$ è parallelo a $BC$ con $D$ su $AB$ ed $E$ su $AC$. Se $AD = 2$, $AB = 8$ e $AC = 12$, trova $AE$ ed $EC$.
2. Nello stesso triangolo, se $BC = 10$, trova $DE$.
3. Quale passo della dimostrazione del @thm:smr-intercept usa che $DE$ è parallelo a $BC$?
4. Perché dividere $AB$ in pezzi uguali non dimostra il teorema quando $AD : DB = \sqrt{2} : 1$?
:::
