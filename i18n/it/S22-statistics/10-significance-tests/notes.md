---
title: Note
source: content/S22-statistics/10-significance-tests/notes.md
source_hash: "caf2ff78"
translator: agent
reviewed_by: ""
---

## Storia

John Arbuthnot (1667-1735) era un medico e scrittore a Londra. Nel 1710 inviò un articolo alla Royal Society sulle nascite di maschi e femmine a Londra dal 1629 al 1710 [@arbuthnot1710]. In ciascuno degli 82 anni nacquero più maschi che femmine, e Arbuthnot sostenne che il caso non poteva spiegarlo. L'archivio MacTutor definisce questo forse il primo test di significatività formale [@oconnor2005ar]. Arbuthnot trasse una conclusione religiosa: è «l'Arte, non il Caso, a governare». L'aritmetica dell'@ex:tst-arbuthnot è il suo ragionamento in forma moderna.

Ronald Fisher (1890-1962) lavorò alla stazione agraria di Rothamsted dal 1919 [@oconnor2003fi]. Il suo libro Statistical Methods for Research Workers del 1925 rese i test di significatività uno strumento per gli scienziati [@fisher1925]. Sulla curva normale scrisse: «Il valore per cui P = 0.05, cioè 1 su 20, è 1.96, quasi 2». Aggiunse: «è conveniente prendere questo punto come limite nel giudicare se uno scarto sia da considerare significativo oppure no». Il livello 0.05 di questo capitolo deriva da questa frase. In The Design of Experiments del 1935 Fisher aprì il secondo capitolo con il test del tè. Il capitolo inizia così: «UNA SIGNORA dichiara che, assaggiando una tazza di tè fatto con il latte, sa distinguere se nella tazza è stato versato prima il latte o l'infuso di tè» [@fisher1935]. Il suo esperimento era quello della @fig:tst-opening: 8 tazze, 4 di ciascun tipo, in ordine casuale.

Fisher usò il valore p come misura dell'evidenza. Jerzy Neyman ed Egon Pearson videro un test come una regola per una decisione [@neyman1933]. Scrissero: «Se rifiutiamo H0, possiamo rifiutarla quando è vera». La frase prosegue: «se accettiamo H0, possiamo accettarla quando è falsa». Chiamarono questi errori «errori di prima specie» ed «errori di seconda specie», e scelsero il test con la potenza più alta, a parità di probabilità del primo errore. Fisher e Neyman disputarono a lungo sulle due visioni [@lehmann1993]. I test in questo capitolo le combinano: il valore p di Fisher con il livello e gli errori di Neyman e Pearson.

## Dove porta questo capitolo

Il Capitolo 11 raccoglie gli errori che si commettono con la statistica, e leggere il valore p come la probabilità che $H_0$ sia vera è uno di questi. Il legame tra $P(\text{dati} \mid H_0)$ e $P(H_0 \mid \text{dati})$ è una questione di probabilità condizionale, come in S21. I volumi successivi sulla probabilità e sulla statistica dimostrano il teorema del limite centrale, che rende esatti nel limite i valori p normali di questo capitolo. Derivano inoltre il test $t$, il test per due medie e il test chi quadro, e dimostrano che i test di Neyman e Pearson hanno la potenza massima.

## Altri libri

Freedman, Pisani e Purves [@freedman2007] spiegano i test di significatività con scatole di biglietti, e mettono spesso in guardia su ciò che un valore p non dimostra. Diez, Çetinkaya-Rundel e Barr [@diez2019] iniziano i test con simulazioni, come fa la Sezione 3, e forniscono molti dati reali.
