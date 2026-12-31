---
title: Note
source: content/G17-geometric-group-theory/07-amenability/notes.md
source_hash: "672a6903"
translator: agent
reviewed_by: ""
---

## Storia

Hausdorff [@hausdorff1914] e poi Banach e Tarski [@banachtarski1924] tagliarono una sfera e una palla in un numero finito di pezzi e ne fecero due. Banach aveva dimostrato che una cosa così è impossibile sulla retta e nel piano [@banach1923]. Nel 1929 von Neumann capì che la ragione sta nel gruppo dei moti, e studiò i gruppi con una misura invariante [@vonneumann1929c]. Tarski dimostrò che un paradosso è l'unico ostacolo [@tarski1938]. Il lemma delle nozze risale a Hall [@hall1935].

Følner caratterizzò questi gruppi con insiemi finiti con bordo piccolo [@folner1955]. Day introdusse il termine *amenabile* intorno al 1950, e poi i gruppi elementari amenabili [@day1957]. Kesten dimostrò il suo criterio nel 1959, con la norma e con le probabilità di ritorno [@kesten1959], [@kesten1959b]. Chou mostrò che i gruppi elementari sono più piccoli dei gruppi amenabili se esiste un gruppo di torsione che è amenabile, finitamente generato e infinito [@chou1980]. Grigorchuk trovò un gruppo così [@grigorchuk1985]. I primi gruppi che non sono amenabili e non hanno sottogruppi liberi sono dovuti a Olshanskii [@olshanskii1980] e Adian [@adian1983].

## Dove porta

Il Capitolo 8 tratta i gruppi con la proprietà (T), che sono lontani dall'essere amenabili: un gruppo amenabile con questa proprietà è finito. G30 usa i gruppi amenabili e i gruppi con la proprietà (T) per lo studio dei reticoli.

N16 definisce un gruppo amenabile come un gruppo numerabile con insiemi finiti $F_n$ tali che $|gF_n \mathbin{\triangle} F_n| / |F_n| \to 0$ per ogni $g$. Lì il gruppo moltiplica a sinistra. Per un gruppo finitamente generato questa è la nostra definizione per gli insiemi $F_n^{-1}$. Un generatore cambia un insieme al più del doppio del suo bordo, e un prodotto di $k$ generatori al più di $2k$ volte il suo bordo. N51 tratta i gruppi localmente compatti, e P4 tratta le passeggiate aleatorie.

## Altri libri

Druţu e Kapovich trattano i gruppi amenabili e le decomposizioni paradossali in [@drutukapovich2018, Capitoli 17 e 18], e Löh in [@loh2017, Capitolo 9]. Tomkowicz e Wagon seguono la storia dal paradosso ai gruppi [@tomkowiczwagon2016]. Per i gruppi localmente compatti e le rappresentazioni unitarie vedi Bekka, de la Harpe e Valette [@bekka2008, Appendice G].

Mathlib ha i filtri di Følner come `IsFoelner`, e `IsFoelner.amenable` è metà del @thm:amen-measure [@mathlib2026]. Il caso finito del @lem:amen-marriage con un solo partner è `Finset.all_card_le_biUnion_card_iff_exists_injective`. Lì non abbiamo trovato nessun criterio di Kesten e nessun teorema di Tarski.
