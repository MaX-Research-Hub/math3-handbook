---
title: Rettangoli, rombi e quadrati
source: content/S16-euclidean-geometry/05-parallelograms/03-pgm-special.md
source_hash: "8ae5f468"
translator: agent
reviewed_by: ""
---

Usiamo le definizioni di S7, Capitolo 3. Un rettangolo è un quadrilatero con quattro angoli retti. Un rombo è un quadrilatero con quattro lati uguali. Un quadrato è un quadrilatero con quattro angoli retti e quattro lati uguali, quindi è sia un rettangolo sia un rombo. Per prima cosa verifichiamo che queste figure siano parallelogrammi, così che il @thm:pgm-properties valga per esse.

::: proposition prop:pgm-special-parallelogram (Rettangoli e rombi sono parallelogrammi)
Ogni rettangolo e ogni rombo è un parallelogramma.
:::

::: proof
Sia $ABCD$ un rettangolo. Le rette $AB$ e $DC$ sono entrambe perpendicolari alla retta $AD$, quindi sono parallele per il @cor:pll-corresponding-parallel. Allo stesso modo le rette $AD$ e $BC$ sono entrambe perpendicolari ad $AB$, quindi sono parallele.

Sia $ABCD$ un rombo, con tutti e quattro i lati uguali a $s$. Mostriamo prima che $B$ e $D$ stanno da parti opposte della retta $AC$. Supponi che stiano dalla stessa parte. I triangoli $ABC$ e $ADC$ hanno $AB = AD$, $BC = DC$ e il lato comune $AC$, quindi sono congruenti per il criterio LLL e $\angle CAB = \angle CAD$. Le semirette $AB$ e $AD$ stanno dalla stessa parte della retta $AC$ e formano lo stesso angolo con la semiretta $AC$. Per la @def:prf-axiom-protractor (b) sono la stessa semiretta. Su questa semiretta c'è un solo punto a distanza $s$ da $A$, per la @def:prf-axiom-ruler, quindi $B = D$. Questo è falso, dunque $B$ e $D$ stanno da parti opposte. Ora la dimostrazione del @thm:pgm-tests (a) funziona parola per parola: il criterio LLL dà $\triangle ABC \cong \triangle CDA$, e gli angoli alterni uguali danno $AB \parallel DC$ e $BC \parallel AD$.
:::

Quindi un rettangolo e un rombo hanno tutte le proprietà del parallelogramma. Ciascuno ha inoltre una proprietà delle proprie diagonali che un parallelogramma qualsiasi non ha, e quella proprietà è un criterio.

::: theorem thm:pgm-rectangle-rhombus (Diagonali di un rettangolo, di un rombo e di un quadrato)
Sia $ABCD$ un parallelogramma.

(a) $ABCD$ è un rettangolo esattamente quando le sue diagonali sono uguali: $AC = BD$.

(b) $ABCD$ è un rombo esattamente quando le sue diagonali sono perpendicolari: $AC \perp BD$.

(c) $ABCD$ è un rombo esattamente quando la diagonale $AC$ divide a metà l'angolo $\angle A$.

(d) $ABCD$ è un quadrato esattamente quando le sue diagonali sono uguali e perpendicolari.
:::

La @fig:pgm-family mostra i tre casi.

::: figure fig:pgm-family {fig=s16-pgm-family width=0.87}
Le diagonali di (a) un rettangolo: uguali; (b) un rombo: perpendicolari, e ciascuna divide a metà due angoli; (c) un quadrato: uguali e perpendicolari.
:::

::: proof
In ogni parte, la prima metà dimostra la proprietà e la seconda metà dimostra il criterio.

(a) Sia $ABCD$ un rettangolo. I triangoli $DAB$ e $CBA$ hanno $DA = CB$ per il @thm:pgm-properties, gli angoli retti $\angle DAB = \angle CBA$ e il lato comune $AB$. Per il criterio LAL sono congruenti, quindi $DB = CA$. Ora sia $ABCD$ un parallelogramma con $AC = BD$. I triangoli $DAB$ e $CBA$ hanno $DA = CB$, $AB = BA$ e $DB = CA$, quindi per il criterio LLL sono congruenti e $\angle DAB = \angle CBA$. Questi sono angoli formati da due rette parallele $AD$ e $BC$ e stanno dalla stessa parte rispetto alla trasversale, quindi la loro somma è $180^\circ$ per il @thm:pll-parallel-alternate. Ciascuno quindi vale $90^\circ$. Gli angoli opposti sono uguali, quindi $\angle C = \angle A = 90^\circ$ e $\angle D = \angle B = 90^\circ$, e $ABCD$ è un rettangolo.

