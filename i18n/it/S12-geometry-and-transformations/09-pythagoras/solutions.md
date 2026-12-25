---
title: Soluzioni
source: content/S12-geometry-and-transformations/09-pythagoras/solutions.md
source_hash: "0aee08bd"
translator: agent
reviewed_by: ""
---

::: answer chk:pyth-squares
1. L'ipotenusa è $PR$, opposta all'angolo retto in $Q$. I cateti sono $PQ$ e $QR$.
2. Il quadrato attorno ha lato $1 + 3 = 4$ e area 16. I quattro triangoli hanno ciascuno area $\frac{1}{2} \cdot 1 \cdot 3 = 1.5$, insieme 6. Quindi il quadrato inclinato ha area $16 - 6 = 10$, e $10 = 1^2 + 3^2$.
3. L'area è $1 + 1 = 2$, quindi l'ipotenusa è $\sqrt{2}$. Questo è coerente con la @prop:irr-diagonal: l'ipotenusa è la diagonale di un quadrato di lato 1.
:::

::: answer chk:pyth-proof
1. Il quadrato grande ha area $(2 + 5)^2 = 49$. I quattro triangoli hanno area $4 \cdot \frac{1}{2} \cdot 2 \cdot 5 = 20$. Il quadrato interno ha area $49 - 20 = 29$, e $29 = 2^2 + 5^2$.
2. Un rombo ha quattro lati uguali, ma la sua area è minore di $c^2$ quando i suoi angoli non sono retti. La dimostrazione richiede l'area $c^2$, quindi richiede anche gli angoli retti.
3. $\sqrt{12^2 + 5^2} = \sqrt{144 + 25} = \sqrt{169} = 13$ cm.
:::

::: answer chk:pyth-finding
1. $\sqrt{49 + 576} = \sqrt{625} = 25$.
2. $\sqrt{169 - 144} = \sqrt{25} = 5$.
3. $\sqrt{1 + 9} = \sqrt{10} \approx 3.16$.
4. Il lato 13 è il più lungo, quindi è l'ipotenusa. I quadrati dei cateti 5 e 12 danno il quadrato di 13: $25 + 144 = 169$. Lo studente ha messo l'ipotenusa al posto di un cateto, e $25 + 169 = 194$ non è 144.
:::

::: answer chk:pyth-converse
1. Sì. $9^2 + 40^2 = 81 + 1600 = 1681 = 41^2$, quindi per il @thm:pyth-converse l'angolo opposto al lato 41 è un angolo retto.
2. Il lato più lungo è 6. Poiché $4^2 + 5^2 = 41$ è più di $6^2 = 36$, l'angolo opposto al lato 6 è acuto. Gli altri due angoli sono acuti, quindi il triangolo è acutangolo.
3. Lo studente ha ragione che non c'è un angolo retto. Ma $13 < 16$, quindi l'angolo opposto al lato 4 è ottuso per il @thm:pyth-angle-test. Il triangolo è ottusangolo, non acutangolo.
:::

::: answer chk:pyth-triples
1. Sì. $20^2 + 21^2 = 400 + 441 = 841 = 29^2$.
2. $b = \frac{169 - 1}{2} = 84$ e $c = 85$. Verifica: $169 + 7056 = 7225 = 85^2$.
3. I cateti 1 e 3, perché $1 + 9 = 10$. La spirale richiede 9 triangoli per arrivare a $\sqrt{10}$, mentre così ne serve solo uno. Si risparmiano 8 triangoli.
4. No. Per la @prop:pyth-shortest, il percorso più breve dal rubinetto alla staccionata è la perpendicolare, 6 m. Ogni punto della staccionata è ad almeno 6 m dal rubinetto, e 6 m è più di 5 m.
:::

::: solution exr:pyth-name-sides
1. L'ipotenusa è $KL$. I cateti sono $KM$ e $LM$.
2. L'angolo in $Z$ è $180^\circ - 35^\circ - 55^\circ = 90^\circ$. Quindi l'ipotenusa è $XY$, e i cateti sono $XZ$ e $YZ$.
3. L'ipotenusa è $EF$. I cateti sono $DE$ e $DF$.
:::

::: solution exr:pyth-hypotenuse
1. $\sqrt{36 + 64} = \sqrt{100} = 10$.
2. $\sqrt{81 + 144} = \sqrt{225} = 15$.
3. $\sqrt{2} \approx 1.41$.
4. $\sqrt{4 + 25} = \sqrt{29} \approx 5.39$.
5. $\sqrt{0.09 + 0.16} = \sqrt{0.25} = 0.5$.
:::

