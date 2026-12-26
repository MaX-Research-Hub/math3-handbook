---
title: Note
source: content/N2-multivariable-calculus/10-multiple-integrals/notes.md
source_hash: "bd8f6175"
translator: agent
reviewed_by: ""
---

## Storia

I volumi furono calcolati a fette molto prima che esistesse un integrale. Archimede trovò il volume della sfera mettendo in equilibrio le sue fette con quelle di un cilindro e di un cono. Bonaventura Cavalieri enunciò il principio dell'@eq:mult-slices nel 1635: due solidi le cui fette a ogni altezza hanno aree uguali hanno volumi uguali. Eulero e Lagrange calcolarono gli integrali doppi come integrali iterati e cambiarono liberamente l'ordine, senza una dimostrazione che l'ordine non conta. Cauchy vide nel 1814 che per alcune funzioni i due ordini danno numeri diversi, l'effetto del @pit:mult-fubini-unbounded.

Una teoria dell'integrale su una regione richiede una teoria dell'area di una regione. Camille Jordan la costruì nel 1892 [@jordan1892]. Coprì un insieme con i quadrati di una griglia, confrontò i quadrati interni all'insieme con quelli che lo incontrano e chiamò l'insieme misurabile quando le due somme hanno lo stesso limite. Questa è la condizione della @def:jordan-measurable che il bordo abbia contenuto nullo. Jordan dimostrò inoltre che l'integrale doppio di una funzione su un insieme di questo tipo coincide con l'integrale iterato.

Henri Lebesgue misurò gli insiemi con un numero numerabile di scatole nella sua tesi del 1902 [@lebesgue1902] e dimostrò il criterio dell'@rem:mult-measure-zero. Guido Fubini dimostrò nel 1907 che una funzione integrabile nel senso di Lebesgue su un prodotto ha integrali iterati in entrambi gli ordini e che essi coincidono [@fubini1907]. Leonida Tonelli aggiunse la versione per le funzioni non negative nel 1909.

Il metodo di Monte Carlo fu battezzato e descritto per la prima volta a stampa da Nicholas Metropolis e Stanislaw Ulam nel 1949 [@metropolis1949]. Nasce dai calcoli per le prime armi nucleari, dove integrali in molte dimensioni descrivono le traiettorie dei neutroni. La dimostrazione di $\sum 1/n^2 = \pi^2/6$ nell'@exr:mult-basel è dovuta a Frits Beukers, Eugenio Calabi e Johan Kolk [@beukers1993].

## Dove porta

Il Capitolo 11 cambia le variabili in un integrale multiplo, con il valore assoluto del determinante jacobiano come fattore, e calcola integrali su dischi e palle in coordinate polari e sferiche. I Capitoli 12 e 13 integrano su curve e superfici. Il volume N6, *Misura*, costruisce l'integrale di Lebesgue (@rem:mult-lebesgue) e dimostra i teoremi di Fubini e Tonelli nella loro forma completa. La probabilità usa integrali multipli per vettori casuali con densità, dove il valore atteso di una funzione del vettore è un integrale multiplo. Il calcolo di integrali in dimensione elevata è un argomento vasto: i quasi Monte Carlo usano punti distribuiti in modo più uniforme dei punti casuali, e le griglie sparse usano molti meno punti di una regola prodotto.

## Altri libri

[@spivak1965, Capitolo 3] sviluppa l'integrale sulle scatole, il contenuto nullo, gli insiemi di Jordan misurabili e il teorema di Fubini nello stesso ordine di questo capitolo, brevemente. [@lebl2023, Capitolo 10] dà un trattamento più esteso con molti esercizi e dimostra anche il criterio di Lebesgue. Mathlib non definisce l'integrale di Riemann sulle scatole come integrale separato: lavora con l'integrale di Lebesgue, dove il teorema di Fubini è `MeasureTheory.integral_prod` [@mathlib2026].
