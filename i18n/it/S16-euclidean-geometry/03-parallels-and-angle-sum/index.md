---
title: Rette parallele e somma degli angoli, ora con la dimostrazione
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/index.md
source_hash: "dd49bc0d"
translator: agent
reviewed_by: ""
---

Negli anni venti dell'Ottocento Carl Friedrich Gauss diresse il rilevamento topografico del regno di Hannover. Uno dei triangoli del rilevamento collegava tre cime: il Brocken, l'Hohenhagen e l'Inselsberg (@fig:pll-opening). I suoi lati misurano tra 60 km e 110 km. Gauss misurò con grande cura i suoi tre angoli. Dopo aver tenuto conto della curvatura della Terra, la loro somma era $180^\circ$, entro l'errore dei suoi strumenti [@scholz2004]. Una storia famosa racconta che lo fece per controllare se la somma degli angoli di un triangolo reale è proprio $180^\circ$.

::: figure fig:pll-opening {fig=s16-pll-opening width=0.49}
Il triangolo delle tre cime nel rilevamento di Hannover. Gli archi indicano i suoi tre angoli.
:::

Perché un matematico dovrebbe verificare un fatto che ogni libro di scuola dimostra? Guarda la dimostrazione in S12, Capitolo 2. Traccia una retta per un vertice parallela al lato opposto e usa il fatto che due rette parallele formano angoli alterni uguali con una terza retta. S12 ha preso quel fatto dalle figure. In questo capitolo ci chiediamo quali dei nostri assiomi servono davvero. La risposta è sorprendente: gli Assiomi da 1 a 5 dei Capitoli 1 e 2 non possono dimostrarlo. Ci serve un assioma in più, l'assioma delle parallele. Con esso, la somma degli angoli di ogni triangolo è esattamente $180^\circ$, e la misura di Gauss mette alla prova l'assioma, non della dimostrazione.

Il capitolo si divide in due metà. Le Sezioni 1 e 2 dimostrano ciò che gli Assiomi da 1 a 5 danno da soli. Un angolo esterno di un triangolo è maggiore di ciascuno dei due angoli del triangolo negli altri vertici, e angoli alterni uguali rendono due rette parallele. La Sezione 3 aggiunge il nuovo assioma, l'Assioma 6. Le Sezioni da 4 a 6 dimostrano la somma degli angoli, la somma degli angoli di un poligono e l'ultimo criterio di congruenza dei triangoli, AAL.

## Obiettivi

Dopo questo capitolo saprai:

1. dimostrare la disuguaglianza dell'angolo esterno e usarla per mostrare che un triangolo ha al massimo un angolo non acuto;
2. dimostrare che due rette sono parallele a partire da angoli alterni uguali, angoli corrispondenti uguali o angoli coniugati interni con somma $180^\circ$;
3. enunciare l'Assioma 6 e usarlo per dimostrare che due rette parallele formano angoli alterni uguali;
4. dimostrare che gli angoli di un triangolo hanno somma $180^\circ$, e che un angolo esterno è la somma dei due angoli interni non adiacenti;
5. calcolare la somma degli angoli di un poligono convesso e l'ampiezza di ciascun angolo di un poligono regolare;
6. dimostrare che due triangoli sono congruenti per AAL, e spiegare perché LLA non è un criterio;
7. distinguere quali teoremi del capitolo richiedono l'Assioma 6 e quali no.

## Che cosa ti serve

Da questo libro ti servono gli assiomi del Capitolo 1 (@def:prf-axiom-incidence, @def:prf-axiom-ruler, @def:prf-axiom-plane e @def:prf-axiom-protractor), il teorema sugli angoli opposti al vertice (@thm:prf-vertical-angles), l'assioma LAL (@def:cgr-axiom-sas) e il criterio ALA (@thm:cgr-asa) del Capitolo 2. Da S12, Capitoli 1 e 2, ti servono i nomi degli angoli formati da due rette e una trasversale, e la somma degli angoli come fatto già noto. Questo capitolo dimostra quel fatto.

::: note {for=teachers}
Il capitolo distingue i teoremi che richiedono l'assioma delle parallele da quelli che non lo richiedono. La disuguaglianza dell'angolo esterno (@thm:pll-exterior-inequality) e il criterio di parallelismo (@thm:pll-alternate-parallel) valgono con gli Assiomi da 1 a 5. Il loro viceversa, @thm:pll-parallel-alternate, richiede l'Assioma 6. Gli studenti che hanno imparato in S12 che «due rette parallele formano angoli uguali» spesso usano i due versi come un unico fatto, e il @pit:pll-converse-direction affronta proprio questo. Il secondo errore comune è il ragionamento circolare: una dimostrazione della somma degli angoli che usa il teorema dell'angolo esterno, il quale a sua volta deriva dalla somma degli angoli (@pit:pll-circular e @exr:pll-find-error). Le Sezioni 1 e 3 richiedono più tempo. La Sezione 6 è breve; AAL compare qui perché la sua dimostrazione usa la somma degli angoli. Gli esercizi a quattro stelle riguardano la geometria neutra, la geometria degli Assiomi da 1 a 5, e sono adatti a un gruppo di matematica.
:::
