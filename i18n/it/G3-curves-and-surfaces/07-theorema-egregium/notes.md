---
title: Note
source: content/G3-curves-and-surfaces/07-theorema-egregium/notes.md
source_hash: "53b46a9a"
translator: agent
reviewed_by: ""
---

## Storia

Le *Disquisitiones* di Gauss del 1827 contengono il teorema di questo capitolo [@gauss1827]. Nell'Articolo 11 scrive la misura di curvatura con $E$, $F$, $G$ e le loro derivate prime e seconde (@exr:egr-gauss1827). Nell'Articolo 12 osserva che la formula usa solo l'espressione dell'elemento lineare, non le coordinate dei punti nello spazio. Se una superficie viene sviluppata su un'altra, gli elementi corrispondenti hanno la stessa lunghezza, quindi $E$, $F$, $G$ coincidono. Le sue parole sono «Formula itaque art. praec. sponte perducit ad egregium Theorema». Cioè: la formula dell'articolo precedente conduce così da sola a un teorema egregio. Nel suo latino il teorema dice «Si superficie curva in quamcunque aliam superficiem explicatur, mensura curvaturae in singulis punctis invariata manet». In italiano, se una superficie curva viene sviluppata su un'altra superficie qualsiasi, la misura di curvatura in ogni punto rimane la stessa. Aggiunge che anche la curvatura integrale di ogni parte finita rimane la stessa, e che le superfici sviluppabili sul piano, l'unico caso che i geometri avevano studiato, sono un caso particolare.

Francesco Brioschi trovò la forma con i determinanti dell'@eq:egr-brioschi nel 1852, in una breve lettera a Barnaba Tortolini [@brioschi1852]. Stava lavorando sui determinanti e vide che la regola per il prodotto di due determinanti dà direttamente l'espressione di Gauss (@exr:egr-brioschi1852). I simboli di Christoffel prendono il nome da Elwin Christoffel, che li introdusse nel 1869 per le forme quadratiche in un numero qualsiasi di variabili.

Le equazioni di Codazzi e Mainardi hanno tre scopritori. Karl Peterson le trovò nella sua tesi a Dorpat nel 1853, che rimase sconosciuta per decenni. Gaspare Mainardi le pubblicò nel 1856 [@mainardi1856]. Delfino Codazzi le usò nella sua risposta alla questione sulle superfici applicabili che l'Accademia di Parigi propose per il suo premio del 1860, e le stampò con una dimostrazione completa nel 1868 [@codazzi1868]. Alla fine di quella memoria osserva che Ossian Bonnet aveva pubblicato le equazioni per coordinate ortogonali, con una dimostrazione geometrica, nel 1863 (@exr:egr-codazzi1868). La memoria di Bonnet sulle superfici applicabili apparve in due parti nel 1865 e nel 1867 [@bonnet1867]. Lì dimostrò che due forme che soddisfano le equazioni di Gauss e di Codazzi e Mainardi determinano la superficie a meno della sua posizione nello spazio (@exr:egr-bonnet1867).

Ferdinand Minding chiese nel 1839 come si può decidere se due superfici date si possono piegare l'una nell'altra [@minding1839]. Avere la stessa curvatura nei punti corrispondenti è necessario per il Theorema Egregium. La @prop:egr-same-k-not-isometric mostra che non è sufficiente, e il Capitolo 12 dimostra la risposta di Minding per le superfici a curvatura costante. Riemann estese il punto di vista intrinseco della @sec:egr-intrinsic a un numero qualsiasi di dimensioni nella sua lezione del 1854 sulle ipotesi della geometria.

## Dove porta

Il Capitolo 8 usa i simboli di Christoffel nell'equazione delle geodetiche. Sono intrinseci, quindi lo sono anche le geodetiche, e il Capitolo 8 dimostra che ogni superficie con $K = 0$ è localmente isometrica al piano. I Capitoli 9 e 10 integrano $K$ su regioni e su superfici compatte nel teorema di Gauss-Bonnet. Poiché $\iint K\,dA$ è intrinseco, lo è anche la caratteristica di Eulero che misura. Il Capitolo 11 lavora con le superfici minime in coordinate isoterme, dove l'@eq:egr-isothermal dà la loro curvatura. Il Capitolo 12 usa le equazioni di Codazzi-Mainardi per dimostrare che una superficie compatta a curvatura costante è una sfera, e il teorema di Bonnet per passare dall'equazione $\theta_{uv} = \sin\theta$ alle superfici con $K = -1$. In G8 la curvatura gaussiana diventa il tensore di curvatura di Riemann di una varietà riemanniana. Allora l'equazione di Gauss confronta la curvatura di una sottovarietà con la curvatura dello spazio attorno, e l'equazione di Codazzi descrive come cambia la seconda forma fondamentale.

## Altri libri

[@docarmo2016, Sezione 4-3] ricava i simboli di Christoffel, l'equazione di Gauss e le equazioni di Codazzi-Mainardi, e dimostra il Theorema Egregium. L'appendice al Capitolo 4 dimostra il teorema di Bonnet, con la parte di esistenza. [@pressley2010, Capitolo 10] dimostra le equazioni di Gauss e di Codazzi-Mainardi e il Theorema Egregium, e tratta le superfici a curvatura gaussiana costante. Mathlib ha lo sviluppo di un determinante $3 \times 3$ come `Matrix.det_fin_three` e la regola del prodotto `Matrix.det_mul`, che è la regola usata da Brioschi [@mathlib2026]. Non enuncia il Theorema Egregium.
