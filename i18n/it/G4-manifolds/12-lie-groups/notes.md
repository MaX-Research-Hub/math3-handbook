---
title: Note
source: content/G4-manifolds/12-lie-groups/notes.md
source_hash: "609228f2"
translator: agent
reviewed_by: ""
---

## Storia

Hamilton trovò i quaternioni il 16 ottobre 1843 e li pubblicò l'anno successivo [@hamilton1844]. Rodrigues aveva già dato la composizione delle rotazioni con gli angoli dimezzati nel 1840 [@rodrigues1840], la formula dell'@exr:lgp-rodrigues1840, senza quaternioni. La rotazione $v \mapsto q v \bar{q}$ fu notata da Cayley e da Hamilton poco dopo, e dà il rivestimento doppio del @thm:lgp-su2-so3.

Lie partì dalle simmetrie delle equazioni differenziali. Il primo dei suoi tre volumi con Engel [@lie1888] studia i gruppi di trasformazioni attraverso i loro generatori infinitesimali, i campi dell'@eq:lgp-generator, e dimostra che i generatori generano uno spazio chiuso rispetto alla parentesi di Lie. Per Lie un gruppo era un oggetto locale, dato da funzioni vicino all'identità. Killing classificò le algebre di Lie semplici su $\mathbb{C}$ in una serie di articoli [@killing1888], e Cartan completò e corresse la classificazione nella sua tesi del 1894. Hawkins racconta la storia di questi anni [@hawkins2000].

La visione globale arrivò dopo. La trattazione di Cartan del 1930 [@cartan1930] considera i gruppi di Lie come varietà, e dimostra che ogni sottogruppo chiuso di un gruppo di Lie è un gruppo di Lie, il teorema della @sec:lgp-closed-subgroups. Von Neumann aveva dimostrato il caso dei gruppi di matrici l'anno prima [@vonneumann1929], con il logaritmo e il ragionamento del Passo 2. Cartan ridusse i numeri di Betti dei gruppi compatti alle forme invarianti [@cartan1929], congetturando il teorema dimostrato da de Rham nel 1931. Il libro di Chevalley del 1946 [@chevalley1946] diede la prima trattazione completa dei gruppi di Lie come varietà lisce, con le definizioni di questo capitolo.

## Dove porta

L'algebra di Lie controlla il gruppo vicino all'identità, ma non globalmente: $SU(2)$ e $SO(3)$ hanno la stessa algebra di Lie e differiscono per il nucleo $\{\pm 1\}$. G5 costruisce il gruppo fondamentale, che misura questa differenza, e i rivestimenti, che rendono il sollevamento del @lem:lgp-lifting uno strumento generale. G12 studia la struttura dei gruppi di Lie: la classificazione dei gruppi di Lie compatti e delle algebre di Lie semisemplici, i sistemi di radici e le rappresentazioni. La geometria riemanniana in G8 dà a ogni gruppo di Lie compatto una metrica invariante, le cui geodetiche per $e$ sono i sottogruppi a un parametro, e dimostra che $\exp$ è suriettiva per i gruppi compatti connessi.

## Altri libri

Stillwell [@stillwell2008] offre una breve introduzione con gruppi di matrici e quaternioni, al livello di questo capitolo, con la storia. Hall [@hall2015] tratta i gruppi di Lie di matrici in modo completo, con il teorema dei sottogruppi chiusi, la formula del prodotto di Lie e la teoria di $\mathfrak{sl}(2, \mathbb{C})$. [@lee2013, Capitoli 7, 8, 19, 20 e 21] copre i gruppi di Lie come varietà, l'applicazione esponenziale, i sottogruppi chiusi e gli spazi omogenei, con le dimostrazioni complete di quelle che qui abbiamo solo accennato, del @thm:lgp-homogeneous e della @prop:lgp-subalgebra. [@tu2011, Capitoli 15 e 16] calcola le algebre di Lie dei gruppi di matrici. In Mathlib [@mathlib2026] un gruppo di Lie è la classe `LieGroup`, e la circonferenza e le unità di un'algebra normata sono istanze. L'identità $\det e^A = e^{\operatorname{tr} A}$ della @prop:lgp-det-exp lì è ancora segnata come TODO.
