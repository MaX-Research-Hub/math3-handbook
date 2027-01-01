---
title: Note
source: content/C1-numerical-analysis/02-nonlinear-equations/notes.md
source_hash: "f9c7e41c"
translator: agent
reviewed_by: ""
---

## Cenni storici

La regola della falsa posizione è più antica dell'algebra: risolveva problemi lineari in testi egizi, cinesi e indiani, e l'Europa medievale la chiamava regula falsi. I. Newton descrisse il suo metodo nel 1669 sull'equazione $x^3 - 2x - 5 = 0$, come cambiamento di variabile in un polinomio. J. Raphson diede una forma più semplice nel 1690, e T. Simpson nel 1740 la forma con le derivate, che egli usò anche per due equazioni in due incognite [@ypma1995].

A. Aitken introdusse il suo processo nel 1926 per accelerare il metodo di Bernoulli per la radice maggiore di un polinomio [@aitken1927], e J. Steffensen lo usò all'interno dell'iterazione [@steffensen1933]. M. Dowell e P. Jarratt analizzarono il metodo dell'Illinois nel 1971 [@dowell1971]. T. Dekker combinò la bisezione con il metodo delle secanti nel 1969, e R. Brent aggiunse l'interpolazione quadratica inversa e la dimostrazione della garanzia di convergenza [@brent1971; @brent1973]. L. Kantorovich dimostrò il suo teorema nel 1948 nell'ambito degli spazi di Banach [@kantorovich1948], e il metodo di C. Broyden del 1965 [@broyden1965] diede inizio ai metodi quasi-Newton. J. Wilkinson studiò la deflazione dei polinomi e l'ordine delle radici [@wilkinson1963; @peterswilkinson1971].

## Dove porta

Il Capitolo 3 studia i polinomi interpolatori alla base del metodo delle secanti e dell'interpolazione quadratica inversa. Il Capitolo 9 trova tutte le radici di un polinomio come autovalori della matrice compagna. I Capitoli 11 e 12 risolvono un sistema non lineare con il metodo di Newton o il metodo della corda a ogni passo di un metodo implicito per equazioni differenziali, dove il buon punto iniziale proviene dal passo precedente.

## Altri libri

E. Süli e D. Mayers [@suli2003, Capitoli 1 e 4] offrono un primo corso con dimostrazioni complete per una singola equazione e per sistemi. R. Brent [@brent1973, Capitoli 3 e 4] dimostra gli ordini dei metodi di interpolazione e la garanzia del suo metodo. C. Kelley [@kelley2003] è una breve guida pratica al metodo di Newton per sistemi, e J. Ortega e W. Rheinboldt [@ortega2000] espongono la teoria completa.
