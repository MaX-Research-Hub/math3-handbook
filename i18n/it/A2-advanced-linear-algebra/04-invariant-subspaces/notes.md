---
title: Note
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/notes.md
source_hash: "27eed5bc"
translator: agent
reviewed_by: ""
---

## Storia

Hermann Grassmann costruì quantità di molte dimensioni a partire da pezzi indipendenti nel 1844 [@grassmann1844]. Il suo linguaggio era difficile da leggere, e la somma diretta divenne un strumento standard solo con gli spazi vettoriali astratti del XX secolo.

Issai Schur dimostrò nel 1909 che ogni matrice quadrata complessa è simile a una triangolare per mezzo di una matrice unitaria [@schur1909]. La sua dimostrazione è la deflazione della @sec:inv-triangularization: prima un autovettore, poi lo stesso passo sul resto. Schur usò la forma triangolare per confrontare la somma dei quadrati $|\lambda_j|^2$ degli autovalori con la somma dei quadrati degli elementi. Paul Halmos scrisse la teoria di questo capitolo nel linguaggio degli operatori, senza matrici, con proiezioni e sottospazi invarianti [@halmos1958].

Su uno spazio di dimensione infinita, un operatore può non avere alcun sottospazio invariante diverso da $\{0\}$ e dall'intero spazio, anche se chiediamo solo sottospazi chiusi. Per Enflo costruì un tale operatore su uno spazio di Banach; il lavoro fu eseguito negli anni '70 e pubblicato nel 1987 [@enflo1987]. Se ogni operatore limitato su uno spazio di Hilbert separabile ammetta un sottospazio invariante chiuso diverso da questi due è il problema dei sottospazi invarianti. È ancora aperto.

## Dove porta questo capitolo

Il Capitolo 5 introduce il polinomio minimo e scompone uno spazio in sottospazi invarianti mediante i fattori di un polinomio, con proiezioni che sono polinomi in $T$. Il Capitolo 6 affina la forma triangolare del @thm:inv-triangularization nella forma di Jordan, e il Capitolo 7 costruisce la forma canonica razionale a partire dai sottospazi ciclici della @prop:inv-smallest-invariant. Il Capitolo 9 aggiunge un prodotto scalare: la base triangolare può essere ortonormale, e operatori normali che commutano hanno una base ortonormale comune di autovettori. Nelle equazioni differenziali, un sottospazio invariante della matrice $A$ di $x' = Ax$ è un insieme di condizioni iniziali le cui soluzioni restano nel sottospazio, e i sottospazi stabile e instabile sono di questo tipo. I programmi per il calcolo degli autovalori usano la deflazione: una volta trovato un autovalore, proseguono con una matrice più piccola.

## Altri libri

[@axler2024, Capitoli 1 e 5] tratta somme dirette, sottospazi invarianti, matrici triangolari superiori e operatori che commutano senza determinanti. [@roman2008, Capitolo 1] dà le somme dirette interna ed esterna per qualsiasi famiglia di sottospazi. [@hoffmankunze1971, Capitolo 6] dimostra la triangolarizzazione e la triangolarizzazione simultanea tramite il polinomio minimo e le proiezioni. [@hornjohnson2013, Capitolo 2] parte dalla triangolarizzazione unitaria di Schur e deduce molte conseguenze per le matrici. [@treil2026, Capitolo 6] è liberamente disponibile online e dimostra la forma triangolare con una base ortonormale.
