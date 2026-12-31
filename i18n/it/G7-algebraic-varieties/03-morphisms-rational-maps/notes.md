---
title: Note
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/notes.md
source_hash: "adc344e0"
translator: agent
reviewed_by: ""
---

## Storia

Attorno al 1860 i geometri conoscevano trasformazioni del piano che sono iniettive quasi ovunque e mandano rette a coniche per tre punti fissi. L'applicazione $\kappa$ della @prop:mrat-cremona è l'esempio standard. Dal lavoro di due autori precedenti sembrava che non ci fosse nulla di più generale. Nel 1863 Luigi Cremona osservò che una composizione di queste applicazioni è di nuovo iniettiva quasi ovunque e che manda rette a curve di grado superiore [@cremona1863]. Trovò due equazioni tra il grado e il numero dei punti comuni di queste curve. Oggi tutte le applicazioni birazionali del piano in sé portano il suo nome.

Giuseppe Veronese descrisse la geometria degli spazi di qualsiasi dimensione con proiezioni e sezioni. Il suo articolo è nel volume 19 dei Mathematische Annalen, pubblicato nel 1881 e di solito citato come 1882 [@veronese1882]. La superficie delle coniche in $\mathbb{P}^5$ porta il suo nome. Corrado Segre studiò nel 1891 le varietà i cui punti rappresentano coppie di punti di due spazi proiettivi [@segre1891]. Jacob Lüroth dimostrò nel 1876 il teorema che abbiamo usato nel @cor:mrat-luroth [@luroth1876]. Per lungo tempo non si sapeva se le varietà unirazionali di dimensione $3$ su $\mathbb{C}$ siano razionali. Herbert Clemens e Phillip Griffiths diedero una risposta negativa per le cubiche lisce nel 1972 [@clemensgriffiths1972].

## Dove porta

Il Capitolo 4 definisce la dimensione di una varietà. È il grado di trascendenza del campo delle funzioni, quindi le varietà birazionali hanno la stessa dimensione. Calcola anche le dimensioni delle controimmagini dei punti con un morfismo dominante. Il Capitolo 8 dimostra l'enunciato dell'@exr:mrat-curve-extend per tutte le curve lisce e studia gli zeri e i poli delle funzioni razionali su di esse. Il Capitolo 9 sostituisce un punto con le rette per esso e scompone la trasformazione di Cremona in passi di questo tipo. Il Capitolo 12 descrive una varietà mediante le sue funzioni regolari, senza uno spazio circostante.

T4 Curve ellittiche dimostra con i punti razionali della curva che $y^2 = x^3 - x$ non ha parametrizzazione su $\mathbb{Q}$ (@thm:cubc-not-rational). Mostra anche che i punti di una curva così formano un gruppo.

In Mathlib [@mathlib2026] le applicazioni di questo capitolo esistono per gli schemi, che generalizzano le varietà. Un'applicazione razionale è `AlgebraicGeometry.Scheme.RationalMap` e il suo dominio di definizione è `AlgebraicGeometry.Scheme.RationalMap.domain`. Il campo delle funzioni è `AlgebraicGeometry.Scheme.functionField`. Il teorema alla base del @thm:mrat-function-fields è `AlgebraicGeometry.Scheme.RationalMap.equivFunctionField`: un'applicazione razionale da $X$ a $Y$ coincide con un'applicazione a $Y$ dallo spettro del campo delle funzioni di $X$. Il file `Mathlib/AlgebraicGeometry/ProjectiveSpectrum/Proper.lean` dimostra che uno spettro proiettivo è proprio sullo spettro della sua parte di grado $0$. Questa è la forma generale del @thm:mrat-complete.

## Altri libri

Shafarevich tratta gli stessi argomenti nel Capitolo I, Sezioni 3-5, e dimostra anche il @thm:mrat-complete [@shafarevich2013]. Harris dà molti esempi: la Lezione 2 contiene le applicazioni di Veronese e di Segre, la Lezione 3 contiene le proiezioni e la Lezione 7 contiene le applicazioni razionali [@harris1992]. La Sezione 2 del libro di Reid contiene la discesa della @prop:mrat-cubic-not-rational, e le sue Sezioni 4 e 5 trattano funzioni e applicazioni birazionali [@reid1988]. Il primo capitolo di Mumford definisce le varietà mediante i loro anelli di funzioni e dimostra la completezza nel linguaggio che poi porta agli schemi [@mumford1999].
