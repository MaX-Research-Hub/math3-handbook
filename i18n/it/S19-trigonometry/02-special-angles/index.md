---
title: "Angoli notevoli e valori esatti"
source: content/S19-trigonometry/02-special-angles/index.md
source_hash: "47ce6230"
translator: agent
reviewed_by: ""
---

Ogni corredo di disegno ha due squadrette (@fig:spa-opening). Una ha gli angoli $45^\circ$, $45^\circ$ e $90^\circ$. L'altra ha gli angoli $30^\circ$, $60^\circ$ e $90^\circ$. Con questi due triangoli puoi disegnare gli angoli più comuni senza goniometro. Sono anche i due triangoli notevoli di S16, e i loro lati sono noti esattamente.

::: figure fig:spa-opening {fig=s19-spa-opening width=0.8}
Le due squadrette di un corredo di disegno. Una è metà di un quadrato, con due angoli di $45^\circ$. L'altra è metà di un triangolo equilatero, con gli angoli $30^\circ$ e $60^\circ$.
:::

Una calcolatrice dà $\sin 60^\circ \approx 0.8660$. È un decimale con quattro cifre, e le cifre dopo sono perse. In questo capitolo troviamo $\sin 60^\circ = \frac{\sqrt3}{2}$, che è il numero esatto. I valori esatti ci permettono di calcolare senza errori di arrotondamento, di verificare formule e di vedere schemi che i decimali nascondono. Li troviamo prima per $30^\circ$, $45^\circ$ e $60^\circ$, poi per $15^\circ$ e $22.5^\circ$, e infine per $18^\circ$, $36^\circ$, $54^\circ$ e $72^\circ$ con l'aiuto del pentagono regolare.

::: note {for=teachers}
La Sezione 1 legge i rapporti di $30^\circ$, $45^\circ$ e $60^\circ$ dai due triangoli notevoli di S16, e fornisce la tabella che gli studenti imparano a memoria. La Sezione 2 calcola con questi valori: razionalizza i denominatori, risolve triangoli esattamente e trova un angolo da un rapporto esatto. La Sezione 3 dimezza gli angoli $30^\circ$ e $45^\circ$ con un triangolo isoscele, il che dà $\tan 15^\circ = 2 - \sqrt3$ e $\tan 22.5^\circ = \sqrt2 - 1$. La Sezione 4 usa il triangolo isoscele con l'angolo al vertice $36^\circ$ e la formula risolutiva per trovare $\cos 36^\circ = \frac{1 + \sqrt5}{4}$. Le Sezioni 3 e 4 usano solo triangoli simili e il teorema di Pitagora. Il Capitolo 10 ritrova gli stessi valori dalle formule di bisezione. Gli studenti che hanno meno tempo possono fare le Sezioni 1 e 2 e passare direttamente al Capitolo 3.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare il seno, il coseno e la tangente di $30^\circ$, $45^\circ$ e $60^\circ$ dai due triangoli notevoli, e ricordarli attraverso uno schema;
2. calcolare con valori esatti, razionalizzare il denominatore e risolvere un triangolo rettangolo senza calcolatrice quando i suoi angoli sono notevoli;
3. trovare un angolo acuto da un valore esatto di uno dei suoi rapporti;
4. trovare i rapporti esatti di $15^\circ$, $75^\circ$ e $22.5^\circ$ con un triangolo isoscele;
5. trovare i rapporti esatti di $18^\circ$, $36^\circ$, $54^\circ$ e $72^\circ$ con il triangolo aureo, e metterli in relazione con il pentagono regolare.

## Che cosa ti serve

Dal Capitolo 1 ti servono le definizioni dei tre rapporti (@def:rtt-trig), le loro proprietà fondamentali (@prop:rtt-basic), la regola dei complementari (@prop:rtt-complement) e il @cor:rtt-one-angle. Da S16 ti servono i due triangoli notevoli (@prop:pyt-special), gli angoli alla base di un triangolo isoscele (@thm:cgr-base-angles e @thm:iso-converse) e il criterio AA (@thm:smr-aa). Da S15 ti servono le radici quadrate, [[rationalize-denominator|razionalizzazione di un denominatore]] (@def:surd-rationalize) e la formula risolutiva delle equazioni di secondo grado (@thm:qf-formula).
