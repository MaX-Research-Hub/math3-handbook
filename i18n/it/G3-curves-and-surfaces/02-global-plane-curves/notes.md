---
title: Note
source: content/G3-curves-and-surfaces/02-global-plane-curves/notes.md
source_hash: "77ec2cce"
translator: agent
reviewed_by: ""
---

## Storia

La disuguaglianza isoperimetrica è il risultato più antico del capitolo. Adolf Hurwitz diede la dimostrazione con le serie di Fourier nel 1902 [@hurwitz1902] (@exr:gpc-wirtinger, @exr:gpc-hurwitz-paper). Dimostrò la disuguaglianza prima per le curve convesse, poi per tutte le curve chiuse rettificabili, con uguaglianza solo per la circonferenza. La dimostrazione del @thm:gpc-isoperimetric confronta la curva con una circonferenza tra due rette parallele. Segue Erhard Schmidt, come in [@docarmo2016, Sezione 1-7].

Syamadas Mukhopadhyaya dimostrò nel 1909 che una curva chiusa convessa ha almeno quattro vertici [@mukhopadhyaya1909]. Adolf Kneser estese il teorema a tutte le curve chiuse semplici nel 1912. Robert Osserman diede la breve dimostrazione con la circonferenza minima circoscritta nel 1985 [@osserman1985] (@exr:gpc-four-vertex-survey). Il viceversa fu dimostrato da Herman Gluck nel 1971 per le funzioni di curvatura positive. Björn Dahlberg lo dimostrò in generale nel 1997. Morì nel gennaio 1998 e il suo articolo fu pubblicato nel 2005 [@dahlberg2005]. La rassegna di DeTurck, Gluck, Pomerleano e Vick racconta questa storia [@deturck2006].

Werner Fenchel dimostrò nel 1929 che una curva chiusa nello spazio ha curvatura totale almeno $2\pi$, con uguaglianza solo per le curve piane convesse [@fenchel1929]. István Fáry nel 1949 e John Milnor nel 1950 dimostrarono, ognuno per conto suo, che una curva annodata ha curvatura totale maggiore di $4\pi$ [@fary1949; @milnor1950].

Heinz Hopf pubblicò la sua dimostrazione del teorema della rotazione delle tangenti nel 1935 [@hopf1935] (@exr:gpc-hopf-paper). Attribuisce il teorema a Riemann e cita G. N. Watson per il primo enunciato esplicito con una dimostrazione, nel 1916. L'applicazione secante del @lem:gpc-secant e l'inizio da un punto più basso sono di Hopf. Hassler Whitney dimostrò nel 1937 che l'indice di rotazione è l'unico invariante dell'omotopia regolare [@whitney1937] (@exr:gpc-whitney-paper). Afferma che W. C. Graustein suggerì il teorema e la sua dimostrazione, quindi il teorema porta tutti e due i nomi.

## Dove porta

Il Capitolo 8 definisce la curvatura geodetica di una curva su una superficie, l'analogo di $\kappa_s$. Il Capitolo 9 estende il teorema della rotazione delle tangenti a un poligono curvilineo in un pezzo di superficie. Lì l'integrale della curvatura geodetica più gli angoli esterni dà $2\pi$ meno l'integrale della curvatura gaussiana. Questo è il teorema di Gauss-Bonnet locale, e il @thm:gpc-hopf-piecewise è il suo caso piano. Il Capitolo 10 trasforma la somma su una superficie intera nella caratteristica di Eulero. L'indice di rotazione e il numero di avvolgimento sono gradi di applicazioni verso una circonferenza, e la topologia li generalizza al grado di un'applicazione tra varietà chiuse.

## Altri libri

[@docarmo2016, Sezione 1-7] enuncia il teorema della rotazione delle tangenti e dimostra la disuguaglianza isoperimetrica, con la dimostrazione di Schmidt, e il teorema dei quattro vertici per le curve convesse. [@pressley2010, Capitolo 3] dimostra la disuguaglianza isoperimetrica con la disuguaglianza di Wirtinger, come nell'@exr:gpc-wirtinger, e il teorema dei quattro vertici. Mathlib contiene gli integrali `integral_cos` e `integral_sin` dell'@exr:gpc-lean, ma non contiene la curvatura delle curve né l'indice di rotazione [@mathlib2026].
