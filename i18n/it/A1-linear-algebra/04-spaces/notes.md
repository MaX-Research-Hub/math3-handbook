---
title: Note
source: content/A1-linear-algebra/04-spaces/notes.md
source_hash: "34cde006"
translator: agent
reviewed_by: ""
---

## Storia

Hermann Grassmann lavorò con somme e multipli di quantità astratte negli anni 1840, ma i suoi libri erano difficili da leggere e trovarono pochi lettori. Giuseppe Peano li lesse e nel 1888 diede la prima lista di assiomi per ciò che chiamò un sistema lineare [@peano2000]. Era un insieme con un'addizione e una moltiplicazione per numeri reali che rispettano le regole della @def:vector-space. Come esempi diede le funzioni su un insieme e i polinomi, come fa la @sec:examples. Per decenni pochi matematici usarono gli assiomi di Peano. Salvatore Pincherle li usò intorno al 1900 per spazi di funzioni, e Hermann Weyl nel 1918 e Stefan Banach nel 1922 li fecero parte del linguaggio standard. Gregory Moore ricostruisce questo lento percorso da Peano alla definizione dei manuali [@moore1995].

Campi diversi dai numeri reali arrivarono dall'algebra e dalla teoria dei numeri nel XIX secolo, e il campo finito $\mathbb{F}_2$ entrò nell'ingegneria con il computer. Nel 1950 Richard Hamming, ai Bell Laboratories, era stanco di un computer a relè che interrompeva il lavoro a ogni errore nel fine settimana. Progettò il codice della @sec:other-fields, con bit di controllo nelle posizioni 1, 2 e 4 in modo che la sindrome indichi la posizione dell'errore in base due [@hamming1950]. Codici di questo tipo ancora oggi proteggono la memoria dei computer.

## Dove porta questo capitolo

Il Capitolo 5 chiede quanti vettori servono per generare un sottospazio. La risposta, la dimensione, dà le dimensioni dei sottospazi di questo capitolo: una retta ha dimensione 1, lo spazio nullo di $A$ ha dimensione $n - \operatorname{rank} A$, e $\dim(U + W) = \dim U + \dim W - \dim(U \cap W)$. Il Capitolo 6 trasforma lo spazio delle colonne e lo spazio nullo di una matrice nell'immagine e nel nucleo di un'applicazione lineare tra due spazi vettoriali qualsiasi. Il Capitolo 10 aggiunge lunghezze e angoli a uno spazio vettoriale, che gli assiomi di questo capitolo escludono deliberatamente. Gli spazi vettoriali su $\mathbb{C}$ tornano con gli autovalori del Capitolo 8. A2 tratta gli spazi vettoriali su un campo qualsiasi, con quozienti, spazi duali e basi infinite.

## Altri libri

[@axler2024, Capitolo 1] definisce gli spazi vettoriali su $\mathbb{R}$ e $\mathbb{C}$ contemporaneamente e tratta con cura somme e somme dirette di molti sottospazi. [@hefferon2020, Chapter Two] dà molti esempi di spazi e sottospazi, e torna alle successioni dell'@exr:fibonacci-space in un argomento sulle ricorrenze lineari. [@strang2023, Capitolo 3] si limita a $\mathbb{R}^n$ e mette in primo piano lo spazio delle colonne e lo spazio nullo, come centro della materia. [@roman2008, Capitolo 1] lavora su un campo qualsiasi fin dall'inizio, per chi vuole la teoria generale.
