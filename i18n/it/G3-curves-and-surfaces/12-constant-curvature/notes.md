---
title: Note
source: content/G3-curves-and-surfaces/12-constant-curvature/notes.md
source_hash: "1f79f65f"
translator: agent
reviewed_by: ""
---

## Storia

Minding chiese nel 1839 quando due superfici possono essere piegate l'una sull'altra, e dimostrò che due superfici con la stessa curvatura costante possono sempre esserlo [@minding1839]. I suoi esempi di superfici di rotazione a curvatura negativa costante comprendono la superficie della trattrice, la pseudosfera di questo capitolo (@exr:ccs-minding-source). Chiese anche se una sfera può essere piegata, e Liebmann rispose nel 1899 con il teorema della @sec:ccs-liebmann [@liebmann1899] (@exr:ccs-liebmann-source).

Beltrami dimostrò nel 1868 che la geometria del piano di Lobachevskij vale sulle superfici a curvatura negativa costante, con le geodetiche al posto delle rette [@beltrami1868]. Scrisse la metrica in un disco le cui geodetiche sono corde, trovò l'angolo di parallelismo di Lobachevskij e l'area $R^2(\pi - \alpha - \beta - \gamma)$ di un triangolo (@exr:ccs-beltrami-source). Vide che la pseudosfera contiene solo una parte di questa geometria. Questo diede il primo modello in cui l'assioma delle parallele non vale e gli altri assiomi valgono. Il modello del semipiano della @sec:ccs-hyperbolic-plane si ottiene dal suo disco con un cambio di coordinate.

Hilbert dimostrò nel 1901 che non esiste una superficie analitica a curvatura negativa costante nello spazio senza punti singolari [@hilbert1901]. Usò la rete di curve asintotiche e il limite sull'area dei suoi quadrilateri, come nella @sec:ccs-hilbert. Nello stesso articolo diede la dimostrazione del teorema di Liebmann con il lemma su $k_1$ e $k_2$ (@exr:ccs-hilbert-source). Chebyshev aveva studiato le reti con lati opposti della stessa lunghezza nel 1878, per il taglio dei vestiti [@chebyshev1878]. Il teorema sulle superfici a curvatura media costante porta alla domanda inversa. Alexandrov dimostrò nel 1962 che una superficie compatta senza autointersezioni a curvatura media costante è una sfera [@alexandrov1962], e Wente trovò nel 1986 un toro a curvatura media costante che incontra se stesso [@wente1986]. Quindi l'ipotesi $K > 0$ del @thm:ccs-constant-mean non si può togliere per le superfici che incontrano se stesse.

Efimov estese il teorema di Hilbert nel 1964 alle superfici complete con $K \le -\delta < 0$ [@efimov1964]. Nash nel 1954 [@nash1954] e Kuiper nel 1955 [@kuiper1955] mostrarono che la situazione cambia per applicazioni di classe $C^1$, e Borrelli, Jabrane, Lazarus e Thibert disegnarono un toro piatto di classe $C^1$ nel 2012 [@borrelli2012] (@exr:ccs-flat-torus-source). Bobenko, Hoffmann e Sageman-Furnas costruirono coppie di Bonnet compatte nel 2025 [@bobenko2025].

## Dove porta

G8, *Geometria riemanniana*, dimostra il teorema di Hopf-Rinow e il teorema di Hadamard e Cartan, che questo capitolo enuncia, e tratta gli spazi a curvatura costante in tutte le dimensioni. Il piano iperbolico ritorna nell'analisi complessa come semipiano superiore con le applicazioni di Möbius come isometrie, e nello studio delle superfici di Riemann, dove quasi tutte le superfici compatte hanno una metrica con $K = -1$. L'equazione di sine-Gordon è un esempio classico di equazione integrabile. Le sue soluzioni con diversi kink, come quella della superficie di Kuen nella @fig:ccs-sine-gordon, si ottengono le une dalle altre con trasformazioni di Bäcklund e Bianchi, e il loro lato geometrico sono le superfici con $K = -1$. Le corrugazioni di Nash e Kuiper sono il primo caso dell'integrazione convessa, un metodo per relazioni differenziali con molte soluzioni.

## Altri libri

[@docarmo2016, Sezioni 4-6, 5-2 e 5-11] dimostra il teorema di Minding, il teorema di Liebmann e il teorema di Hilbert, con la rete asintotica globale del @lem:ccs-global-net che questo capitolo enuncia. [@docarmo2016, Sezioni 5-3 e 5-6] dimostra i teoremi di Hopf-Rinow e di Hadamard. [@pressley2010, Capitolo 11] tratta la pseudosfera e il piano iperbolico, con le loro geodetiche e isometrie, con molti esempi. Mathlib ha il semipiano superiore come `UpperHalfPlane`, con la sua distanza iperbolica e l'azione di $SL(2, \mathbb{R})$ per isometrie [@mathlib2026]. Non ha superfici in $\mathbb{R}^3$ con curvatura.
