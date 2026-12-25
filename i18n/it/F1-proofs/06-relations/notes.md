---
title: Note
source: content/F1-proofs/06-relations/notes.md
source_hash: "f23eba27"
translator: agent
reviewed_by: ""
---

## Storia

Le relazioni entrarono nella logica nel XIX secolo. La vecchia logica di Aristotele trattava enunciati come «tutti gli uomini sono mortali», con un soggetto e una proprietà. Augustus De Morgan sostenne nel 1860 che questa logica non può gestire enunciati come «$a$ è il fratello di $b$» e avviò una logica delle relazioni. Charles Sanders Peirce ed Ernst Schröder la svilupparono ulteriormente. Trattarono una relazione come un oggetto a sé, con un'inversa e una composizione, come fa questo capitolo.

Le relazioni di equivalenza erano in uso molto prima del nome. Carl Friedrich Gauss introdusse le congruenze e la notazione $a \equiv b \pmod{n}$ nel suo libro di teoria dei numeri del 1801, e calcolava con le classi come con i numeri. Più avanti nel secolo Richard Dedekind costruì nuovi sistemi numerici come insiemi di oggetti, e Gottlob Frege definì il numero di una raccolta mediante la relazione di equivalenza «può essere messa in corrispondenza biunivoca». La costruzione degli interi a partire da coppie di numeri naturali e dei razionali a partire da coppie di interi divenne standard all'inizio del XX secolo. Halmos presenta relazioni, relazioni di equivalenza e partizioni come insiemi in poche pagine [@halmos1960, Sezione 7].

Gli insiemi ordinati divennero un argomento a sé con il libro di Felix Hausdorff sulla teoria degli insiemi del 1914, che studiò ordini parziali e totali in generale. I diagrammi della @sec:orders-hasse portano il nome di Helmut Hasse, che li usò in algebra, anche se disegni simili erano apparsi prima di lui. Edward Szpilrajn dimostrò nel 1930 che ogni ordine parziale si estende a un ordine totale [@szpilrajn1930], il risultato dell'@exr:rel-szpilrajn. Per gli insiemi infiniti la sua dimostrazione usa l'assioma della scelta. L'estremo superiore è anteriore alla teoria generale: la costruzione dei numeri reali di Dedekind nel 1872 si fonda sulla proprietà che ogni insieme limitato superiormente di reali ha un estremo superiore.

## Dove porta questo capitolo

Le relazioni di equivalenza e i quozienti tornano in ogni parte successiva della serie. Il Capitolo 9 studia le congruenze e calcola in $\mathbb{Z}_n$. Il Capitolo 10 usa la relazione «esiste una biiezione» per confrontare le dimensioni degli insiemi, e il Capitolo 11 completa la costruzione di $\mathbb{Z}$ e $\mathbb{Q}$ dalla @sec:quotient-sets. Nell'algebra lineare, il quoziente di uno spazio vettoriale per un sottospazio e l'equivalenza per righe tra matrici sono relazioni di equivalenza. In algebra, i gruppi quoziente e gli anelli quoziente generalizzano $\mathbb{Z}_n$. Il volume di analisi parte dall'estremo superiore: descrive $\mathbb{R}$ come un campo ordinato completo, in cui ogni insieme non vuoto limitato superiormente ha un estremo superiore.

## Altri libri

*How to Prove It* di Velleman ha un lungo capitolo sulle relazioni, con relazioni d'ordine, chiusure e relazioni di equivalenza, e molti esercizi [@velleman2019]. Il *Book of Proof* di Hammack, gratuito, tratta relazioni, classi di equivalenza e partizioni nel suo Capitolo 11, in brevi sezioni con molti disegni [@hammack2018]. *Naive Set Theory* di Halmos definisce relazioni, partizioni e ordini a partire dagli assiomi degli insiemi [@halmos1960]. In Lean, Mathlib ha `Equivalence`, `Setoid` e `Quotient` per relazioni di equivalenza e insiemi quoziente, `PartialOrder` e `LinearOrder` per gli ordini, e `upperBounds`, `IsLUB` e `IsLUB.unique` per le nozioni della @sec:upper-bounds [@mathlib2026].