::: solution exr:pyth-leg
1. $\sqrt{169 - 25} = \sqrt{144} = 12$.
2. $\sqrt{625 - 49} = \sqrt{576} = 24$.
3. $\sqrt{36 - 9} = \sqrt{27} \approx 5.20$.
4. $\sqrt{1 - 0.36} = \sqrt{0.64} = 0.8$.
:::

::: solution exr:pyth-sum-error
Il primo studente ha sommato le lunghezze. Il teorema somma i quadrati, non le lunghezze (@pit:pyth-sum). Inoltre $c < 5 + 12$ per la disuguaglianza triangolare, quindi 17 non può essere giusto. Il secondo studente ha sottratto, come se 12 fosse l'ipotenusa. Ma i cateti sono 5 e 12, e l'ipotenusa è il lato più lungo. La risposta corretta è $c = \sqrt{25 + 144} = \sqrt{169} = 13$.
:::

::: solution exr:pyth-right-test
1. Sì: $64 + 225 = 289 = 17^2$. L'angolo retto è tra i lati 8 e 15.
2. No: $49 + 64 = 113$, e $11^2 = 121$.
3. Sì: $144 + 256 = 400 = 20^2$. L'angolo retto è tra i lati 12 e 16. Questa è la terna 3, 4, 5 moltiplicata per 4.
4. Sì: $4 + 9 = 13 = (\sqrt{13})^2$. L'angolo retto è tra i lati 2 e 3.
5. No: $100 + 576 = 676 = 26^2$, e $25^2 = 625$. Il triangolo è acutangolo.
:::

::: solution exr:pyth-kind
1. Acutangolo: $25 + 49 = 74 > 64$.
2. Ottusangolo: $36 + 49 = 85 < 100$.
3. Rettangolo: $121 + 3600 = 3721 = 61^2$.
:::

::: solution exr:pyth-rectangles
1. $\sqrt{400 + 441} = \sqrt{841} = 29$ cm.
2. $7\sqrt{2} \approx 9.90$ m.
3. La diagonale della porta è $\sqrt{4 + 0.81} = \sqrt{4.81}$ m. Poiché $2.19^2 = 4.7961 < 4.81$, la diagonale è più di 2.19 m. Quindi il pannello di 2.1 m passa.
:::

::: solution exr:pyth-walk
I due tratti del percorso sono i cateti di un triangolo rettangolo. La linea retta è $\sqrt{49 + 576} = \sqrt{625} = 25$ km. Il percorso è $7 + 24 = 31$ km, quindi la linea retta è 6 km più corta.
:::

::: solution exr:pyth-grid
1. $\sqrt{9 + 1} = \sqrt{10} \approx 3.16$.
2. $\sqrt{4 + 4} = \sqrt{8} = 2\sqrt{2} \approx 2.83$.
3. $\sqrt{16 + 9} = 5$.
4. $\sqrt{144 + 25} = 13$.

Le lunghezze in 3 e 4 sono numeri interi.
:::

::: solution exr:pyth-isosceles
Chiama il triangolo $ABC$ con $AB = AC = 10$ e $BC = 12$, e sia $H$ il piede dell'altezza da $A$, con $AH = h$.

1. I triangoli $AHB$ e $AHC$ hanno un angolo retto in $H$ e ipotenusa 10. Quindi $BH^2 = 100 - h^2 = CH^2$, e $BH = CH$ per il @thm:sqr-one-root. L'unico punto della retta $BC$ alla stessa distanza da $B$ e da $C$ è il punto medio. Quindi $BH = CH = 6$.
2. $h^2 = 100 - 36 = 64$, quindi $h = 8$. L'area è $\frac{1}{2} \cdot 12 \cdot 8 = 48$.
:::

::: solution exr:pyth-equilateral
1. Il piede dell'altezza divide il lato in due metà di 1. Quindi l'altezza è $\sqrt{4 - 1} = \sqrt{3} \approx 1.73$.
2. L'area è $\frac{1}{2} \cdot 2 \cdot \sqrt{3} = \sqrt{3} \approx 1.73$.
3. L'altezza $h$ è un cateto di un triangolo rettangolo con ipotenusa $s$ e l'altro cateto $\frac{s}{2}$. Quindi $h^2 = s^2 - \frac{s^2}{4} = \frac{3s^2}{4}$, e $h = \frac{\sqrt{3} \cdot s}{2}$ per il @thm:sqr-product.
:::

::: solution exr:pyth-rhombus
Le diagonali dividono il rombo in quattro triangoli rettangoli con cateti 3 cm e 4 cm. Ogni lato è un'ipotenusa: $\sqrt{9 + 16} = 5$ cm. Il perimetro è $4 \cdot 5 = 20$ cm.
:::

