---
title: "Cosa possono fare riga e compasso? Costruzioni"
source: content/S16-euclidean-geometry/11-constructions/index.md
source_hash: "7d35975d"
translator: agent
reviewed_by: ""
---

In S12 hai diviso a metà un angolo con la riga e il compasso. Traccia un arco con centro nel vertice $A$ che interseca i lati in $B$ e $C$. Traccia due archi di stesso raggio con centro in $B$ e $C$, e siano essi incidenti in $D$. La semiretta $AD$ divide l'angolo in due parti uguali (@fig:cns-opening (a)). Tre archi e una retta bastano per ogni angolo.

::: figure fig:cns-opening {fig=s16-cns-opening width=0.8}
(a) Tre archi determinano la bisettrice $AD$ dell'angolo $\angle BAC$. (b) Le due semirette che dividono un angolo di $60^\circ$ in tre angoli di $20^\circ$. Nessuna costruzione con riga e compasso le trova.
:::

Ora prova a dividere un angolo in tre parti uguali con gli stessi strumenti. Per alcuni angoli è facile: un angolo di $90^\circ$ ha le parti $30^\circ$, e un triangolo equilatero dà $60^\circ$, che si può dividere a metà. Ma per un angolo di $60^\circ$ nessuno ha trovato un metodo (@fig:cns-opening (b)). I geometri greci affrontarono questo problema, e altri due simili, circa 2400 anni fa. Nel 1837 un giovane matematico francese, Pierre Wantzel, dimostrò che non esiste un metodo [@oconnor1997w]. Una costruzione che divida a metà ogni angolo con riga e compasso non esiste.

Come si può dimostrare che qualcosa non si può fare? Prima dobbiamo dire esattamente cosa possono fare gli strumenti. Poi dobbiamo trovare una proprietà che tutte le costruzioni condividono e che una trisezione di $60^\circ$ non possiede. Questo capitolo svolge completamente la prima parte. Dimostra che le costruzioni abituali funzionano, a partire dagli assiomi, e determina quali lunghezze riga e compasso possono costruire. La seconda parte richiede l'algebra di un volume successivo, quindi il capitolo enuncia il risultato e spiega da dove deriva.

## Obiettivi

Dopo questo capitolo saprai:

1. enunciare l'assioma della circonferenza e decidere, dai raggi e dalla distanza dei centri, se due circonferenze sono incidenti;
2. eseguire le costruzioni fondamentali (copiare un segmento e un angolo, dividere a metà un segmento e un angolo, tracciare perpendicolari e parallele) e dimostrare che ciascuna funziona;
3. costruire un triangolo da tre lati, da due lati e l'angolo compreso, e da un lato e due angoli, e contare i triangoli che due lati e un altro angolo determinano;
4. costruire le due tangenti da un punto esterno a una circonferenza, e dimostrare che sono esattamente due;
5. dividere un segmento in parti uguali, e costruire $a + b$, $a - b$, $ab$, $a / b$ e $\sqrt{a}$ a partire da lunghezze date $a$, $b$ e un'unità;
6. enunciare i tre problemi dell'antichità e indicare quali risultati mostrano che riga e compasso non possono risolverli.

## Che cosa ti serve

Dal Capitolo 1 ti servono gli assiomi del righello, dei due lati della retta e del goniometro. Dai Capitoli 2 a 5 ti servono il criterio di congruenza LAL e LLL (@def:cgr-axiom-sas, @thm:cgr-sss), il triangolo isoscele (@thm:cgr-base-angles, @cor:cgr-isosceles-half), i criteri di parallelismo (@thm:pll-alternate-parallel), la disuguaglianza triangolare (@thm:iso-triangle-inequality) e l'asse del segmento (@thm:iso-perp-bisector). La @sec:cns-lengths usa il fascio di parallele (@thm:pgm-equal-intercepts), il teorema di Talete (@thm:smr-intercept) e l'altezza relativa all'ipotenusa (@thm:pyt-altitude). Dal Capitolo 8 ti servono la retta e la circonferenza (@prop:cir-line-distance), la tangente (@thm:cir-tangent-radius) e l'angolo inscritto in un semicerchio (@cor:cir-semicircle). Da S12, Capitolo 3, ti servono le costruzioni stesse, come disegni.

::: note {for=teachers}
S12 ha presentato le costruzioni come disegni con brevi motivi. Questo capitolo le dimostra, e per farlo serve un assioma in più: due circonferenze sono incidenti quando i loro raggi e la distanza dei centri soddisfano la disuguaglianza triangolare. Euclide usa questo fatto nella sua prima proposizione senza enunciarlo, e @pit:cns-euclid-gap racconta la vicenda. Il capitolo poi passa alle lunghezze: con un'unità, riga e compasso possono sommare, sottrarre, moltiplicare, dividere ed estrarre radici quadrate, e nient'altro. L'impossibilità dei tre problemi classici è enunciata onestamente come un teorema la cui dimostrazione arriva più tardi (A5, Capitolo 3). Una classe dovrebbe capire che «impossibile» qui è un fatto dimostrato e non l'assenza di un'idea furba. Le Sezioni 1 e 2 occupano due lezioni, la Sezione 3 una, la Sezione 4 due e la Sezione 5 una. I disegni fanno parte del lavoro: ogni costruzione del capitolo va eseguita una volta su carta.
:::
