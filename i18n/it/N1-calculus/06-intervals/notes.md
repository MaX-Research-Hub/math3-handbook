---
title: Note
source: content/N1-calculus/06-intervals/notes.md
source_hash: "94c859f6"
translator: agent
reviewed_by: ""
---

## Storia

Bernard Bolzano dimostrò il teorema dei valori intermedi in un articolo del 1817. Il titolo annuncia una dimostrazione puramente analitica: voleva una dimostrazione che non usasse né la geometria né l'intuizione del movimento, ma solo le proprietà dei numeri [@russ1980]. Per ottenere il punto $c$ gli serviva una forma di completezza: prese l'estremo superiore di un insieme limitato, in modo simile al metodo della @sec:int-evt [@oconnor2005b]. La dimostrazione per bisezione della @sec:int-ivt usa invece la proprietà degli intervalli incapsulati del Capitolo 1.

Karl Weierstrass rese standard le dimostrazioni di questo capitolo nelle sue lezioni a Berlino [@oconnor1998w]. Il suo metodo di scelta di una successione convergente, il teorema di Bolzano-Weierstrass del Capitolo 3, è lo strumento delle dimostrazioni del teorema di Weierstrass e del teorema di Heine-Cantor.

L'idea di continuità uniforme apparve per la prima volta nelle lezioni di Lejeune Dirichlet del 1854, in cui si dimostrava che una funzione continua su un intervallo chiuso e limitato è uniformemente continua; le lezioni furono pubblicate solo nel 1904. Eduard Heine pubblicò la definizione e il teorema nel 1872 [@oconnor2006h]. Il teorema porta ora il suo nome insieme a quello di Georg Cantor.

Il teorema della corda della @prop:int-half-chord e dell'@exr:int-universal-chord è il teorema della corda universale. Paul Lévy dimostrò nel 1934 che le lunghezze $1/n$ sono le sole per cui ogni grafico di questo tipo ha una corda [@levy1934]. Boas ne dà un breve resoconto [@boas1996].

## Dove porta questo capitolo

Il Capitolo 8 dimostra il teorema di Rolle con il @thm:extreme-value: una funzione con $f(a) = f(b)$ ha un massimo o un minimo in un punto interno ad $(a, b)$, e lì la derivata è zero. Da ciò segue il teorema di Lagrange (del valor medio), e con esso il metodo del @pit:int-evt-location per trovare gli estremi. Il Capitolo 10 usa il @thm:heine-cantor per dimostrare che ogni funzione continua su $[a, b]$ ha un integrale di Riemann. Il Capitolo 13 confronta la bisezione con metodi più veloci per le equazioni, come il metodo di Newton, che guadagna circa il doppio delle cifre a ogni passo ma richiede una derivata e un buon punto di partenza. Il Capitolo 16 applica il @thm:continuous-inverse a $\exp$, $\sin$ e $\tan$, il che dà la continuità di $\ln$, $\arcsin$ e $\arctan$.

## Altri libri

Spivak [@spivak2008, Capitoli 7 e 8] enuncia il teorema dei valori intermedi, il lemma della limitatezza e il teorema di Weierstrass, li usa subito e li dimostra solo dopo la proprietà dell'estremo superiore. Abbott [@abbott2015, Sezioni 4.4 e 4.5] dimostra gli stessi teoremi per insiemi compatti, nozione che contiene gli intervalli chiusi e limitati, e Rudin [@rudin1976, Capitolo 4] lo fa negli spazi metrici. Boas [@boas1996] raccoglie molti esempi di funzioni con la proprietà dei valori intermedi che non sono continue.
