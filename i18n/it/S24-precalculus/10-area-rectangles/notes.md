---
title: Note
source: content/S24-precalculus/10-area-rectangles/notes.md
source_hash: "32866fd0"
translator: agent
reviewed_by: ""
---

## Storia

Archimede, nel III secolo a.C., trovò l'area del segmento parabolico nella *Quadratura della parabola*. Riempì il segmento con triangoli: uno grande, poi due più piccoli negli spazi, poi quattro, e così via. Ogni nuova riga ha $\frac14$ dell'area della riga precedente, quindi il totale è il triangolo grande moltiplicato per $1 + \frac14 + \frac{1}{16} + \dots = \frac43$ [@heath1897]. Dimostrò il risultato per assurdo, con il metodo di esaustione.

Nel Seicento, le somme di questo capitolo divennero un metodo. Bonaventura Cavalieri confrontava regioni fetta per fetta. Pierre de Fermat trovò l'area sotto $x^m$ per ogni esponente con rettangoli le cui larghezze formano una progressione geometrica: così evitò le formule per le somme di potenze [@fermat1679]. John Wallis, nella sua *Arithmetica Infinitorum* del 1656, calcolò i rapporti $\frac{0^m + 1^m + \dots + n^m}{(n + 1)\,n^m}$ per $n$ grande e congetturò che tendano a $\frac{1}{m + 1}$ [@wallis1656]. Grégoire de Saint-Vincent e Alphonse Antonio de Sarasa notarono intorno al 1650 che le aree sotto l'iperbole $\frac1x$ si comportano come logaritmi, il fatto della @prop:are-stretch [@maor1994].

Isaac Newton e Gottfried Wilhelm Leibniz, negli anni Sessanta e Settanta del Seicento, scoprirono ciascuno che la pendenza della funzione area è l'altezza della curva, il legame della @sec:are-area-function. Così il problema difficile di trovare le aree diventò quello, più facile, di indovinare una funzione con una data pendenza. È il *teorema fondamentale del calcolo* [@stillwell2010]. Una definizione dell'area come limite di somme arrivò dopo. Augustin-Louis Cauchy la definì con somme sinistre nel 1823, e Bernhard Riemann diede la definizione generale, con un punto qualsiasi in ogni striscia, nel 1854 [@riemann1867; @grabiner1983].

## Dove porta questo capitolo

N1 definisce l'*integrale* di una funzione come il limite di somme come quelle di questo capitolo, con strisce di larghezza qualsiasi e un punto in posizione qualsiasi in ogni striscia. Dimostra che il limite esiste per ogni funzione continua. Dimostra il legame del @thm:are-slope-height in generale come teorema fondamentale del calcolo, e chiama una funzione $G$ con pendenza $f$ una *primitiva* di $f$. Le regole del punto medio, del trapezio e di Simpson tornano nell'analisi numerica. L'area sotto $\frac1x$ diventa la definizione di $\ln$ in molti libri. Il Capitolo 12 mette di nuovo a confronto la pendenza e l'area.

## Altri libri

Courant e Robbins [@courant1996] spiegano l'area come limite di somme e il legame tra pendenze e aree, con la storia e senza notazione pesante. Simmons [@simmons1981] e Spivak [@spivak2008] trattano l'integrale in un primo corso di analisi, Spivak con dimostrazioni complete. Stillwell [@stillwell2010] e Maor [@maor1994] raccontano la storia dell'area sotto l'iperbole e del logaritmo. L'edizione di Archimede curata da Heath [@heath1897] contiene la *Quadratura della parabola* in inglese.
