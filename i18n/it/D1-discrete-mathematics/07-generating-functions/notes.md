---
title: Note
source: content/D1-discrete-mathematics/07-generating-functions/notes.md
source_hash: "09516818"
translator: agent
reviewed_by: ""
---

## Storia

Negli anni 1720 A. de Moivre usò le serie per risolvere le ricorrenze lineari, con il metodo della Sezione 3. L. Eulero fece di questo metodo uno strumento di conteggio. Nel 1748 un intero capitolo della sua *Introductio in analysin infinitorum [@euler1748] tratta le partizioni dei numeri. Lì trova il prodotto del @thm:euler-partition-product e dimostra il @thm:odd-equals-distinct con la semplificazione della Sezione 5. Trovò anche il teorema dei numeri pentagonali dell'@exr:gf-pentagonal calcolando molti termini, e gli occorsero diversi anni per dimostrarlo. P. S. Laplace introdusse il nome «funzione generatrice» nel suo lavoro sulla probabilità all'inizio dell'Ottocento.

Negli anni 1750 Eulero contò le triangolazioni di un poligono convesso, e J. A. von Segner trovò per esse la regola dell'@eq:gf-catalan-rule. E. Catalan studiò nel 1838 le parentesi di un prodotto [@catalan1838], e dal Novecento questi numeri portano il suo nome. Il libro di R. P. Stanley [@stanley2015] raccoglie più di duecento famiglie di oggetti contati da $C_n$, con la loro storia.

Le biiezioni arrivarono più tardi delle serie. Nel 1883 J. W. L. Glaisher diede l'applicazione della @fig:gf-glaisher [@glaisher1883], con altre identità dello stesso tipo, come nell'@exr:gf-glaisher-three. F. Franklin dimostrò il teorema dei numeri pentagonali con la biiezione dell'@exr:gf-pentagonal nel 1881 [@franklin1881]. Nel 1918 G. H. Hardy e S. Ramanujan trovarono la crescita di $p(n)$ [@hardyramanujan1918]. P. A. MacMahon calcolò $p(n)$ a mano fino a $n = 200$ per verificare la loro formula, e Ramanujan vide in questa tabella la divisibilità dell'@exr:gf-partitions-compute.

## Dove porta

Il Capitolo 8 torna alle partizioni di un insieme della Sezione 6 e alle partizioni di un intero della Sezione 5. Studia i numeri di Stirling, i numeri di Bell dell'@exr:gf-bell-egf e il coniugato di una partizione, che riflette il suo diagramma di Ferrers. Il Capitolo 11 conta gli alberi con radice e torna agli alberi binari della Sezione 4. In probabilità, una variabile aleatoria a valori in $\{0, 1, 2, \dots\}$ ha la serie $\sum_n P(X = n) x^n$, e le somme di variabili indipendenti moltiplicano le loro serie come nell'@ex:gf-dice. Nell'analisi degli algoritmi, la crescita dei coefficienti deriva dalle singolarità della funzione, l'idea della Sezione 7. In teoria dei numeri, le serie della Sezione 5 portano alle forme modulari, che spiegano la divisibilità trovata da Ramanujan. Mathlib ha le serie formali come `PowerSeries`, e i teoremi su `catalan` e `Nat.Partition` usati nell'esercizio in Lean.

## Altri libri

[@graham1994, Capitolo 7] è un lungo capitolo sulle funzioni generatrici con molti problemi svolti, tra cui i modi di cambiare un dollaro e i numeri di Catalan. [@wilf2006] è un breve libro sullo stesso metodo, liberamente disponibile, e tratta entrambi i tipi di serie. [@levin2019] ha una sezione sulle funzioni generatrici al livello delle Sezioni 1-3. [@stanley2012, Capitolo 1] costruisce le serie formali con cura e tratta le partizioni e le serie esponenziali a un livello più elevato. [@andrews1976] è il testo standard sulle partizioni di un intero, dai prodotti di Eulero al lavoro di Hardy e Ramanujan. [@stanley2015] è il riferimento sui numeri di Catalan, con esercizi su ogni famiglia.
