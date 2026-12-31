---
title: Note
source: content/G17-geometric-group-theory/09-cat-zero-spaces/notes.md
source_hash: "aae22d7f"
translator: agent
reviewed_by: ""
---

## Storia

Alexandrov nel 1951 confrontò i triangoli negli spazi metrici con i triangoli nel piano [@alexandrov1951]. Bruhat e Tits nel 1972 usarono l'@eq:catz-cn per trovare punti fissi di gruppi che agiscono su edifici [@bruhattits1972]. Gromoll e Wolf [@gromollwolf1971] e Lawson e Yau [@lawsonyau1972] dimostrarono il teorema del toro piatto per le varietà. Nel 1987 Gromov introdusse il nome CAT(0) e la condizione sul link [@gromov1987]. Alexander e Bishop dimostrarono il @thm:catz-cartan-hadamard per gli spazi geodetici nel 1990 [@alexanderbishop1990].

Un gruppo senza torsione che agisce geometricamente su $E^3$ portò una sorpresa nel 2021. Gardam trovò un'unità non banale nell'anello di gruppo
$$ P = \langle a, b \mid b^{-1}a^2b = a^{-2}, \ a^{-1}b^2a = b^{-2} \rangle $$
sul campo con due elementi [@gardam2021]. Fu il primo controesempio a una congettura di Kaplansky sulle unità.

## Dove porta

Il Capitolo 11 tratta i complessi cubici, per i quali la condizione sul link è combinatoria. G8 ha le varietà con $K \leq 0$, G30 gli spazi simmetrici e G25 gli edifici.

## Altri libri

Quello di Bridson e Haefliger è il testo di riferimento, e le nostre dimostrazioni spesso lo seguono [@bridsonhaefliger1999, Capitoli da II.1 a II.7]. Per un altro punto di vista vedi [@drutukapovich2018, Capitolo 3].

Mathlib contiene la legge del parallelogramma `parallelogram_law_with_norm` e il punto più vicino di un insieme convesso in uno spazio con prodotto scalare, `exists_norm_eq_iInf_of_complete_convex` [@mathlib2026]. Lì non abbiamo trovato gli spazi CAT(0).
