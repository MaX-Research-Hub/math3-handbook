---
title: Note
source: content/A2-advanced-linear-algebra/01-vector-spaces/notes.md
source_hash: "e851f36a"
translator: agent
reviewed_by: ""
---

## Storia

I campi finiti nacquero come aritmetica. Fermat, Eulero e Gauss calcolavano con i resti modulo un primo, e nel 1830 Évariste Galois vi aggiunse radici «immaginarie» e trovò i campi con $p^n$ elementi. La parola campo, Körper in tedesco, è dovuta a Richard Dedekind, che la usò per insiemi di numeri chiusi rispetto alle quattro operazioni. Ernst Steinitz scrisse la prima teoria astratta dei campi nel 1910 [@steinitz1910]. Egli definì la caratteristica e il campo primo della @sec:fld-fields, e usò il grado di un'estensione, che Dedekind aveva già visto come dimensione di uno spazio vettoriale, come nella @sec:fld-change-of-field.

La base di $\mathbb{R}$ su $\mathbb{Q}$ apparve nel 1905, quando Georg Hamel la usò per trovare le soluzioni non continue di $f(x + y) = f(x) + f(y)$ [@hamel1905]. Hamel usò il teorema del buon ordinamento di Zermelo del 1904, allora molto contestato; Gregory Moore racconta come l'assioma di scelta divenne uno strumento normale [@moore1982]. Max Zorn propose il suo principio di massimalità nel 1935, in una nota di quattro pagine il cui obiettivo era sostituire i buoni ordinamenti in algebra con uno strumento più semplice [@zorn1935]. Kazimierz Kuratowski aveva pubblicato un principio analogo nel 1922, e Felix Hausdorff uno correlato nel 1914 [@hausdorff1914], ma la forma di Zorn, con i suoi molti usi in algebra, diede al lemma il suo nome.

## Dove porta questo capitolo

Il Capitolo 2 costruisce il quoziente $V/W$ di uno spazio per un sottospazio, l'alternativa a un complemento che non richiede una scelta. Il Capitolo 3 studia lo spazio $\operatorname{Hom}(V, F)$, lo spazio duale. Lì gli esempi a dimensione infinita di questo capitolo contano: $F[x]$ ha dimensione numerabile, e il suo duale, una copia di $F^{\mathbb{N}}$, no. La Parte II lavora in $\operatorname{End}(V)$ su un campo generale, e la forma canonica razionale del Capitolo 7 vale su qualsiasi campo, $\mathbb{F}_p$ incluso. La legge della torre e i campi finiti sono il punto di partenza di A5 Teoria di Galois, e i campi finiti portano i codici di A1, Sezione 4.7 e dei volumi successivi su codifica e crittografia. I moduli, oggetto di A6, sono spazi vettoriali i cui scalari provengono da un anello, non da un campo. Molti risultati di questo capitolo allora non valgono più, e A6 spiega quali sopravvivono.

## Altri libri

[@roman2008, Capitolo 1] lavora su un campo qualsiasi fin dall'inizio e dimostra l'esistenza e l'invarianza delle basi con il lemma di Zorn, come facciamo noi. [@halmos1958, Capitolo 1] è il classico trattamento breve degli spazi su un campo generale. [@axler2024, Capitolo 3] tratta lo spazio delle applicazioni lineari e le matrici nello stesso modo della @sec:fld-hom, su $\mathbb{R}$ e $\mathbb{C}$. [@lidl1997, Capitolo 2] è il riferimento standard per i campi finiti. [@stanley2012, Sezione 1.7] conta i sottospazi di $\mathbb{F}_q^n$ e presenta i binomi gaussiani come $q$-analoghi dei coefficienti binomiali. [@aigner2018, Capitolo 10] dà la soluzione completa del terzo problema di Hilbert con l'invariante di Dehn dell'@exr:fld-dehn.
