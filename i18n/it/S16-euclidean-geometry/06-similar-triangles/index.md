---
title: Triangoli simili e teorema di Talete
source: content/S16-euclidean-geometry/06-similar-triangles/index.md
source_hash: "15aa1c10"
translator: agent
reviewed_by: ""
---

Una vecchia storia racconta che Talete di Mileto misurò l'altezza della Grande Piramide senza salirci. Mise un bastone verticale nella sabbia e aspettò. Quando l'ombra del bastone era lunga quanto il bastone stesso, misurò l'ombra della piramide. In quel momento l'ombra, misurata a partire dal centro della base, era lunga quanto la piramide era alta (@fig:smr-opening). Gli antichi resoconti non dicono come raggiunse il centro. Una versione successiva della storia vale in qualsiasi momento della giornata: l'altezza della piramide sta alla sua ombra come l'altezza del bastone sta alla sua ombra.

::: figure fig:smr-opening {fig=s16-smr-opening width=0.83}
I raggi del sole sono paralleli. La piramide di altezza $H$ proietta l'ombra $L$, misurata a partire dal centro della base, e il bastone di altezza $h$ proietta l'ombra $\ell$ nello stesso istante. Allora $H : L = h : \ell$.
:::

Perché funziona così? I due raggi tratteggiati sono paralleli, e sia la piramide sia il bastone sono perpendicolari al suolo. Quindi i due triangoli rettangoli hanno gli stessi angoli, e la storia dice che allora i loro lati sono nello stesso rapporto. In S12, Capitolo 6, hai incontrato le figure simili come ingrandimenti e hai usato questo fatto. In questo capitolo lo dimostriamo.

Tutto si fonda sul teorema di Talete: una retta parallela a un lato di un triangolo divide gli altri due lati nello stesso rapporto. Il teorema del fascio di parallele del Capitolo 5 lo dimostra quando il rapporto è una frazione. La Sezione 1 lo dimostra per ogni rapporto usando le aree dei triangoli. Le Sezioni da 2 a 4 dimostrano l'inverso, definiscono i triangoli simili e dimostrano i tre criteri di similitudine AA, LAL e LLL. La Sezione 5 misura altezze e distanze e dimostra il teorema della bisettrice. La Sezione 6 mostra che le aree variano secondo il quadrato del rapporto.

Da questo capitolo in poi, la maggior parte delle dimostrazioni è scritta a frasi intere. Ogni frase contiene ancora il suo motivo, e puoi trasformarla in una dimostrazione su due colonne se lo desideri.

## Obiettivi

Dopo questo capitolo saprai:

1. enunciare e dimostrare il teorema di Talete e il suo inverso, e usarli per trovare lunghezze;
2. dividere un segmento in un dato rapporto con riga e compasso;
3. dire che cosa significa che due triangoli sono simili, e indicare la corrispondenza tra i vertici e il rapporto di similitudine;
4. dimostrare che due triangoli sono simili per AA, LAL o LLL, e spiegare perché LLA e gli angoli uguali per gli altri poligoni non bastano;
5. trovare altezze e distanze con i triangoli simili, e dimostrare il teorema della bisettrice;
6. dimostrare che le aree di triangoli simili stanno nel rapporto $k^2$.

## Che cosa ti serve

Da questo libro ti serve l'assioma del righello (@def:prf-axiom-ruler). Ti servono i criteri LAL, ALA e LLL per i triangoli congruenti (@def:cgr-axiom-sas, @thm:cgr-asa e @thm:cgr-sss), gli angoli con rette parallele (@thm:pll-parallel-alternate) e i fatti che seguono dalla somma degli angoli (@cor:pll-angle-facts). Dal Capitolo 4 ti serve che angoli uguali danno lati uguali (@thm:iso-converse), e dal Capitolo 5 le proprietà del parallelogramma (@thm:pgm-properties) e il teorema del fascio di parallele (@thm:pgm-equal-intercepts). Da S7, Capitolo 7, ti serve l'area di un triangolo, metà della base per l'altezza. Da S9 ti servono rapporti e proporzioni.

::: note {for=teachers}
Il capitolo si fonda su un teorema, il teorema di Talete (@thm:smr-intercept). Lo dimostriamo come fece Euclide, con le aree dei triangoli e la formula di S7, Capitolo 7. Il Capitolo 10 dimostra quella formula a partire dagli assiomi dell'area, quindi non c'è un circolo vizioso. L'@rem:smr-not-fractions spiega perché non ci fermiamo alla dimostrazione con il fascio di parallele del Capitolo 5: copre solo i rapporti che sono frazioni. I tre criteri per i triangoli simili usano tutti lo stesso metodo, una copia del triangolo minore messa dentro il maggiore con un vertice in comune. Gli studenti che hanno seguito una volta la dimostrazione del @thm:smr-aa spesso riescono a scrivere da soli le dimostrazioni del @thm:smr-sas e del @thm:smr-sss. Gli errori più comuni sono una corrispondenza errata dei vertici (@pit:smr-matching) e il rapporto $AD : DB$ al posto di $AD : AB$ per il terzo lato (@pit:smr-wrong-ratio). La Sezione 5 è adatta a una lezione all'aperto con un metro a nastro.
:::
