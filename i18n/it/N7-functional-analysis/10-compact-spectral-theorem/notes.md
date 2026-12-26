---
title: Note
source: content/N7-functional-analysis/10-compact-spectral-theorem/notes.md
source_hash: "b0036348"
translator: agent
reviewed_by: ""
---

## Storia

Hilbert iniziò la teoria nel 1904, nella prima delle sue comunicazioni sulle equazioni integrali [@hilbert1904]. Trattò un'equazione con un nucleo simmetrico continuo come limite di sistemi lineari, e sviluppò le funzioni in autofunzioni. Schmidt dimostrò i risultati nel 1907 senza passare dal limite di matrici [@schmidt1907]. Nello stesso articolo sviluppò un nucleo non simmetrico con coppie di funzioni, la forma @eq:cst-schmidt, e trovò la sua migliore approssimazione con somme di $N$ prodotti, come nell'@exr:cst-schmidt-best.

Mercer dimostrò nel 1909 che un nucleo continuo di tipo positivo è la somma uniforme della sua serie di autofunzioni [@mercer1909]. Weyl trovò nel 1912 la legge @eq:cst-weyl per il numero di autovalori di una membrana [@weyl1912]. Fischer aveva trovato la forma min-max degli autovalori di una forma quadratica nel 1905 [@fischer1905]. Courant ne fece un metodo per operatori differenziali nel 1920 [@courant1920]. Il libro di Riesz e Szőkefalvi-Nagy dimostra i teoremi di questo capitolo per operatori compatti astratti, nell'ordine della Sezione 10.2 [@riesznagy1955].

## Dove porta

Il Capitolo 11 definisce le funzioni di un elemento normale di una C\*-algebra, e così estende l'@eq:cst-function dagli autovalori di un operatore compatto a tutto lo spettro. N12 dimostra il teorema spettrale per operatori autoaggiunti non compatti, e per quelli non limitati come $-d^2/dx^2$, con un integrale sullo spettro al posto della somma.

## Altri libri

[@lax2002, Capitoli 28-30] dimostra il teorema spettrale per operatori simmetrici compatti, dà esempi con operatori integrali e differenziali, e tratta i valori singolari, gli operatori di classe traccia e quelli di Hilbert-Schmidt. [@brezis2011, Capitolo 6] dimostra il teorema con la teoria spettrale degli operatori compatti, e il Capitolo 8 lo applica ai problemi di Sturm-Liouville.

Mathlib contiene il teorema per un operatore compatto simmetrico su uno spazio di Hilbert complesso o reale [@mathlib2026]. `ContinuousLinearMap.orthogonalComplement_iSup_eigenspaces_eq_bot` dice che gli autospazi generano un sottospazio denso, che è la parte 3 del @thm:cst-spectral. Il principio min-max, gli operatori di Hilbert-Schmidt, quelli di classe traccia e il teorema di Mercer non sono ancora in Mathlib.