(b) Le diagonali si incontrano in $O$, che è il punto medio di ciascuna per il @thm:pgm-properties. Sia $ABCD$ un rombo. Allora $BA = BC$, e $O$ è il punto medio di $AC$. Per il @cor:cgr-isosceles-half, il segmento $BO$ è perpendicolare ad $AC$. Quindi $BD \perp AC$. Ora sia $ABCD$ un parallelogramma con $AC \perp BD$. I triangoli $AOB$ e $COB$ hanno $AO = CO$, gli angoli retti in $O$ e il lato comune $OB$. Per il criterio LAL, $AB = CB$. Anche i lati opposti sono uguali, quindi tutti e quattro i lati sono uguali.

(c) Sia $ABCD$ un rombo. Per il criterio LLL, $\triangle ABC \cong \triangle ADC$, quindi $\angle BAC = \angle DAC$, e $AC$ divide a metà $\angle A$. Ora sia $ABCD$ un parallelogramma con $\angle BAC = \angle DAC$. Gli angoli alterni interni tra due rette parallele danno $\angle DAC = \angle BCA$ e $\angle BAC = \angle DCA$. Quindi $\angle BCA = \angle DAC = \angle BAC = \angle DCA$. Nei triangoli $ABC$ e $ADC$ abbiamo $\angle BAC = \angle DAC$, il lato comune $AC$ e $\angle BCA = \angle DCA$. Per ALA sono congruenti, quindi $AB = AD$. Con i lati opposti uguali, tutti e quattro i lati sono uguali.

(d) Un quadrato è un rettangolo e un rombo, quindi le sue diagonali sono uguali per la (a) e perpendicolari per la (b). Se le diagonali di un parallelogramma sono uguali e perpendicolari, allora è un rettangolo per la (a) e un rombo per la (b), quindi è un quadrato.
:::

::: example ex:pgm-carpenter
Un falegname costruisce il telaio di una porta. Taglia i due lati lunghi della stessa lunghezza, e anche i due lati corti, e li unisce. Il telaio è convesso, quindi è un parallelogramma per il @thm:pgm-tests (a). Poi misura le due diagonali con un metro a nastro. Se sono uguali, il telaio è un rettangolo per il @thm:pgm-rectangle-rhombus (a), e i suoi angoli sono retti. Una sola misura controlla tutti e quattro gli angoli. Il primo passo è importante: il teorema riguarda i parallelogrammi, e il riquadro qui sotto mostra un telaio con diagonali uguali che non è un rettangolo.
:::

## Inversi falsi

Un trapezio, come in S7, è un quadrilatero con almeno una coppia di lati paralleli. Sia $ABCD$ un trapezio con $AB \parallel DC$. È un **trapezio isoscele** quando gli angoli agli estremi di $AB$ sono uguali: $\angle A = \angle B$. Ogni rettangolo è un trapezio isoscele. Nell'@exr:pgm-isosceles-trapezoid dimostri che in un trapezio isoscele si ha $AD = BC$ e $AC = BD$.

::: pitfall pit:pgm-false-converses (Criteri che non sono criteri)
Ciascun enunciato qui sotto sembra un criterio, e ciascuno è falso. La @fig:pgm-false dà un controesempio per ciascuno.

1. «Un quadrilatero con diagonali uguali è un rettangolo.» Un trapezio isoscele che non è un rettangolo ha le diagonali uguali.
2. «Un quadrilatero con una coppia di lati paralleli e l'altra coppia di lati uguali è un parallelogramma.» Lo stesso trapezio isoscele ha $AB \parallel DC$ e $AD = BC$.
3. «Un quadrilatero con diagonali perpendicolari è un rombo.» Un aquilone con lati 2, 2, 4 e 4 ha le diagonali perpendicolari.
4. «Un quadrilatero in cui una diagonale divide a metà due angoli è un rombo.» Nello stesso aquilone, la diagonale per i vertici tra i lati uguali divide a metà gli angoli ai suoi due estremi.

I criteri veri del @thm:pgm-rectangle-rhombus cominciano dall'ipotesi che la figura sia un parallelogramma. Prima di usarne uno, dimostra che il quadrilatero è un parallelogramma.
:::

::: figure fig:pgm-false {fig=s16-pgm-false width=0.75}
Controesempi. (a) Un trapezio isoscele: $AB \parallel DC$, $AD = BC$ e $AC = BD$, ma non è né un parallelogramma né un rettangolo. (b) Un aquilone: le sue diagonali sono perpendicolari e $KM$ divide a metà gli angoli in $K$ e $M$, ma non è un rombo.
:::

L'enunciato 2 è quasi il @thm:pgm-tests (d). Lì i lati uguali sono quelli paralleli. Se la coppia di lati uguali e la coppia di lati paralleli sono coppie diverse, il quadrilatero può essere un parallelogramma oppure un trapezio isoscele.

::: check chk:pgm-special
1. Un parallelogramma ha diagonali di lunghezza 7 e 7. Che tipo di parallelogramma è?
2. Le diagonali di un quadrilatero sono perpendicolari e si dimezzano a vicenda. Che tipo di quadrilatero è, e quali risultati lo dimostrano?
3. Un quadrilatero ha quattro angoli retti e due lati consecutivi uguali. È un quadrato?
:::
