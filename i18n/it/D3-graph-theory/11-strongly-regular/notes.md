---
title: Note
source: content/D3-graph-theory/11-strongly-regular/notes.md
source_hash: "931dbb0c"
translator: agent
reviewed_by: ""
---

## Storia

R. E. A. C. Paley costruì i suoi grafi nel 1933, nel linguaggio delle matrici ortogonali con elementi $\pm 1$ [@paley1933]. A. J. Hoffman e R. R. Singleton dimostrarono il loro teorema nel 1960 [@hoffmansingleton1960]. Mostrarono anche che i grafi di Moore di grado 3 e 7 sono unici e che $C_7$ è l'unico grafo di Moore di diametro 3. R. C. Bose diede il nome ai grafi fortemente regolari nel 1963, come grafi dei punti delle sue geometrie parziali [@bose1963].

P. Erdős, A. Rényi e V. T. Sós dimostrarono il teorema dell'amicizia nel 1966 [@erdos1966]. [@aigner2018] dà una dimostrazione con autovalori vicina a quella della @sec:srg-friendship. C. Huneke diede due dimostrazioni nel 2002 [@huneke2002], una delle quali con le passeggiate chiuse dell'@exr:srg-huneke-paper.

Resta ancora aperto se esista un grafo di Moore di grado 57. Avrebbe 3250 vertici. Due insiemi di parametri ammissibili della @sec:srg-integrality non ammettono alcun grafo. Un grafo di conferenza con $n$ vertici richiede che $n$ sia somma di due quadrati, quindi $(21, 10, 4, 5)$ è impossibile. F. C. Bussemaker, W. H. Haemers, R. Mathon e H. A. Wilbrink mostrarono nel 1989 che anche $(49, 16, 3, 6)$ è impossibile.

## Dove porta

D19 Disegni e decomposizioni costruisce grafi fortemente regolari a partire da disegni a blocchi e geometrie parziali. D22 Teoria spettrale dei grafi ed espansori va oltre con gli autovalori, e i grafi di Paley vi ritornano come grafi che si comportano come grafi casuali. A3 Gruppi studia i gruppi di automorfismi degli esempi, che agiscono transitivamente sui vertici. T1 Teoria elementare dei numeri tratta in generale i quadrati modulo un primo, con la legge di reciprocità quadratica.

## Altri libri

[@brouwer2012, Capitolo 9] tratta i grafi fortemente regolari con le condizioni di Krein e tabelle di insiemi di parametri. [@godsil2001, Capitolo 10] dà gli autovalori e i grafi di Paley. [@aigner2018] ha un capitolo sul teorema dell'amicizia.
