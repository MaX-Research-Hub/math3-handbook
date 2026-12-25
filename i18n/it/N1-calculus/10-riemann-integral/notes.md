---
title: Note
source: content/N1-calculus/10-riemann-integral/notes.md
source_hash: "aa046f4f"
translator: agent
reviewed_by: ""
---

## Storia

Archimede trovò l'area di un segmento parabolico nel III secolo a.C. Riempì il segmento con triangoli e dimostrò con due ragionamenti per assurdo che l'area non è né più né meno di quattro terzi del triangolo più grande [@heath1921]. Questo metodo di esaurimento è l'idea della @sec:ri-area: stringere l'area tra due famiglie di figure di area nota. Gottfried Wilhelm Leibniz scrisse il segno $\int$ in un manoscritto del 1675, come una S lunga per «summa», la somma di strisce sottili. Per Leibniz e Newton l'integrale era l'operazione inversa della derivata, ed essi non si chiesero quali funzioni ammettono un integrale.

Augustin-Louis Cauchy, nelle sue lezioni del 1823 all'École polytechnique, definì l'integrale di una funzione continua come il limite delle somme $\sum f(x_{k-1}) \, \Delta x_k$ con gli estremi sinistri come punti scelti. Fu il primo a definire l'integrale prima della primitiva e a dimostrare che il limite esiste. La dimostrazione usava la continuità uniforme senza nominarla, e fu completa solo dopo il lavoro di Heine del 1872. Il suo *Cours d'analyse* del 1821 aveva preparato il terreno con la definizione di limite [@cauchy1821].

Bernhard Riemann scrisse la sua tesi di abilitazione del 1854 sulle serie trigonometriche, e fu pubblicata solo nel 1868, dopo la sua morte [@oconnor1998r]. Per studiare quali funzioni sono somma di tali serie, gli servivano integrali di funzioni discontinue. Ammise punti scelti arbitrari, definì l'integrale come il limite delle somme quando la maglia tende a 0, ed enunciò un criterio con le oscillazioni sui pezzi, vicino al @thm:riemann-criterion. Diede anche l'esempio di una funzione integrabile che è discontinua in ogni punto razionale con denominatore pari. Gaston Darboux, nel 1875, introdusse le somme inferiori e superiori e gli integrali inferiore e superiore, e dimostrò il teorema dell'@exr:ri-darboux-mesh [@darboux1875]. La nostra definizione è quella di Darboux, e il @thm:riemann-sums-converge dimostra che coincide con quella di Riemann.

Henri Lebesgue, nella sua tesi del 1902, misurò gli insiemi invece degli intervalli e costruì un integrale più grande [@lebesgue1902]. Nella stessa tesi dimostrò il criterio dell'@rem:ri-lebesgue. [@bressoud2008] racconta questa storia con i problemi che resero necessario ogni passo.

## Dove porta questo capitolo

Il Capitolo 11 dimostra il teorema fondamentale del calcolo: l'integrale di $f$ da $a$ a $x$ è una primitiva di una funzione continua $f$, e un integrale è la variazione di una qualsiasi primitiva. Questo collega l'integrale di questo capitolo con la derivata del Capitolo 7, e permette di calcolare la maggior parte degli integrali che questo capitolo stima con le somme. Il Capitolo 12 estende l'integrale alle funzioni non limitate e agli intervalli infiniti per mezzo di limiti. Il Capitolo 13 usa il teorema del valor medio pesato (@prop:ri-weighted-mean-value) per la forma integrale del resto nel teorema di Taylor, e il Capitolo 14 usa l'@exr:ri-change-one-point e il lemma dell'oscillazione per gli integrali di limiti di funzioni. Il Capitolo 16 definisce il logaritmo come un integrale, $\ln x = \int_1^x dt/t$. Il volume sulla misura e l'integrazione costruisce l'integrale di Lebesgue, dimostra il criterio di Lebesgue e mostra che l'integrale di Riemann è un caso particolare.

## Altri libri

[@abbott2015, Capitolo 7] definisce l'integrale con le somme inferiori e superiori come facciamo noi, e conclude con il criterio di Lebesgue in un progetto. [@spivak2008, Capitolo 13] dà la stessa definizione con molti esercizi e una lunga discussione del problema dell'area. [@rudin1976, Capitolo 6] definisce l'integrale di Riemann-Stieltjes, con una funzione peso nelle somme, e dimostra i teoremi di questo capitolo in tale contesto. [@bressoud2008] parte dalle domande sulle serie di Fourier che portarono Riemann alla sua definizione.
