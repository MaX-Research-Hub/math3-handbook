---
title: Quadrilateri
source: content/S7-shapes-area-and-volume/03-family-of-shapes/04-shp-quadrilaterals.md
source_hash: "3943e9ff"
translator: agent
reviewed_by: ""
---

L'aquilone di Lan, una pagina di un libro e una fetta tagliata da una torta lunga hanno tutti quattro lati. In questa sezione dai un nome alle figure con quattro lati. Le classifichi in base ai lati paralleli e ai lati uguali.

## Quattro lati

Un **quadrilatero** è un poligono con quattro lati. Ha quattro vertici e quattro angoli, e i suoi quattro angoli hanno somma $360^\circ$ (@prop:prot-four-sides). Due lati che si incontrano in un vertice sono lati vicini, o consecutivi. Due lati che non si incontrano sono lati opposti.

Conosci già due quadrilateri. Un [[rectangle|rettangolo]] è un quadrilatero con quattro angoli retti. Un [[square|quadrato]] è un quadrilatero con quattro angoli retti e quattro lati uguali.

Per indicare che due lati sono [[parallel|paralleli]], disegniamo la stessa piccola punta di freccia su entrambi. Una seconda coppia di lati paralleli prende due punte di freccia. I lati uguali prendono trattini uguali, come nella Sezione 1. La @fig:shp-quads usa entrambi i tipi di segno.

::: figure fig:shp-quads {fig=s7-shp-quads width=0.8}
Quattro quadrilateri con i loro segni. Le punte di freccia indicano i lati paralleli, i trattini indicano i lati uguali.
:::

## Trapezi e parallelogrammi

- Un **trapezio** è un quadrilatero con almeno una coppia di lati paralleli.
- Un **parallelogramma** è un quadrilatero con due coppie di lati paralleli.

I lati paralleli di un trapezio vengono spesso disegnati in alto e in basso, come nella @fig:shp-quads (a), ma un trapezio può anche stare su un lato.

::: pitfall pit:shp-trapezoid-meaning (Due significati di trapezio)
Alcuni libri dicono che un trapezio ha esattamente una coppia di lati paralleli. In questo libro un trapezio ha almeno una coppia. Quindi un parallelogramma, con due coppie, è anche un trapezio. Si usano tutti e due i significati: quando trovi un trapezio in un altro libro, controlla quale significato usa. Noi usiamo «almeno una» perché così ogni famiglia contiene dentro di sé le famiglie più piccole, come vedi nella Sezione 5.
:::

Misura i lati e gli angoli di un parallelogramma. I lati opposti risultano uguali, e anche gli angoli opposti. Ecco il motivo.

::: proposition prop:shp-para-opposite (Lati opposti e angoli opposti di un parallelogramma)
In un parallelogramma ABCD, i lati opposti sono uguali: AB è uguale a CD, e BC è uguale a DA. Anche gli angoli opposti sono uguali: l'angolo in A è uguale all'angolo in C, e l'angolo in B è uguale all'angolo in D.
:::

::: proof (Perché funziona)
Disegna il segmento AC. Divide il parallelogramma nei triangoli ABC e CDA. I lati AB e DC sono paralleli, e AC li attraversa, quindi la proprietà della Z del Capitolo 2 dice che l'angolo BAC è uguale all'angolo DCA. Allo stesso modo, AD e BC sono paralleli, quindi l'angolo DAC è uguale all'angolo BCA. Quindi i due triangoli condividono il lato AC e hanno gli stessi angoli alle sue estremità. Ritagliali e fai fare mezzo giro a uno dei due: combacia con l'altro. Quindi AB è uguale a CD, BC è uguale a DA, e l'angolo in B è uguale all'angolo in D. L'angolo in A è formato dagli angoli BAC e CAD, e l'angolo in C è formato dai due angoli uguali a questi. Quindi anche l'angolo in A e l'angolo in C sono uguali.
:::

## Rombi e aquiloni

- Un **rombo** è un quadrilatero con quattro lati uguali.
- Un **aquilone** è un quadrilatero con due coppie di lati uguali, dove i due lati di ogni coppia sono consecutivi.

L'aquilone di Lan nella @fig:shp-opening ha due lati corti consecutivi in alto e due lati lunghi consecutivi in basso. Quindi è un aquilone, la figura che prende il nome dal giocattolo. In altri libri questa figura si chiama deltoide. Un rombo sembra un quadrato spinto di lato.

::: example ex:shp-name-the-shape (Dai un nome alla figura)
Una piastrella ha quattro lati di 3 cm, e nessuno dei suoi angoli è un angolo retto. Tutti e quattro i lati sono uguali, quindi la piastrella è un rombo. Non è un quadrato, perché un quadrato richiede angoli retti.
:::

## Disegnare su carta quadrettata

La carta quadrettata ti aiuta a disegnare queste figure. Metti ogni vertice in un incrocio della griglia, e conta i quadretti per andare da un vertice all'altro. Due lati sono paralleli quando per disegnarli percorri lo stesso numero di quadretti in orizzontale e lo stesso numero in verticale. Due lati sono uguali quando usi gli stessi due numeri, per esempio 1 in orizzontale e 2 in su per un lato e 2 in orizzontale e 1 in giù per l'altro. La @fig:shp-grid-draw mostra tre figure.

::: figure fig:shp-grid-draw {fig=s7-shp-grid-draw width=0.8}
Un trapezio, un parallelogramma e un aquilone su carta quadrettata. Ogni vertice si trova in un incrocio della griglia.
:::

Nel parallelogramma, i due lati orizzontali vanno di 3 in orizzontale, e i due lati obliqui di 1 in orizzontale e 2 in su. Nell'aquilone, i due lati in basso vanno di 1 in orizzontale e 2 in su o in giù, e i due lati in alto vanno di 1 in orizzontale e 1 in su o in giù.

::: check chk:shp-quads
1. Un quadrilatero ha esattamente una coppia di lati paralleli. È un trapezio? È un parallelogramma?
2. In un parallelogramma ABCD, AB è 7 cm e BC è 4 cm. Quanto misurano CD e DA?
3. Un quadrilatero ha lati di 4 cm, 6 cm, 4 cm e 6 cm, in quest'ordine attorno alla figura. È un aquilone? Spiega perché.
:::
