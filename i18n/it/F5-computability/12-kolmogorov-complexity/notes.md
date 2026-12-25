---
title: Note
source: content/F5-computability/12-kolmogorov-complexity/notes.md
source_hash: "e53a1a04"
translator: agent
reviewed_by: ""
---

## Storia

Solomonoff definì la complessità di una stringa mediante i suoi programmi più corti nel 1964, come base per l'inferenza induttiva [@solomonoff1964]. Kolmogorov la propose come misura dell'informazione nel 1965 [@kolmogorov1965], e Chaitin la trovò indipendentemente [@chaitin1966]. Martin-Löf definì le successioni casuali mediante test effettivi [@martinlof1966]. Chaitin dimostrò il suo teorema di incompletezza nel 1974 [@chaitin1974]. Levin e Chaitin introdussero la complessità prefissa, e Chaitin il numero $\Omega$ [@levin1974; @chaitin1975]. Hennie limitò le macchine a un nastro con le sequenze di attraversamento [@hennie1965].

## Dove porta questo capitolo

Il Capitolo 13 trasforma gli insiemi r.e. in equazioni diofantee, e il Capitolo 14 misura i calcoli secondo il loro tempo. F21 costruisce la teoria delle successioni casuali su $K$ e $\Omega$.

## Altri libri

[@li2019] è il riferimento standard, con il metodo dell'incomprimibilità e molte applicazioni. [@mathlib2026] non ha la complessità di Kolmogorov. Ha `Nat.geomSum_eq` e `Nat.geomSum_lt`, i risultati alla base del @thm:kolm-incompressible.