::: solution exr:pyth-box
1. $\sqrt{9 + 16} = 5$ dm.
2. I cateti sono la diagonale della base, 5 dm, e lo spigolo verticale, 12 dm. Il bastoncino è lungo $\sqrt{25 + 144} = \sqrt{169} = 13$ dm.
:::

::: solution exr:pyth-even-rule
1. $(b + 2)^2 = b^2 + 4b + 4$. Quindi $a^2 + b^2 = (b + 2)^2$ esattamente quando $a^2 = 4b + 4$.
2. Scrivi $a = 2m$. Allora $\frac{a^2}{4} = m^2$, quindi $b = m^2 - 1$ è un numero intero, e $b \ge 3$ perché $m \ge 2$. Inoltre $4b + 4 = a^2$, quindi per la parte 1 i numeri $a$, $b$, $b + 2$ formano una terna.
3. La tabella:

| $a$ | 4 | 6 | 8 | 10 | 12 |
| --- | --- | --- | --- | --- | --- |
| $b$ | 3 | 8 | 15 | 24 | 35 |
| $b + 2$ | 5 | 10 | 17 | 26 | 37 |

La terna 6, 8, 10 è 3, 4, 5 moltiplicata per 2, e 10, 24, 26 è 5, 12, 13 moltiplicata per 2. Le terne 4, 3, 5 e 8, 15, 17 e 12, 35, 37 non sono multipli di una terna più piccola.
:::

::: hint exr:pyth-trapezoid
Per la parte 1, usa il teorema nei triangoli $GDF$ e $FEK$. Per la parte 2, dimostra che l'angolo $EFK$ è uguale all'angolo $DGF$, e usa la somma degli angoli del triangolo $GDF$.
:::

::: solution exr:pyth-trapezoid
1. Il triangolo $GDF$ ha un angolo retto in $D$ e i cateti $DF = a$ e $DG = b$. Quindi $GF^2 = a^2 + b^2 = c^2$, e $GF = c$. Allo stesso modo, il triangolo $FEK$ ha i cateti $FE = b$ ed $EK = a$, quindi $FK = c$.
2. I triangoli $GDF$ e $FEK$ hanno gli stessi tre lati $a$, $b$ e $c$, quindi sono congruenti per il @thm:cng-sss. L'angolo $DGF$ è opposto al lato $a$ nel primo triangolo, e l'angolo $EFK$ è opposto al lato $a$ nel secondo. Quindi questi angoli sono uguali. Nel triangolo $GDF$, gli angoli $DFG$ e $DGF$ hanno somma $90^\circ$. Quindi gli angoli $DFG$ ed $EFK$ hanno somma $90^\circ$. I punti $D$, $F$, $E$ sono su una retta, quindi l'angolo $GFK$ è $180^\circ - 90^\circ = 90^\circ$.
3. L'area del trapezio è $\frac{1}{2}(a + b)(a + b) = \frac{1}{2}(a + b)^2$. È anche la somma delle aree di tre triangoli rettangoli: $\frac{1}{2}ab + \frac{1}{2}ab + \frac{1}{2}c^2$. Quindi $\frac{1}{2}(a^2 + 2ab + b^2) = ab + \frac{1}{2}c^2$. Moltiplica per 2 e sottrai $2ab$: $a^2 + b^2 = c^2$.
:::

::: hint exr:pyth-odd-legs
Scrivi un numero dispari come $2k + 1$, e trova il resto della sua divisione per 4. Fai lo stesso per un numero pari $2j$.
:::

::: solution exr:pyth-odd-legs
Supponiamo che $a$ e $b$ siano entrambi dispari. Il quadrato di un numero dispari è $(2k + 1)^2 = 4k^2 + 4k + 1 = 4(k^2 + k) + 1$, quindi ha resto 1 quando lo dividi per 4. Quindi $c^2 = a^2 + b^2$ ha resto 2. Allora $c^2$ è pari, quindi $c$ è pari (@prop:irr-odd-square). Scrivi $c = 2j$. Allora $c^2 = 4j^2$ ha resto 0, non 2. Questo è impossibile. Quindi $a$ e $b$ non sono entrambi dispari.
:::

::: hint exr:pyth-bamboo
Sia $x$ l'altezza della rottura. La parte spezzata ha lunghezza $10 - x$, ed è l'ipotenusa di un triangolo rettangolo con cateti $x$ e 3.
:::

::: solution exr:pyth-bamboo
Per il teorema, $x^2 + 3^2 = (10 - x)^2 = 100 - 20x + x^2$. Sottrai $x^2$ da entrambi i membri: $9 = 100 - 20x$, quindi $20x = 91$ e $x = 4.55$. Il bambù si è spezzato all'altezza di 4.55 chi. Verifica: $4.55^2 + 9 = 29.7025 = 5.45^2$.
:::
